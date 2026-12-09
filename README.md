<div align="center">

# Cupon Manager

**Monorepo de estudo com uma API em Node.js e um front-end em React para cadastrar e consultar cupons de desconto.**

![Linguagem](https://img.shields.io/github/languages/top/Sena32/cupon-manager-app)
![Status](https://img.shields.io/badge/status-estudo-yellow)

[Documentação](docs/) · [Reportar problema](https://github.com/Sena32/cupon-manager-app/issues)

</div>

## Sobre

Projeto fullstack de estudo com duas partes: a API em `server/` (Express e Sequelize, com PostgreSQL) e o front-end em `web/` (React). O objetivo é cadastrar, atualizar e listar cupons de desconto, com regras de validade por data.

## Funcionalidades

- Listagem de cupons com filtro por status e por período de validade
- Cadastro de cupom com validação de dados (yup) e regras de datas
- Atualização de cupom
- Front-end React com página inicial e listagem

## Stack

Node.js · Express · Sequelize · PostgreSQL · yup · React 16 · styled-components · Docker Compose

## Como rodar

Pré-requisitos: Docker com Docker Compose (para a API e o banco) e Node.js com yarn (para o front-end).

```bash
cd server && docker-compose up -d      # API em http://localhost:3333
cd ../web && yarn install && yarn start   # front-end em http://localhost:3000
```

Variáveis de ambiente, migrations e execução sem Docker em [docs/SETUP.md](docs/SETUP.md).

## Testes

Ainda não há testes automatizados. Próximo passo: testes da API com Jest e supertest para cadastro e atualização de cupons.

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md): endpoints, camadas da API, modelo de dados e pontos de atenção
- [Setup](docs/SETUP.md): variáveis de ambiente, Docker, migrations e front-end

## O que estudei aqui

- API REST com Express e ORM Sequelize, com migrations
- Validação de entrada com yup e regras de negócio com datas (date-fns)
- Front-end React consumindo a API com Axios
- Ambiente com Docker Compose (API, PostgreSQL e Adminer)

## Roadmap

- [x] Listagem com filtros, cadastro e atualização de cupons
- [x] Integração entre API e front-end
- [ ] Ler a configuração do banco de variáveis de ambiente e tirar o `.env` do repositório
- [ ] Responder 404 ao atualizar um cupom que não existe e validar antes de converter as datas
- [ ] Exclusão de cupons
- [ ] Testes da API

---
<div align="center">

Feito por <a href="https://github.com/Sena32">Ailton Sena</a>

[![GitHub Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sena32/)
[![Linkedin Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ailtonsenap/)

</div>
