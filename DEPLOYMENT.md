# Team Task Manager - Deployment Guide

This project is ready to be deployed to **Render** (Backend) and **Vercel** (Frontend).

## 🚀 Backend Deployment (Render)

1. **GitHub Repository**: Ensure your backend code is in a dedicated GitHub repository (you've already pushed to `https://github.com/2110Abhishek/Team-Task-Manager-backend.git`).
2. **Create a New Web Service**:
   - Go to [Render](https://render.com/) and create a new **Web Service**.
   - Connect your backend repository.
3. **Configure Build & Start**:
   - **Build Command**: `npm install && npx prisma generate && npx prisma migrate deploy`
   - **Start Command**: `npm start`
4. **Environment Variables**:
   - `DATABASE_URL`: Your PostgreSQL connection string. (Render provides a free PostgreSQL database).
   - `JWT_SECRET`: A long random string for securing sessions.
   - `PORT`: 10000 (Render sets this automatically).
   - **IMPORTANT**: If using a PostgreSQL database, update `prisma/schema.prisma` to use `provider = "postgresql"`.

## 🌐 Frontend Deployment (Vercel)

1. **GitHub Repository**: Create a new repository for the `frontend` folder.
2. **Create a New Project**:
   - Go to [Vercel](https://vercel.com/) and create a new project.
   - Connect your frontend repository.
3. **Environment Variables**:
   - `VITE_API_URL`: Set this to your Render production URL (e.g., `https://your-backend.onrender.com/api`).
4. **Deploy**: Vercel will automatically detect the Vite config and deploy.

## 📁 Environment Variables Summary

### Backend (.env)
```env
DATABASE_URL="your_postgresql_url"
JWT_SECRET="your_secret_key"
PORT=5000
```

### Frontend (.env)
```env
VITE_API_URL="https://your-backend.onrender.com/api"
```
