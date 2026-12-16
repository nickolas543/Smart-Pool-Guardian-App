# Smart Pool Guardian: Pool Water Monitoring System

![Home page of Smart Pool Guardian](docs/home.jpg)

## Hi, I'm Nickolas 👋

I'm a systems engineer. I build websites, web systems and applications.

This project is a web system I built with my team at UPC, in Peru. This repository brings together its two parts, the Angular frontend and the Spring Boot backend, with the full commit history of both.

---

## About the project

Pool water has to stay within safe levels of pH, chlorine and temperature. When nobody tracks those values, problems such as algae are noticed too late.

Smart Pool Guardian keeps the record of every pool in one place. Users register their pools and water measurements, follow the history, receive notifications and get a short care recommendation based on the latest measurement.

The interface is in Spanish.

### Modules

| Module | What it does | Who sees it |
| --- | --- | --- |
| **Home page** | Presents the system, with sign-up and login | Everyone |
| **Dashboard** | Summary of the system and recommendations for each pool | Logged-in users |
| **Pools** | Register, edit and remove pools | Logged-in users |
| **Measurements** | Record water values and review the history | Logged-in users |
| **Notifications** | Read and unread messages | Logged-in users |
| **Users** | Manage accounts | Admin and developer |
| **Reports** | Evaluations by status, measurements by type, algae risk and inactive users | Admin and developer |
| **Roles** | Manage the roles of the system | Developer |

## Features

- **Detailed water records**: pH, chlorine, temperature, turbidity, alkalinity, calcium hardness, color, smell and algae
- **Care recommendations** written by the Google Gemini API from the latest measurement of a pool
- **Algae risk report** for the pools of a user
- **Login with tokens** that expire after 2 hours, and passwords stored with BCrypt
- **Menu by role**, so each person sees the modules they need
- **API documentation** generated with Swagger

## Tech stack

- **Frontend:** Angular 21, TypeScript and Tailwind CSS 4
- **Backend:** Java 17, Spring Boot 4, Spring Security with JWT, and Spring Data JPA
- **Database:** PostgreSQL
- **External service:** Google Gemini API

## Project structure

```text
.
├── backend/                   REST API
│   ├── .env.example           Settings to fill in
│   └── src/main/java/pe/upc/smartpoolguardian/
│       ├── controllers/       Endpoints
│       ├── servicesimplements/  Business rules
│       ├── repositories/      Database queries
│       ├── entities/          Tables
│       └── securities/        Login, tokens and permissions
├── frontend/                  Web application
│   └── src/app/
│       ├── components/        Pages and modules
│       ├── services/          Calls to the API
│       └── models/            Data types
└── docs/                      Images
```

## Run it locally

You need [Java](https://adoptium.net) 17, [Node.js](https://nodejs.org) 22.12 or newer, and [PostgreSQL](https://www.postgresql.org/download/).

### 1. Database

Create an empty database:

```sql
CREATE DATABASE "SMARTPOOLGUARDIAN";
```

### 2. Backend

Copy `backend/.env.example` to `backend/.env` and fill in the values. The file explains each one:

| Variable | Purpose |
| --- | --- |
| `DB_PASS` | Password of the local `postgres` user |
| `JWT_SECRET` | Signs the login tokens |
| `GEMINI_API_KEY` | Enables the recommendations |

Start the API from the `backend` folder:

```bash
./mvnw spring-boot:run
```

On Windows, use `.\mvnw.cmd spring-boot:run`. The API runs at `http://localhost:8080`, and its documentation is at `http://localhost:8080/swagger-ui.html`.

The tables are created on the first start. After that, add the roles once, in this order:

```sql
INSERT INTO rol (tipo_rol) VALUES ('USER'), ('ADMIN'), ('DEV');
```

### 3. Frontend

```bash
cd frontend
npm install
npm start
```

Open `http://localhost:4200` and create an account.

## Credits

Built as a team project at UPC by [nickolas543](https://github.com/nickolas543), [juandieuu](https://github.com/juandieuu), [SuruiDC](https://github.com/SuruiDC), [SlayerBlank](https://github.com/SlayerBlank), [Suruya31](https://github.com/Suruya31) and [DanteMDG](https://github.com/DanteMDG).

Original repositories: [backend](https://github.com/juandieuu/Smart-Pool-Guardian) and [frontend](https://github.com/nickolas543/Smart-Pool-Guardian-FrontEnd).
