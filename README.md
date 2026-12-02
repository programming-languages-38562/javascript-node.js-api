# Orders API

A Node.js and Express API backed by Prisma and MySQL. The order model stores customer name, product name, quantity, and order date.

## Requirements

- Node.js and npm compatible with the locked dependencies.
- A local MySQL server and database.

## Setup

From the repository root:

```sh
npm ci
```

Create a local `.env` file with your own database connection:

```dotenv
DATABASE_URL="mysql://USER:PASSWORD@localhost:3306/orders_db"
```

Apply the committed migrations to your local database and generate the Prisma client:

```sh
npx prisma migrate deploy
npx prisma generate
npm run dev
```

`npm start` runs the server without nodemon. The API listens on `http://localhost:3000`, with order routes under `/api/orders`. Check `src/routes/` and `src/controllers/` for supported methods and request validation.

## Structure

- `src/index.js`: Express startup and JSON middleware.
- `src/routes/`: route definitions.
- `src/controllers/`: request handlers.
- `src/services/`: service logic.
- `src/config/`: shared configuration.
- `prisma/schema.prisma`: MySQL datasource and `Order` model.
- `prisma/migrations/`: database migrations.

The Prisma generator writes to `generated/prisma/`; imports should match that configured output if troubleshooting client initialization. Use a local development database for this coursework project.

## Attribution

This repository is a fork of [programming-languages-38562/javascript-node.js-api](https://github.com/programming-languages-38562/javascript-node.js-api).
