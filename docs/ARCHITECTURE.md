# Arquitetura: Cupon Manager

## Visão geral

Monorepo com duas aplicações independentes: a **API** em `server/` (Express + Sequelize + PostgreSQL, com o código moderno compilado em tempo de execução pelo sucrase) e o **front-end** em `web/` (React 16 com Create React App), que chama a API por Axios.

```mermaid
flowchart LR
    Web[web/<br/>React] -->|Axios · localhost:3333| API[server/<br/>Express]
    API --> Routes[routes.js]
    Routes --> Ctrl[CuponController]
    Ctrl --> Validate[CuponValidate<br/>yup]
    Ctrl --> Model[Models Sequelize<br/>Cupon, User]
    Model --> DB[(PostgreSQL)]
```

## Endpoints

Base URL: `http://localhost:3333`

| Rota | Método | Descrição |
|---|---|---|
| `/` | `GET` | Lista os cupons; aceita os filtros `status`, `dateExpirationStart` e `dateExpirationEnd` na query string |
| `/Cupons` | `POST` | Cria um cupom |
| `/Cupons/:id` | `PUT` | Atualiza um cupom pelo id |

## Módulos

| Módulo | Responsabilidade | Pasta |
|---|---|---|
| Rotas | Definição dos endpoints | `server/src/routes.js` |
| Controller | Listagem com filtros, cadastro e atualização | `server/src/app/controllers` |
| Models | `Cupon`, `User` e a validação com yup (`CuponValidate`) | `server/src/app/models` |
| Banco | Conexão do Sequelize e migrations | `server/src/database`, `server/src/config` |
| Front-end | Páginas (`containers/Home`, `containers/List`), componentes e cliente Axios | `web/src` |

## Modelo de dados

```mermaid
erDiagram
    USER ||--o{ CUPON : "cupons"
    CUPON {
        string code
        string description
        decimal value
        date expiration_date
        date use_date
        enum status "active | expired | utilized"
    }
    USER {
        string email
    }
```

As tabelas são criadas pelas migrations em `server/src/database/migratios/`.

## Pontos de atenção

- `server/src/config/database.js` tem as credenciais de um banco PostgreSQL no Heroku escritas no código, e o arquivo `server/.env` está versionado. A configuração deve vir de variáveis de ambiente, e a credencial do Heroku precisa ser rotacionada ou o banco desativado.
- O `update` retorna erro 500 quando o id não existe.
- As datas são convertidas antes da validação, e o update aceita qualquer campo.
- O front-end está incompleto e a URL da API está fixa em `web/src/services/api.js`.
- Não há testes.
