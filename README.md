# Vista do Paraíso | Microsserviço de Reservas

![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs) ![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript) ![Prisma](https://img.shields.io/badge/Prisma-6.19.0-2D3748?logo=prisma) ![MySQL](https://img.shields.io/badge/MySQL-5.7-4479A1?logo=mysql) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-4-FF6600?logo=rabbitmq)

Microsserviço responsável pelo gerenciamento do ciclo de vida das reservas do sistema de hotelaria **Vista do Paraíso**, desenvolvido no Projeto Integrador V do curso de Análise e Desenvolvimento de Sistemas da Faculdade Senac RJ.

A aplicação combina APIs REST, persistência relacional e mensageria assíncrona para coordenar a criação de reservas, a disponibilidade de quartos, a confirmação financeira e as etapas da hospedagem. Seu objetivo vai além do cadastro de registros: preservar a consistência das reservas e aplicar as regras de negócio do domínio.

**Versão de referência:** branch `integracao-pagamentos`.

## Sumário

- [Funcionalidades](#funcionalidades)
- [Arquitetura e integrações](#arquitetura-e-integrações)
- [Tecnologias](#tecnologias)
- [Organização do projeto](#organização-do-projeto)
- [Regras de negócio](#regras-de-negócio)
- [Ciclo de vida](#ciclo-de-vida)
- [Persistência e concorrência](#persistência-e-concorrência)
- [Mensageria](#mensageria)
- [API REST](#api-rest)
- [Configuração e execução](#configuração-e-execução)
- [Testes](#testes)
- [Segurança e limitações](#segurança-e-limitações)

## Funcionalidades

- Criar e consultar reservas com um ou mais hóspedes.
- Validar cadastro ativo, maioridade do titular e capacidade do quarto.
- Selecionar um quarto específico ou alocar automaticamente um quarto de determinada categoria.
- Consultar conflitos de disponibilidade e bloqueios de inativação de quartos.
- Calcular e preservar os valores contratados da hospedagem.
- Controlar confirmação, cancelamento, check-in, checkout e finalização.
- Confirmar reservas mediante pagamentos elegíveis, inclusive por eventos RabbitMQ.
- Prevenir reservas conflitantes mediante transações e tratamento de concorrência.

## Arquitetura e integrações

O serviço possui banco próprio e não consulta diretamente as tabelas dos demais microsserviços. As integrações utilizam contratos HTTP e eventos assíncronos.

```mermaid
flowchart TD
    F[Frontend React :5173] --> G[API Gateway :3005]
    G --> R[Reservas :3002]
    R -->|HTTP| U[Usuários :3001]
    R <-->|HTTP| Q[Quartos :3000]
    R -->|HTTP| P[Pagamentos :3004]
    R --> DB[(MySQL de Reservas)]
    P -->|pagamento.aprovado| MQ[RabbitMQ :5672]
    MQ -->|reservas_pagamentos| R
    MQ -.-> DLQ[reservas_pagamentos_dlq]
    G --> E[Serviços Extras :3003]
```

| Integração | Comunicação | Responsabilidade |
|---|---|---|
| API Gateway | HTTP | Encaminhar requisições externas ao serviço |
| Usuários | HTTP | Consultar cadastro e data de nascimento dos hóspedes |
| Quartos | HTTP | Consultar quarto, categoria, capacidade, preço e disponibilidade; receber consultas de bloqueio e indisponibilidade |
| Pagamentos | HTTP | Consultar pagamentos vinculados à reserva e validar condições financeiras |
| RabbitMQ | AMQP | Receber eventos de aprovação de pagamentos |

O diagrama destaca Reservas e suas dependências; não representa todos os fluxos do sistema de hotelaria. Serviços Extras integra a solução global, mas não constitui uma dependência direta do código de Reservas analisado.

## Tecnologias

| Tecnologia | Aplicação |
|---|---|
| Node.js | Ambiente de execução (24.21.0 utilizado nos testes acadêmicos) |
| NestJS 11 | Framework backend e arquitetura modular |
| TypeScript 5.7 | Desenvolvimento com tipagem estática |
| Prisma 6.19.0 | ORM, consultas e transações |
| MySQL 5.7.30 | Banco relacional de referência e ambiente de testes |
| RabbitMQ 4 | Broker de mensagens |
| Swagger / OpenAPI | Documentação interativa da API |
| Jest e Supertest | Testes automatizados |
| Docker / Docker Compose | Infraestrutura local e ambiente de testes |

## Organização do projeto

```text
hotelaria-reservas/
├── prisma/
│   └── schema.prisma
├── scripts/
│   └── test-integration.cjs
├── src/
│   ├── common/
│   │   ├── guards/
│   │   └── interceptors/
│   ├── integracoes/
│   │   ├── usuarios/
│   │   ├── quartos/
│   │   └── pagamentos/
│   ├── prisma/
│   ├── reservas/
│   │   ├── dto/
│   │   ├── reservas.controller.ts
│   │   ├── reservas.module.ts
│   │   ├── reservas.service.ts
│   │   ├── reservas-calculo.service.ts
│   │   ├── reservas-confirmacao.service.ts
│   │   ├── reservas-disponibilidade.service.ts
│   │   ├── reservas-validacao.service.ts
│   │   ├── reservas-usuarios-validacao.service.ts
│   │   ├── reservas-quartos-validacao.service.ts
│   │   └── reservas-pagamentos-validacao.service.ts
│   ├── app.module.ts
│   └── main.ts
├── test/
├── docker-compose.test.yml
└── package.json
```

A separação entre controllers, DTOs, services especializados, clientes de integração e persistência favorece a responsabilidade única, a manutenção e a testabilidade.

## Regras de negócio

### Criação da reserva

1. O check-in previsto não pode estar no passado e o checkout deve ser posterior ao check-in.
2. Cada reserva deve possuir exatamente um titular, autorizado para check-in.
3. Todos os hóspedes devem possuir cadastro ativo; o titular deve ter pelo menos 18 anos na data da solicitação.
4. O mesmo usuário não pode aparecer duas vezes na reserva.
5. Deve ser informado exatamente um entre `quartoId` e `tipoQuartoId`.
6. O quarto precisa estar ativo, disponível e comportar a quantidade de hóspedes.
7. Não pode existir conflito de período com outra reserva bloqueante do mesmo quarto.
8. O preço da diária deve ser positivo e compatível com a precisão e os limites monetários do banco.
9. A reserva é criada como `PENDENTE_PAGAMENTO`, com seus hóspedes e valores contratados.

Na seleção por categoria, o sistema filtra os quartos elegíveis, ordena seus identificadores e seleciona o primeiro candidato.

### Disponibilidade

Dois períodos se sobrepõem quando:

```text
checkin_existente < checkout_solicitado
E
checkout_existente > checkin_solicitado
```

Assim, uma hospedagem de 10 a 13 conflita com outra de 12 a 15, mas não com uma de 13 a 16.

Os estados bloqueantes considerados são `PENDENTE_PAGAMENTO`, `CONFIRMADA`, `EM_HOSPEDAGEM` e `CHECKOUT_REALIZADO`. A consulta de bloqueio de inativação verifica a existência de reservas nesses estados, independentemente do período.

### Valores e pagamentos

O valor total contratado corresponde ao preço da diária multiplicado pela quantidade de noites. Os valores são persistidos na reserva, preservando o preço originalmente acordado.

| Operação | Condição financeira |
|---|---|
| Confirmar | Pagamento `TOTAL` aprovado no crédito, no valor integral, ou `SINAL` aprovado no crédito, de exatamente 30% |
| Finalizar | Checkout realizado e pagamento total elegível ou sinal elegível acompanhado de `SALDO` aprovado no valor restante |

O sinal é arredondado para duas casas decimais pelo método `ROUND_HALF_UP`. O saldo corresponde à diferença entre o total e o sinal. A regra de finalização não exige crédito para o saldo.

Exemplo: para uma reserva de R$ 1.000,00, um sinal elegível de R$ 300,00 permite a confirmação; a finalização exige também o saldo aprovado de R$ 700,00 ou um pagamento total elegível.

## Ciclo de vida

```mermaid
stateDiagram-v2
    [*] --> PENDENTE_PAGAMENTO
    PENDENTE_PAGAMENTO --> CONFIRMADA: Pagamento elegível
    PENDENTE_PAGAMENTO --> CANCELADA: Cancelar
    CONFIRMADA --> CANCELADA: Cancelar
    CONFIRMADA --> EM_HOSPEDAGEM: Check-in
    EM_HOSPEDAGEM --> CHECKOUT_REALIZADO: Checkout
    CHECKOUT_REALIZADO --> FINALIZADA: Quitação integral
    FINALIZADA --> [*]
    CANCELADA --> [*]
```

As transições são condicionadas ao estado atual do registro no banco. Operações incompatíveis retornam HTTP 409. Check-in e checkout registram as datas efetivas. O cancelamento altera o status, sem excluir fisicamente a reserva.

## Persistência e concorrência

### Modelo de dados

```mermaid
erDiagram
    reserva ||--o{ hospede_reserva : possui
    reserva ||--o{ log_auditoria : relaciona
    reserva {
        string id PK
        bigint quarto_id
        date data_previsao_checkin
        date data_previsao_checkout
        datetime data_checkin
        datetime data_checkout
        enum status
        decimal valor_diaria_contratada
        decimal valor_total_contratado
    }
    hospede_reserva {
        string id PK
        string reserva_id FK
        string usuario_id
        enum tipo
        boolean autorizado_checkin
    }
    log_auditoria {
        string id PK
        string reserva_id FK
        string usuario_responsavel_id
        enum acao
        string valor_anterior
        string valor_novo
        datetime data_hora
    }
```

O modelo completo está em [`prisma/schema.prisma`](prisma/schema.prisma). Os identificadores de reservas e hóspedes usam UUID (`CHAR(36)`), o identificador do quarto usa `BIGINT` e os valores monetários usam `DECIMAL(10,2)`. Há uma restrição de unicidade sobre `(reserva_id, usuario_id)` e um índice sobre quarto e período. O modelo de auditoria está previsto no schema, sem afirmar que todos os fluxos já produzam logs de auditoria.

### Controle de concorrência

Para reduzir o risco de duas requisições simultâneas reservarem o mesmo quarto:

1. A disponibilidade é consultada durante as validações iniciais.
2. Dentro de uma transação Prisma com isolamento `Serializable`, a disponibilidade é consultada novamente.
3. Reserva e hóspedes são persistidos na mesma transação.
4. Conflitos transacionais `P2034` permitem até três tentativas no total; se persistirem, a API retorna HTTP 503.

Conflitos de disponibilidade retornam HTTP 409. Os testes incluem cenários de concorrência e rollback.

## Mensageria

O consumidor RabbitMQ é inicializado quando `RABBITMQ_URL` está configurada.

```mermaid
sequenceDiagram
    participant P as Pagamentos
    participant M as RabbitMQ
    participant R as Reservas
    participant D as MySQL
    P->>M: pagamento.aprovado
    M->>R: Entrega do evento
    R->>R: Validação do DTO
    R->>P: GET /pagamentos/reserva/:reservaId
    P-->>R: Dados financeiros
    R->>R: Validação do pagamento e status
    R->>D: Confirmação condicionada ao estado
    R-->>M: ACK
```

| Configuração | Valor |
|---|---|
| Evento | `pagamento.aprovado` |
| Fila | `reservas_pagamentos` |
| Fila de mensagens rejeitadas (DLQ) | `reservas_pagamentos_dlq` |
| Durabilidade | `true` |
| Confirmação automática (`noAck`) | `false` |
| Prefetch | `1` |

O recebimento do evento não basta para confirmar a reserva: o consumidor consulta Pagamentos por HTTP e verifica a elegibilidade do pagamento correspondente ao identificador recebido. Eventos inválidos e falhas técnicas recebem NACK sem reenvio; conflitos de negócio e reservas inexistentes recebem ACK. O encaminhamento para a DLQ depende de ela estar provisionada no broker. A fila durável, isoladamente, não garante a persistência de todas as mensagens nem entrega exatamente uma vez.

## API REST

Base local: `http://127.0.0.1:3002`  
Swagger: [http://127.0.0.1:3002/api](http://127.0.0.1:3002/api)

| Método | Rota | Finalidade | Chave interna |
|---|---|---|---|
| GET | `/` | Resposta básica da aplicação | Não |
| GET | `/health` | Verificar se a API responde | Não |
| POST | `/reservas` | Criar reserva | Não |
| GET | `/reservas` | Listar reservas | Não |
| GET | `/reservas/:id` | Consultar reserva | Não |
| POST | `/reservas/disponibilidade/consultar` | Consultar quartos indisponíveis | Sim |
| GET | `/reservas/quartos/:quartoId/bloqueio-inativacao` | Verificar bloqueio de inativação | Sim |
| PATCH | `/reservas/:id/confirmar` | Confirmar reserva | Sim |
| PATCH | `/reservas/:id/cancelar` | Cancelar reserva | Sim |
| PATCH | `/reservas/:id/checkin` | Realizar check-in | Sim |
| PATCH | `/reservas/:id/checkout` | Realizar checkout | Sim |
| PATCH | `/reservas/:id/finalizar` | Finalizar reserva | Sim |

As rotas internas exigem o cabeçalho `x-internal-api-key` com a chave compartilhada configurada no ambiente.

### Exemplo de criação

`POST /reservas` — `Content-Type: application/json`

```json
{
  "tipoQuartoId": "3",
  "dataPrevisaoCheckin": "2027-01-10",
  "dataPrevisaoCheckout": "2027-01-13",
  "hospedes": [
    {
      "usuarioId": "550e8400-e29b-41d4-a716-446655440000",
      "tipo": "TITULAR",
      "autorizadoCheckin": true
    }
  ]
}
```

Exemplo ilustrativo: substitua os identificadores por registros existentes e utilize datas válidas no momento da execução. Em caso de sucesso, a API retorna HTTP 201 e a reserva com status `PENDENTE_PAGAMENTO`.

### Principais códigos HTTP

| Código | Significado |
|---|---|
| 200 | Operação concluída |
| 201 | Reserva criada |
| 400 | Dados ou regras de criação inválidos |
| 401 | Chave interna ausente ou inválida |
| 404 | Recurso não encontrado |
| 409 | Conflito de disponibilidade, estado ou pagamento |
| 502 | Falha ou resposta inesperada de integração |
| 503 | Dependência indisponível ou conflito transacional persistente |

## Configuração e execução

### Pré-requisitos

- Git, Node.js e npm.
- MySQL com o schema de Reservas previamente provisionado.
- Microsserviços de Usuários e Quartos disponíveis para criação de reservas.
- Microsserviço de Pagamentos disponível para confirmação e finalização.
- RabbitMQ e filas provisionadas para o fluxo assíncrono.
- Acesso autorizado ao repositório e aos serviços utilizados.

### 1. Clonar e instalar

Exemplo para Windows PowerShell:

```powershell
git clone --branch integracao-pagamentos https://github.com/NHyde1977/hotelaria-reservas.git
Set-Location hotelaria-reservas
npm.cmd ci
```

### 2. Configurar o ambiente

Crie um arquivo `.env` na raiz. O exemplo abaixo é uma referência de configuração, não um arquivo de credenciais reais.

```dotenv
PORT=3002
DATABASE_URL="mysql://USUARIO:SENHA@HOST:3306/BANCO_RESERVAS"
USUARIOS_SERVICE_URL="http://127.0.0.1:3001"
QUARTOS_SERVICE_URL="http://127.0.0.1:3000"
PAGAMENTOS_SERVICE_URL="http://127.0.0.1:3004"
INTERNAL_API_KEY="SUBSTITUIR_PELA_CHAVE_COMPARTILHADA"
RABBITMQ_URL="amqp://USUARIO:SENHA@127.0.0.1:5672"
```

Utilize credenciais autorizadas, codifique caracteres especiais nas URLs quando necessário e não versione o `.env`. Na configuração acadêmica, Reservas utiliza o MySQL remoto do Senac; o banco local da porta 3307 é destinado aos testes de Reservas.

### 3. Gerar Prisma Client

```powershell
npx.cmd prisma generate
```

O schema foi definido a partir de um banco existente. Gerar o cliente não cria tabelas. Não execute `prisma db push` ou migrations contra o banco acadêmico sem autorização e planejamento.

### 4. Executar

```powershell
npm.cmd run start:dev
```

A aplicação escuta por padrão em `127.0.0.1:3002`. Para o ambiente integrado, inicialize a infraestrutura, os serviços de Usuários, Quartos e Pagamentos antes de Reservas, e depois Serviços Extras, API Gateway e frontend.

### 5. Verificar

```powershell
Invoke-RestMethod http://127.0.0.1:3002/health
```

O endpoint retorna `status`, `service` e `timestamp`. É uma verificação de atividade da API, não um teste completo das dependências.

## Testes

O projeto utiliza Jest para testes unitários e contempla integração HTTP e persistência em MySQL real.

```powershell
npm.cmd test -- --runInBand
npm.cmd run test:cov -- --runInBand
```

Os cenários incluem validações, cálculos monetários, disponibilidade, persistência, rollback, concorrência, transições de estado e processamento de eventos.

### Testes de integração com banco local

O arquivo [`docker-compose.test.yml`](docker-compose.test.yml) define um MySQL 5.7.30 para testes. O script `test:integration` carrega `.env.test` e exige que `DATABASE_URL` aponte para `127.0.0.1:3307/hotelaria_reservas_test`, evitando a execução acidental contra o banco acadêmico.

Em ambiente isolado, com a porta 3307 livre e sem container conflitante:

```powershell
docker compose -f docker-compose.test.yml up -d
```

Configure `.env.test` com a conexão local correspondente e provisione as três tabelas do schema no banco de testes antes de executar:

```powershell
npm.cmd run test:integration
```

> Não utilize o Compose de testes para substituir o container já existente no ambiente integrado. Os testes podem criar e excluir registros no banco local. A presença dos arquivos de testes não implica que todos estejam passando na versão atual; a suíte deve ser executada após a preparação do ambiente.

## Segurança e limitações

- DTOs e `ValidationPipe` global validam entradas e rejeitam propriedades não previstas.
- `InternalApiKeyGuard` compara a chave interna usando `timingSafeEqual`.
- O serviço escuta apenas na interface local, conforme a arquitetura acadêmica com API Gateway.
- `BigIntInterceptor` converte valores `bigint` em strings para serialização JSON.
- O cliente de Pagamentos utiliza timeout de cinco segundos e valida o formato da resposta.
- A chave interna não substitui autenticação e autorização por usuário. Os endpoints sem guard dependem da proteção do ambiente e do Gateway.

### Possíveis evoluções

- Expiração automática de reservas pendentes de pagamento.
- Persistência sistemática dos registros de auditoria.
- Validações adicionais de identidade e autorização no check-in.
- Idempotência e estratégias de reprocessamento de mensagens.
- Health checks de banco e broker, observabilidade e rastreamento distribuído.
- Revisão dos testes de integração conforme a evolução dos contratos entre serviços.

## Contexto acadêmico

**Projeto:** Vista do Paraíso — Projeto Integrador V  
**Curso:** Análise e Desenvolvimento de Sistemas — Faculdade Senac RJ  
**Responsável pelo microsserviço de Reservas:** Nilo Soares  
**Repositório:** [NHyde1977/hotelaria-reservas](https://github.com/NHyde1977/hotelaria-reservas)

Projeto acadêmico. O `package.json` declara `UNLICENSED`; nenhuma licença de código aberto é presumida.
