# TaskFlow — Team Task Manager

A full-stack collaborative task management web application built with React, TypeScript, Tailwind CSS, Vite, Express, and MongoDB.

TaskFlow helps teams organize projects, assign work, and track task progress with role-based access control.

## Key Features

- JWT authentication with signup and login
- Project creation and member management
- Admin and Member roles with permission controls
- Task creation with title, description, due date, priority, and status
- Kanban-style workflow: To Do / In Progress / Done
- Dashboard analytics and task status charts
- Mobile-responsive design for modern workflows

## Stack

- Frontend: React 18, TypeScript, Tailwind CSS, Vite, React Router v6, Recharts
- Backend: Node.js, Express, TypeScript, JWT
- Database: MongoDB with Mongoose
- Deployment: Railway-ready single-service app

---

## Repository Structure

```text
ethara-trello-main/
├── backend/
│   ├── src/
│   │   ├── config/        # MongoDB connection setup
│   │   ├── controllers/   # Express route handlers
│   │   ├── middleware/    # JWT authentication middleware
│   │   ├── models/        # Mongoose schemas
│   │   └── routes/        # Express routers
│   ├── .env.example
│   ├── package.json
│   └── tsconfig.json
├── frontend/
│   ├── src/
│   │   ├── components/    # UI components
│   │   ├── context/       # Auth state and providers
│   │   ├── pages/         # App screens
│   │   ├── services/      # Axios API client
│   │   └── types/         # Shared TypeScript types
│   ├── package.json
│   ├── tsconfig.json
│   └── vite.config.ts
├── package.json            # root build and start scripts
└── railway.toml
```

---

## Local Development

### Prerequisites

- Node.js v18 or newer
- MongoDB running locally or a MongoDB Atlas cluster

### Setup

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
```

2. Configure backend environment:

```bash
cd backend
copy .env.example .env
```

Edit `backend/.env`:

```env
MONGODB_URI=mongodb://localhost:27017/team-task-manager
JWT_SECRET=your_long_random_secret
PORT=5000
NODE_ENV=development
```

3. Install dependencies and run locally:

**Backend**

```bash
cd backend
npm install
npm run dev
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## Scripts

### Root

```bash
npm run dev:backend    # start backend dev server
npm run dev:frontend   # start frontend dev server
npm run build          # build both frontend and backend
npm start              # run built backend
```

### Backend

```bash
cd backend
npm run dev            # run backend in watch mode
npm run build          # compile backend TypeScript
npm start              # run built backend
```

### Frontend

```bash
cd frontend
npm run dev            # start Vite dev server
npm run build          # build frontend assets
npm run preview        # preview built frontend
```

---

## API Reference

### Auth
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/api/auth/signup` | Register a new user | No |
| POST | `/api/auth/login` | Login and receive JWT | No |
| GET | `/api/auth/me` | Get current user profile | Yes |

### Projects
| Method | Endpoint | Description | Role |
|---|---|---|---|
| GET | `/api/projects` | List user projects | Any member |
| POST | `/api/projects` | Create a project | Authenticated |
| GET | `/api/projects/:id` | Get project details | Any member |
| PUT | `/api/projects/:id` | Update a project | Admin |
| DELETE | `/api/projects/:id` | Delete a project | Owner |
| POST | `/api/projects/:id/members` | Add a member | Admin |
| DELETE | `/api/projects/:id/members/:userId` | Remove a member | Admin |

### Tasks
| Method | Endpoint | Description | Role |
|---|---|---|---|
| GET | `/api/projects/:id/tasks` | List project tasks | Any member |
| POST | `/api/projects/:id/tasks` | Create a task | Admin |
| PUT | `/api/projects/:id/tasks/:taskId` | Update a task | Admin or assigned member (status only) |
| DELETE | `/api/projects/:id/tasks/:taskId` | Delete a task | Admin |

### Dashboard
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/api/dashboard` | Get dashboard stats for user projects | Yes |

---

## Deployment

This app is built as a unified Railway service: the backend serves the frontend build output.

### Railway Deployment

1. Create a Railway project and link the repository.
2. Set environment variables:
   - `MONGODB_URI`
   - `JWT_SECRET`
   - `NODE_ENV=production`
3. Railway runs `npm run build` and deploys the service.

---

## Permissions

| Action | Admin | Member |
|---|---|---|
| View project and tasks | ✅ | ✅ |
| Create / edit / delete tasks | ✅ | ❌ |
| Update status on assigned tasks | ✅ | ✅ |
| Add / remove members | ✅ | ❌ |
| Delete project | ✅ (owner only) | ❌ |

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `MONGODB_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Secret for signing JWTs |
| `PORT` | No | Backend port (default `5000`) |
| `NODE_ENV` | No | Set to `production` for deployment |
