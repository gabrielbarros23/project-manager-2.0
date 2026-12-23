# Project Management API

REST API for project and task management, built with NestJS, Prisma and PostgreSQL.

The application allows users to create projects, manage project members and create tasks with assigned users, including authentication and role-based authorization.

The application aims to be simple but with well-defined authorization rules.
## Technologies

- Node.js
- TypeScript
- NestJS
- Prisma ORM
- PostgreSQL
- JWT
- bcrypt
- class-validator

## Features

### Authentication
- User registration
- User login
- Password hashing with bcrypt
- JWT-based authentication
- Protected routes

### Projects
- Create projects
- Update projects
- Delete projects
- Add and remove project members
- Project roles: OWNER, ADMIN and MEMBER
- Get user projects with filter (title,description,members)

### Tasks
- Create tasks
- Update tasks
- Delete tasks
- Filter tasks with filter (title,priority,status,dueData,members,projects)
- Assign and Unassign multiple users to tasks

### Authorization
- Role-based access control
- Project ownership validation
- Admin permissions
- Project membership validation

## SCHEMAS

```mermaid
erDiagram
    USER ||--o{ PROJECT_MEMBERS : "participates in"
    PROJECT ||--o{ PROJECT_MEMBERS : has
    PROJECT ||--o{ TASK : has
    USER ||--o{ TASK_MEMBERS : "assigned to"
    TASK ||--o{ TASK_MEMBERS : has

    USER {
        Int id
        String email
        String name
        String password
        DateTime createdAt
        DateTime updatedAt
    }
    
    PROJECT_MEMBERS {
        Int userId
        Int projectId
        ProjectRole role
    }

    PROJECT {
        Int id
        String title
        String description
        DateTime createdAt
        DateTime updatedAt
    }

     TASK_MEMBERS {
        Int userId
        Int taskId
    }

    TASK {
        Int id
        String title
        String description
        TaskStatus status
        TaskPriority priority
        DateTime dueDate
        Int projectId
        DateTime createdAt
        DateTime updatedAt
    }

   

```

## Running with Docker

### Prerequisites

* Docker
* Docker Compose

### Environment Variables

Copy the example file. Its default values already work for local use:

```bash
cp .env-example .env
```

### Start the application

Build the image and start the API and PostgreSQL containers:

```bash
docker compose up --build
```

The migrations run automatically. The API will be available at:

```text
http://localhost:3333
```

To stop the containers:

```bash
docker compose down
```

## Running without Docker

You need Node.js 22 and a PostgreSQL database. In `.env`, change the host in `DATABASE_URL` from `postgres` to `localhost`, then run:

```bash
npm install
npx prisma generate
npx prisma migrate deploy
npm run start:dev
```

In this mode the API runs at http://localhost:3000. To use the front-end with it, set `API_PROXY_TARGET=http://localhost:3000` in the front-end `.env`.

## Insomnia setup

Import [this file](./insomnia/ProjectManager) into Insomnia.

[![Run in Insomnia](https://github.com/user-attachments/assets/56736d74-ca2b-460c-b08e-091d0e9bf159)](./insomnia/ProjectManager)
