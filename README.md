# Team Task Manager (Full-Stack)

A premium, full-stack team management application built with React, Node.js, and Prisma.

## 🚀 Key Features
- **Secure Authentication**: JWT-based login and signup with role-based access.
- **Project Management**: Create and manage workspaces with team members.
- **Kanban Board**: Drag-and-drop-like task management with status tracking.
- **Dashboard**: High-level overview of task statistics and recent activity.
- **Premium UI**: Dark-themed, glassmorphism design with Framer Motion animations.

## 🛠️ Technology Stack
- **Frontend**: React, Vite, Tailwind CSS, Framer Motion, Lucide Icons.
- **Backend**: Node.js, Express, Prisma ORM.
- **Database**: PostgreSQL (Railway) / SQLite (Local dev).
- **Auth**: JWT & Bcrypt.

## 📦 Getting Started

### Prerequisites
- Node.js (v18+)
- npm or yarn

### Installation

1. **Clone the repository** (or navigate to the folder)
2. **Backend Setup**:
   ```bash
   cd backend
   npm install
   npx prisma migrate dev --name init
   npm run dev
   ```
3. **Frontend Setup**:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

### Default Credentials (Seed Data)
- **Admin**: `admin@taskflow.com` / `password123`

## 🌐 Deployment

### Backend (Railway)
1. Link your GitHub repo to Railway.
2. Add PostgreSQL service.
3. Set environment variables:
   - `DATABASE_URL`: Your Railway PG URL.
   - `JWT_SECRET`: A secure random string.
   - `PORT`: 5000 (or as provided).

### Frontend (Vercel)
1. Link your GitHub repo to Vercel.
2. Set `VITE_API_URL` to your Railway backend URL.
3. Deploy!

## 📜 License
MIT
