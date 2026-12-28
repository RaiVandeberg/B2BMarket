# B2BMarket

E-commerce B2B construído com microsserviços em Java e Spring Boot.

## Stack

- Java 21, Spring Boot 3.5, Gradle 9 (multi-project)
- PostgreSQL 17 + Flyway
- Spring Cloud Contract, WireMock e Rest Assured nos testes
- Docker Compose para o ambiente local

## Estrutura do repositório

Cada microsserviço e a documentação ficam em um submódulo próprio:

| Caminho | Repositório | Descrição |
|---|---|---|
| `microservicos/ordering` | [B2BMarket-ordering](https://github.com/RaiVandeberg/B2BMarket-ordering) | Clientes, carrinho de compras e pedidos |
| `microservicos/billing` | [B2BMarket-billing](https://github.com/RaiVandeberg/B2BMarket-billing) | Faturas, cartões de crédito e pagamentos |
| `microservicos/product-catalog` | [B2BMarket-product-catalog](https://github.com/RaiVandeberg/B2BMarket-product-catalog) | Catálogo de produtos |
| `docs` | [B2BMarket-docs](https://github.com/RaiVandeberg/B2BMarket-docs) | OpenAPI (`docs/openapi/ordering.yml`) e modelo de domínio |
| `etc` | — | Scripts do Postgres e mocks do WireMock usados pelo Docker Compose |

Para clonar já com os submódulos:

```bash
git clone --recurse-submodules https://github.com/RaiVandeberg/B2BMarket.git
```

Se já clonou sem eles:

```bash
git submodule update --init --recursive
```

## Ambiente local

Suba a infraestrutura com:

```bash
docker compose up -d
```

| Serviço | Porta | Para que serve |
|---|---|---|
| `b2bmarket-postgres` | 5432 | PostgreSQL de todos os serviços (usuário e senha `postgres`) |
| `wiremock` | 8787 | Mocks da transportadora Rapidex, do product-catalog e do FastPay (`etc/wiremock`) |
| `fastpay` | 9995 | Simulador do gateway de pagamento FastPay (ver [FastPay](#fastpay)) |

Na primeira subida, o script `etc/postgres/init-user-db.sh` cria os bancos `fastpay`, `ordering`, `billing`, `ordering_test` e `billing_test`.

> O script só roda quando o volume `b2bmarket-postgres` é criado. Se o volume já existia antes de um banco novo entrar no script, crie o banco na mão:
>
> ```bash
> docker compose exec b2bmarket-postgres psql -U postgres -c "CREATE DATABASE fastpay;"
> ```

## Microsserviços

| Serviço | Porta | Banco | Como rodar |
|---|---|---|---|
| ordering | 8080 | `ordering` | `./gradlew :ordering:bootRun` |
| billing | 8082 | `billing` | `./gradlew :billing:bootRun` |
| product-catalog | 8083 | — | `./gradlew :product-catalog:bootRun` |

O ordering e o billing aplicam as migrations do Flyway ao subir. O ordering também carrega os dados de exemplo de `db/testdata`.

Para subir só os stubs do product-catalog (gerados pelo Spring Cloud Contract) na porta 8083, use `etc/wiremock/stub-runner/run-product-catalog-stub.sh`.

## Testes

Os testes de integração rodam no Postgres de verdade (`ordering_test` e `billing_test`), então o `b2bmarket-postgres` precisa estar de pé. Os testes do billing também precisam do `wiremock`, que faz o papel do FastPay na porta 8787.

```bash
./gradlew :ordering:test :ordering:contractTest :ordering:integrationTest
./gradlew :billing:test :billing:integrationTest
```

- O banco de teste é limpo pelo callback `db/clean/afterMigrate.sql` do Flyway e por `@Sql` nos testes.
- Os testes do ordering sobem WireMocks embutidos nas portas 8781 (product-catalog) e 8782 (Rapidex), para não brigar com o WireMock do Docker na 8787.

## FastPay

O FastPay é um simulador de gateway de pagamento que o billing vai usar para cartões de crédito e pagamentos. Ele roda no Docker Compose e guarda os dados no banco `fastpay`.

- Código e documentação oficial: [algaworks/fastpay](https://github.com/algaworks/fastpay)
- OpenAPI: [`openapi.yml`](https://github.com/algaworks/fastpay/blob/main/openapi.yml)
- URL base local: `http://localhost:9995/api/v1`

### Autenticação

Toda requisição leva o header `Token`. Sem ele, a resposta é `400`.

| Token | Valor (desenvolvimento) | Usado em |
|---|---|---|
| público | `tDBmh0ZiDrmaZ8BVQD7i9UYdcj9KtZUk` | Tokenização de cartão (`/public/...`) |
| privado | `SSEewtC6Ps5yJLdB6SJmh1bqJXgRbCdf8ocDj2hU` | Todo o resto |

### Fluxo de pagamento com cartão

1. `POST /public/tokenized-cards` (token público): envia os dados do cartão e recebe um `tokenizedCard`, que vale 2 minutos.
2. `POST /credit-cards` (token privado): salva o cartão a partir do `tokenizedCard` e de um `customerCode`, e recebe o `id` do cartão (`cc_...`).
3. `POST /payments` (token privado): cria o pagamento com o `creditCardId`, um `referenceCode` e um `replyToUrl`. A resposta já traz o primeiro status.
4. Depois, o FastPay avisa a mudança de status no `replyToUrl` (webhook) com `paymentId`, `referenceCode`, `status`, `method` e `notifiedAt`.

### Endpoints

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/public/tokenized-cards` | Tokeniza um cartão |
| `POST` | `/credit-cards` | Salva um cartão tokenizado para um cliente |
| `GET` | `/credit-cards?customerCode=` | Lista os cartões de um cliente |
| `GET` | `/credit-cards/{creditCardId}` | Busca um cartão |
| `DELETE` | `/credit-cards/{creditCardId}` | Remove um cartão |
| `POST` | `/payments` | Cria e captura um pagamento |
| `GET` | `/payments` | Lista pagamentos (paginado) |
| `GET` | `/payments/{paymentId}` | Busca um pagamento |
| `PUT` | `/payments/{paymentId}/refund` | Estorna um pagamento pago |
| `PUT` | `/payments/{paymentId}/cancel` | Cancela um pagamento pendente |

Métodos de pagamento: `CREDIT` e `GATEWAY_BALANCE`.
Status: `PENDING`, `PROCESSING`, `FAILED`, `PAID`, `CANCELED` e `REFUNDED`.

### Cartões de teste

O status do pagamento depende do número do cartão. Qualquer outro número sai com bandeira `UNKNOWN` e pagamento `FAILED`.

| Cartão | Bandeira | Status na resposta | Status no webhook |
|---|---|---|---|
| 5120350100064537 | Master | PENDING | PROCESSING |
| 5120350100064545 | Master | PROCESSING | PAID |
| 5120350100064552 | Master | PROCESSING | FAILED |
| 5120350100064560 | Master | PAID | REFUNDED |
| 4622943127011022 | Visa | PAID | PAID |
| 4622943127011030 | Visa | FAILED | FAILED |
| 4622943127011048 | Visa | PENDING | PENDING |
| 4622943127011055 | Visa | REFUNDED | REFUNDED |
| 4622943127011060 | Visa | PENDING | PENDING |
