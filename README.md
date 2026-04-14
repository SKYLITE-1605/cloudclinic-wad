# Cloud Clinic System (MERN)

A modular, production-leaning healthcare platform built with MongoDB, Express, React and Node.js.

## Features
- JWT authentication and role-based authorization (`patient`, `doctor`)
- Appointment management (book, update status, delete)
- Medical record uploads via Multer + Cloudinary
- Doctor prescription creation and patient prescription access
- Responsive dashboard UI with Tailwind CSS

## Folder Structure
- `backend/src/config`
- `backend/src/controllers`
- `backend/src/middleware`
- `backend/src/models`
- `backend/src/routes`
- `frontend/src/components`
- `frontend/src/pages`
- `frontend/src/context`
- `frontend/src/services`
- `frontend/src/hooks`

## Setup
1. Install all dependencies:
   - `npm run install:all`
2. Create env files:
   - copy `backend/.env.example` to `backend/.env`
   - create `frontend/.env` with `VITE_API_URL=http://localhost:5000/api`
3. Seed sample users (optional):
   - `npm run seed --prefix backend`
4. Run backend:
   - `npm run dev:backend`
5. Run frontend:
   - `npm run dev:frontend`

## Sample Accounts (after seed)
- Doctor: `doctor@cloudclinic.com` / `Password123`
- Patient: `patient@cloudclinic.com` / `Password123`

## Security Practices Included
- Password hashing with bcrypt
- JWT auth middleware
- Input validation with `express-validator`
- Protected API routes by role
- Centralized error handling

## Suggested Next Enhancements
- Notification system (Socket.IO)
- Search/filter and pagination
- Loading skeletons and richer animations
- Automated testing (Jest + Supertest + RTL)
