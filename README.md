# Job Tracker

A full-stack MERN application for tracking job applications. Users create an account, log in, and manage their applications from a personal dashboard that shows status counts, search and filtering.

**[Live Demo](https://job-tracker-q33anwyy8-muhamed-shahids-projects.vercel.app/)**

> **Note:** the backend API is hosted on Render and may be unavailable at times, for example while the service is sleeping or down. If it is unavailable, the frontend still loads but registration and login will not work.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20.19%2B-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?logo=mongodb&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [API Reference](#api-reference)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## About

Keeping track of job applications across spreadsheets and notes gets messy quickly. Job Tracker puts every application in one place and shows where each one stands. I built it to practise building a complete MERN application from scratch, covering a REST API, JWT authentication, a MongoDB data model, and a React frontend deployed to the cloud.

## Features

- **Authentication:** register and log in with email and password. Passwords are hashed with bcrypt, and sessions use JSON Web Tokens that expire after one day.
- **Protected dashboard:** only logged-in users can open the dashboard. Unauthenticated visitors are redirected to the login page.
- **Job management:** add, edit and delete job applications (company, position and status).
- **Per-user data:** each user sees and changes only their own applications. The API checks ownership on update and delete.
- **Status tracking:** the data model supports four statuses: `APPLIED`, `INTERVIEW`, `OFFER` and `REJECTED`. New applications default to `APPLIED`.
- **Stats board:** counts for total, applied, interview and rejected applications.
- **Search and filter:** search by company or position, and filter by status.
- **Confirmation dialogs** before deleting an application or logging out.
- **Toast notifications** for success and error feedback.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 8, React Router 7, Tailwind CSS 3, Axios, react-hot-toast, lucide-react |
| Backend | Node.js, Express 5, Mongoose 9, JSON Web Token, bcryptjs, CORS, dotenv |
| Database | MongoDB |
| Tooling | ESLint, PostCSS, Autoprefixer, nodemon |
| Hosting | Vercel (frontend), Render (backend) |

## Project Structure

```text
job_tracker/
├── client/                     # React frontend (Vite)
│   ├── public/                 # Static assets (favicon, icons)
│   ├── src/
│   │   ├── assets/             # Images and SVGs
│   │   ├── components/
│   │   │   └── ProtectedRoute.jsx
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx   # Stats, search, filter, job CRUD
│   │   │   ├── Login.jsx
│   │   │   └── Register.jsx
│   │   ├── services/
│   │   │   └── api.js          # Axios instance with auth header interceptor
│   │   ├── App.jsx             # Route definitions
│   │   └── main.jsx            # App entry point
│   ├── index.html
│   ├── tailwind.config.js
│   ├── vercel.json             # SPA rewrite rules for Vercel
│   └── vite.config.js
└── server/                     # Express REST API
    ├── controllers/            # Route handlers (auth, jobs)
    ├── middleware/
    │   └── authMiddleware.js   # JWT verification
    ├── models/                 # Mongoose schemas (User, Job)
    ├── routes/                 # Express routers
    ├── .env.example            # Template for required environment variables
    └── server.js               # App entry point
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 20.19 or later (required by Vite 8)
- npm
- A MongoDB database, either a local instance or a [MongoDB Atlas](https://www.mongodb.com/atlas) cluster

### 1. Clone the repository

```bash
git clone https://github.com/muhamed-shahid/job-tracker.git
cd job-tracker
```

### 2. Set up the backend

```bash
cd server
npm install
cp .env.example .env     # On Windows PowerShell: Copy-Item .env.example .env
```

Fill in the values in `server/.env` (see [Environment Variables](#environment-variables)), then start the API:

```bash
npm run dev
```

The server prints `Server running in port <PORT>` and `DB connected` when it is ready.

### 3. Set up the frontend

Open a second terminal:

```bash
cd client
npm install
npm run dev
```

Vite serves the app at `http://localhost:5173` by default.

> **Note:** the API base URL is set in `client/src/services/api.js` and currently points to the deployed backend at `https://job-tracker-dvq9.onrender.com/api`. To use your local backend instead, change `baseURL` to `http://localhost:<PORT>/api`.

## Environment Variables

The backend reads these variables from `server/.env`:

| Variable | Description | Example |
| --- | --- | --- |
| `PORT` | Port the Express server listens on | `5000` |
| `MONGO_URI` | MongoDB connection string | `mongodb://127.0.0.1:27017/job_tracker` |
| `JWT_SECRET` | Secret key used to sign and verify JWTs. Use a long random string. | `replace-with-a-long-random-string` |

`server/.env` is listed in `.gitignore` and must never be committed. The frontend does not use environment variables.

## Available Scripts

### Backend (`server/`)

| Command | Description |
| --- | --- |
| `npm run dev` | Start the API with nodemon (restarts on file changes) |

### Frontend (`client/`)

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production bundle into `client/dist` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## API Reference

Base URL: `/api`

Routes marked **Protected** require this header:

```http
Authorization: Bearer <token>
```

### Auth

| Method | Endpoint | Access | Body | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | `{ name, email, password }` | Create a new account |
| `POST` | `/api/auth/login` | Public | `{ email, password }` | Log in and receive `{ token }` |

### Jobs

| Method | Endpoint | Access | Body | Description |
| --- | --- | --- | --- | --- |
| `GET` | `/api/jobs` | Protected | None | List the logged-in user's jobs |
| `POST` | `/api/jobs` | Protected | `{ position, company, location }` | Create a job (status defaults to `APPLIED`) |
| `PUT` | `/api/jobs/:id` | Protected | `{ company, position, status }` | Update a job you own |
| `DELETE` | `/api/jobs/:id` | Protected | None | Delete a job you own |

### Data models

**User:** `name`, `email` (unique), `password` (bcrypt hash), `role` (`USER`), timestamps.

**Job:** `position` (required), `company`, `location`, `status` (`APPLIED` | `INTERVIEW` | `OFFER` | `REJECTED`, default `APPLIED`), `user` (reference to the owner), timestamps.

## Deployment

The live app is split across two services:

- **Frontend on Vercel.** Deploy the `client/` directory with build command `npm run build` and output directory `dist`. `client/vercel.json` rewrites every path to the SPA entry so that client-side routes such as `/login` and `/dashboard` work on refresh.
- **Backend on Render.** Deploy the `server/` directory as a Node web service. Set `PORT`, `MONGO_URI` and `JWT_SECRET` in the Render dashboard. The current deployment is at `https://job-tracker-dvq9.onrender.com`.

If you deploy the backend somewhere else, update `baseURL` in `client/src/services/api.js` to match.

## Contributing

Contributions, bug reports and suggestions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines, and [SECURITY.md](SECURITY.md) to report a vulnerability.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Muhamed Shahid**

- GitHub: [@muhamed-shahid](https://github.com/muhamed-shahid)
