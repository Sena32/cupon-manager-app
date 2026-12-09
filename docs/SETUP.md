# Setup: Cupon Manager

## Pré-requisitos

| Ferramenta | Versão | Como verificar |
|---|---|---|
| Docker | com Docker Compose | `docker-compose --version` |
| Node.js | 14+ | `node --version` |
| yarn | 1.x | `yarn --version` |

## Configuração do banco (leia antes de rodar)

Hoje a API **não lê** as variáveis do `.env`: a conexão está escrita em `server/src/config/database.js` e aponta para um banco remoto no Heroku. Para rodar localmente, edite esse arquivo para usar o PostgreSQL do Docker Compose (host `postgres`, porta `5432`, banco `cupoon-db`) ou, melhor, troque os valores por `process.env.DB_HOST`, `process.env.DB_USER`, `process.env.DB_PASS` e `process.env.DB_NAME`.

Variáveis previstas em `server/.env`:

| Variável | Descrição | Exemplo |
|---|---|---|
| `NODE_ENV` | Ambiente | `development` |
| `DB_HOST` | Host do PostgreSQL | `postgres` |
| `DB_USER` | Usuário do banco | `postgres` |
| `DB_PASS` | Senha do banco | `<senha>` |
| `DB_NAME` | Nome do banco | `cupoon-db` |
| `PORT` | Porta da API | `3333` |

## Rodando a API com Docker Compose

```bash
cd server
docker-compose up -d
```

| Serviço | Endereço |
|---|---|
| API | http://localhost:3333 |
| Adminer (administração do banco) | http://localhost:8080 |
| PostgreSQL | rede interna do Compose |

O container da API espera o PostgreSQL ficar disponível (`wait-for.sh`), roda as migrations (`yarn sequelize db:migrate`) e sobe o servidor (`init.sh`).

## Rodando a API sem Docker

```bash
cd server
yarn install
yarn sequelize db:migrate
yarn start
```

O `yarn start` usa o nodemon com o sucrase para rodar o código com `import`/`export`.

## Rodando o front-end

```bash
cd web
yarn install
yarn start
```

Abra http://localhost:3000. A URL da API está fixa em `web/src/services/api.js` (`http://localhost:3333`).

## Problemas comuns

| Sintoma | Solução |
|---|---|
| A API não conecta no banco | A conexão está fixa em `server/src/config/database.js`; ajuste o arquivo como descrito acima. |
| Erro 500 ao atualizar um cupom | Bug conhecido quando o id não existe. |
| O front-end não carrega os cupons | Confira se a API está em `http://localhost:3333`. |
