<h1 align="center">Real Estate Management System</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Java-22-ED8B00?logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.3-6DB33F?logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" />
</p>

A full-stack property management platform with a **React** front end and a **Spring Boot REST API** backed by **MySQL**. Admins manage users, agents list and manage properties, and clients browse, filter and buy or rent properties.

🎥 **[Watch the demo video](https://drive.google.com/file/d/13dRw4YTHsEMPFF07qHmSHO1dSYsvYFZJ/view)**

## Features

- Registration and login with role-based dashboards for **admin**, **agent** and **client**
- Property listings with images, search and filters
- Agents create, edit and delete their listings and see interested tenants
- Admins manage all users (create, update, delete)
- Transactions for property purchases and rentals, with an order summary
- Responsive UI built with React Router and React Hook Form

## Screenshots

<p align="center">
  <img src="github-pictures/home.jpeg" alt="Home page" width="420" />
  <img src="github-pictures/Properties.jpeg" alt="Property listings" width="420" />
</p>
<p align="center">
  <img src="github-pictures/login.jpeg" alt="Login" width="420" />
  <img src="github-pictures/Contact.jpeg" alt="Contact page" width="420" />
</p>

## Architecture

```
React (port 3000) ──axios──▶ Spring Boot REST API (port 8090) ──JPA/Hibernate──▶ MySQL
```

The backend in `RSE/` follows a layered design: **controller → service → repository → model**.

| Resource | Base path | Examples |
|---|---|---|
| Users | `/api/users` | `POST /login`, `POST /register` |
| Admin | `/api/admin` | `GET/POST /users`, `PUT/DELETE /users/{id}` |
| Properties | `/api/properties` | `POST /create`, `GET /all`, `GET /get/{id}`, `PUT /update/{id}`, `DELETE /delete/{id}`, `GET /image/{id}` |
| Agents | `/api/agents` | `GET/POST /interested-tenants` |
| Transactions | `/api/transactions` | `GET /getall`, `GET /{id}`, `POST /save`, `DELETE /{id}` |

## Run locally

**Requirements:** Java 22, Maven (or the included wrapper), Node.js 18+, MySQL 8.

### 1. Backend

```bash
cd RSE
./mvnw spring-boot:run          # Windows: mvnw.cmd spring-boot:run
```

The API starts on `http://localhost:8090` and creates the `rems_sample` database on first run. To use other credentials, set `DB_URL`, `DB_USERNAME` and `DB_PASSWORD` (defaults: local MySQL, user `root`, password `root`).

### 2. Front end

```bash
npm install
npm start                       # http://localhost:3000
```

## Project structure

```
RSE/                 Spring Boot backend
  src/main/java/com/example/rse/
    controller/      REST controllers
    service/         Business logic
    repository/      Spring Data JPA repositories
    model/           JPA entities (User, Property, Transaction, InterestedTenant)
src/                 React front end (pages, components, axios client)
github-pictures/     Screenshots
```
