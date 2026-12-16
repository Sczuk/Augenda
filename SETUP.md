## Ambiente local com Docker

O ambiente sobe o Keycloak e dois Postgres independentes: um para o Keycloak e outro para a aplicação.

Copie o arquivo de exemplo e ajuste os valores, principalmente as senhas:

```bash
cp .env.example .env
```

As variáveis do `.env` são `KC_DB_NAME`, `KC_DB_USER`, `KC_DB_PASSWORD` (banco do Keycloak), `KC_ADMIN_USER`, `KC_ADMIN_PASSWORD` (administrador do Keycloak) e `APP_DB_NAME`, `APP_DB_USER`, `APP_DB_PASSWORD` (banco da aplicação).

Depois, suba os containers e acompanhe o Keycloak até ele iniciar, o que leva cerca de um minuto na primeira vez:

```bash
docker compose up -d
docker compose logs -f keycloak
```

O console do Keycloak fica em `http://localhost:8080` e o banco da aplicação em `localhost:5432`.

Para parar, use `docker compose down`. Para apagar também os dados dos dois bancos, use `docker compose down -v`. As credenciais só são aplicadas na primeira inicialização, então para trocar uma senha depois é preciso recriar os volumes com `down -v`.

O Keycloak roda em modo `start-dev`, indicado apenas para desenvolvimento.