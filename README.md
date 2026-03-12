# AIM Computer Academy

Full-stack web app built with React + Node.js + PostgreSQL.

## Features
- Clean UI/UX with Framer Motion animations (scroll, hover, touch)
- Color scheme: Orange (#f97316), White, Blue (#3b82f6)
- Sections: Hero, Why Us, Courses, Staff, Blog, Testimonials, Footer w/ Map (Barra-2, Kanpur)
- Backend APIs for dynamic data
- Responsive design

## Tech Stack
**Frontend:** React 18, Vite, Tailwind CSS, Framer Motion, Lucide Icons
**Backend:** Node.js, Express, Prisma ORM, PostgreSQL
**Dev:** Concurrently for monorepo

## Quick Start

### 1. Prerequisites
- Node.js 18+
- PostgreSQL (local or Docker) + create DB `aim_academy`
```
CREATE DATABASE aim_academy;
```

### 2. Clone & Install
```bash
git clone <repo>
cd aim-web
npm install
```

### 3. Environment
Copy `.env.example` to `.env` in root + backend:
```
DATABASE_URL="postgresql://user:pass@localhost:5432/aim_academy?schema=public"
```

### 4. Database Setup
```bash
cd backend
npx prisma generate
npx prisma migrate dev --name init
npx prisma db seed
```

### 5. Run Development
```bash
npm run dev
```
- Frontend: http://localhost:3000
- Backend API: http://localhost:3001/api/courses (etc)

### 6. Build & Deploy
```bash
npm run build -w frontend
```

## Map Location
Barra-2, Kanpur, UP, India (approx 26.43°N, 80.30°E)
