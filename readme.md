# Project Management System (PMS)

A full-stack **Project Management System** with a **Node.js + Express backend**, **React + Vite frontend**, and **MongoDB**, fully containerized using **Docker Compose** for local development.

---

## Tech Stack

### Backend

- Node.js
- Express
- MongoDB (Mongoose)
- Handlebars
- Tailwind CSS
- JWT Authentication

### Frontend

- React
- Vite
- Redux Toolkit
- React Router
- Tailwind CSS

### Infrastructure

- Docker
- Docker Compose

---

## Project Structure

```
pms/
├── backend/
│   ├── app.js
│   ├── src/
│   ├── public/
│   ├── uploads/
│   ├── package.json
│   ├── Dockerfile
│   └── .env
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   ├── Dockerfile
│   └── .env
│
├── docker-compose.yml
└── README.md
```

---

## Prerequisites

- Docker (v20+)
- Docker Compose v2+

Check installation:

```
docker -v
docker compose version
```

---

## Environment Configuration

### Backend (`backend/.env`)

```
PORT=3000
MONGO_URI=mongodb://mongo:27017/project_management_system_db
JWT_SECRET=supersecretkey
BCRYPT_SALT_ROUNDS=10
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
```

⚠️ Use `mongo` as the hostname (Docker service name), not `localhost`.

---

### Frontend (`frontend/.env`)

```
VITE_API_BASE_URL=http://localhost:3000/
VITE_API_VERSION=v1
VITE_APP_NAME=Project Management System
```

---

## Running the Application (Docker)

From the project root (`pms/`):

### Build containers

```
docker compose build
```

### Start containers

```
docker compose up
```

Or run in detached mode:

```
docker compose up -d
```

### Run seeders

```
docker compose exec pms-backend sh

node src/database/seeder/index.js
```

---

## Application URLs

| Service  | URL                            |
| -------- | ------------------------------ |
| Frontend | http://localhost:5173          |
| Backend  | http://localhost:3000          |
| MongoDB  | Internal (Docker network only) |

MongoDB is not exposed to the host to avoid port conflicts.

---

## Dummy User Credentials(Will be there after running seeder)

| Service       | URL                       |
| --------------|-------------------------- |
| Email address | surajcn6472@gmail.com     |
| Password      | password                  |


---

## Logs & Debugging

### View logs

```
docker compose logs backend #(backend -> service name)
docker compose logs frontend
docker compose logs mongo
docker compose logs -f backend
```

### Check running containers

```
docker ps
```

---

## File Uploads

Uploaded files are stored at:

```
backend/uploads/
```

To persist uploads across rebuilds, ensure volume mapping is enabled in `docker-compose.yml`.
