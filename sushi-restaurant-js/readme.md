# Sushi Restaurant

A full-stack sushi restaurant website where customers can browse menu categories, build an order, and submit it for a table. The frontend is built with React and Vite, while the backend is an Express API backed by PostgreSQL and Prisma.

## Features

- Restaurant pages for the home page, about, menu, contact, and stories
- Menu categories and products loaded from the backend
- Order form for a customer's name and table number
- Order items, quantities, and totals
- REST API for categories, products, and orders

## Tech Stack

- Frontend: React, Vite, React Router, Axios, and Bootstrap
- Backend: Node.js and Express
- Database: PostgreSQL with Prisma ORM

## Requirements

- Node.js 20 or newer
- npm
- PostgreSQL

## Getting Started

Run the backend and frontend in separate terminals.

### 1. Configure the database

Create a PostgreSQL database for the project, for example `sushi_db`. In the `backend` directory, create a `.env` file with your database connection string:

```env
DATABASE_URL="postgresql://YOUR_USER:YOUR_PASSWORD@localhost:5432/sushi_db?schema=public"
PORT=3000
```

Replace `YOUR_USER` and `YOUR_PASSWORD` with your PostgreSQL credentials.

### 2. Install dependencies and set up the backend

From the `sushi-restaurant-js` directory:

```powershell
cd backend
npm install
npx prisma migrate dev
npx prisma generate
```

Start the API from the same directory. Node.js 20 reads the backend `.env` file with `--env-file`:

```powershell
node --env-file=.env src/app.js
```

The API listens on `http://localhost:3000` by default.

### 3. Install dependencies and start the frontend

Open a second terminal and, from the `sushi-restaurant-js` directory, run:

```powershell
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`. The Vite development server proxies frontend requests from `/api` to the backend at `http://localhost:3000`.

## Populate the Menu

The database starts without categories or products. Create categories first, then use their generated IDs when creating products. You can send these requests with an API client such as Postman.

Create a category:

```http
POST http://localhost:3000/categories
Content-Type: application/json
```

```json
{
  "name": "Main dishes"
}
```

Create products (the endpoint expects an array). Replace `categoryId` below with the ID returned when creating the category:

```http
POST http://localhost:3000/products
Content-Type: application/json
```

```json
[
  {
    "name": "Salmon sushi",
    "description": "Fresh salmon served over seasoned rice.",
    "price": 12,
    "categoryId": 1
  }
]
```

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/categories` | List menu categories |
| `POST` | `/categories` | Create a category |
| `GET` | `/products?category=NAME` | List products in a category |
| `POST` | `/products` | Create products from a JSON array |
| `GET` | `/orders` | List orders |
| `POST` | `/orders` | Create an order |

## Useful Frontend Commands

Run these from the `frontend` directory:

```powershell
npm run lint
npm run build
npm run preview
```

`npm run preview` serves the production build locally; run `npm run build` first.
