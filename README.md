# Project Manager 2.0

Aplicação full stack para organizar projetos e tarefas em equipe. Cada projeto tem membros com papéis (OWNER, ADMIN e MEMBER), e o papel define o que cada pessoa pode fazer.

![Quadro de tarefas de um projeto](docs/imagens/quadro.png)

## O que dá para fazer

- Criar conta e entrar, com JWT em cookie httpOnly
- Criar projetos e adicionar pessoas, cada uma com um papel
- Criar tarefas com status, prioridade, prazo e responsáveis
- Buscar e filtrar projetos e tarefas

## Stack

- **Back-end:** Node.js, TypeScript, NestJS, Prisma e PostgreSQL
- **Front-end:** React, TypeScript, Vite e TanStack Query
- **Ambiente:** Docker Compose

## Como rodar

Você precisa do Docker e do Node.js 22, com as portas 3333, 5432 e 5173 livres.

1. Suba a API e o banco:

   ```bash
   git clone https://github.com/gabrielbarros23/project-manager-2.0.git
   cd project-manager-2.0/projectmanager-BackEnd
   cp .env-example .env
   docker compose up --build
   ```

2. Em outro terminal, na pasta `project-manager-2.0`, inicie o front-end:

   ```bash
   cd projectmanager-FrontEnd
   npm install
   npm run dev
   ```

3. Abra http://localhost:5173 e crie uma conta.

## Sobre o desenvolvimento

Escrevi o back-end para aprender NestJS, e o histórico de commits está no repositório [Project-Manager](https://github.com/gabrielbarros23/Project-Manager). O front-end foi escrito com IA (Claude), para a API ter uma interface.

Mais detalhes no README do [back-end](projectmanager-BackEnd/README.md) e do [front-end](projectmanager-FrontEnd/README.md).

## Autor

Gabriel Barros Bezerra · [LinkedIn](https://www.linkedin.com/in/gabriel-barros-bezerra/) · [GitHub](https://github.com/gabrielbarros23)
