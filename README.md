# TaskFlow — Full-Stack Task Management Application

A complete, responsive Task Management web application built with **HTML, CSS, JavaScript**, **Node.js**, **Express.js**, **MongoDB (Mongoose)**, **JWT & bcryptjs**, and **Socket.io** for real-time updates across browser tabs.

## Features

- **User Authentication**: Registration, login, logout, bcrypt password hashing, and JWT-protected dashboard & APIs.
- **Task Management (CRUD)**: Create, view, edit, and delete personal tasks with title, description, status (`Pending`, `In Progress`, `Completed`), and due date.
- **User Isolation**: Each user can only view, update, and delete their own tasks.
- **Dashboard & Filtering**: Live summary cards (Total, Pending, In Progress, Completed) and status filtering (`All`, `Pending`, `In Progress`, `Completed`).
- **Real-Time Sync**: Socket.io automatically updates open tabs for the logged-in user when tasks are created, updated, or deleted.
- **Responsive Blue & White UI**: Clean, modern layout designed for desktop, laptop, and mobile screens.

## Project Structure

```text
task-manager-app/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── middleware/
│   │   └── auth.js
│   ├── models/
│   │   ├── Task.js
│   │   └── User.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── taskRoutes.js
│   ├── .env
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── auth.js
│   │   └── dashboard.js
│   ├── dashboard.html
│   └── index.html
└── README.md
```

## Prerequisites

- **Node.js** (v18+ recommended) and **npm** — Download from [nodejs.org](https://nodejs.org/)
- **MongoDB Community Server** (local) or a **MongoDB Atlas** connection URI — Download MongoDB Community Server from [mongodb.com/try/download/community](https://www.mongodb.com/try/download/community) (during Windows installation, keep **"Install MongoDB as a Service"** checked).

## Installation & Setup

1. **Start MongoDB** (if using local MongoDB Community Server on Windows):
   ```powershell
   net start MongoDB
   ```
   *(If MongoDB is already running as a Windows service, this will confirm it is already started. Alternatively, if using MongoDB Atlas, update `MONGO_URI` in `backend/.env`.)*

2. **Navigate to the backend directory**:
   ```powershell
   cd task-manager-app\backend
   ```

3. **Install dependencies**:
   ```powershell
   npm install
   ```

4. **Configure environment variables**:
   Review `backend/.env` (or copy `backend/.env.example` to `backend/.env`) and update values if needed:
   ```env
   PORT=5000
   MONGO_URI=mongodb://127.0.0.1:27017/task_manager_db
   JWT_SECRET=your_super_secret_jwt_key_here
   JWT_EXPIRES_IN=7d
   ```

5. **Run the application**:
   - Production mode:
     ```powershell
     npm start
     ```
   - Development mode (with auto-restart via nodemon):
     ```powershell
     npm run dev
     ```

6. **Open in your browser**:
   Visit `http://localhost:5000` in your browser. Express serves both the frontend UI and the backend `/api/*` endpoints from port `5000`.

## Manual Verification Checklist

1. Register a new user on `http://localhost:5000` and verify redirect to the dashboard.
2. Create tasks with different statuses (`Pending`, `In Progress`, `Completed`) and due dates.
3. Edit a task, delete a task, and verify the 4 dashboard count cards update accurately.
4. Test status filter buttons (`All`, `Pending`, `In Progress`, `Completed`).
5. Open a second browser tab at `http://localhost:5000/dashboard.html` to verify Socket.io real-time updates.
6. Restart the backend server (`Ctrl+C`, then `npm start`) and refresh to verify MongoDB persistence.
7. Register/login as a second user to verify users only see their own tasks.
