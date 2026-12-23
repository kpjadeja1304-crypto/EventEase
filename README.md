# EventEase — MERN Event Registration & QR Check-In

EventEase is a full-stack **MERN** (MongoDB, Express.js, React, Node.js) college event management platform with unique QR entry passes, duplicate-proof gate verification, team registrations, and live analytics.

## Tech Stack
- **Frontend:** React 19, TypeScript, TanStack Router, TanStack Query, Tailwind CSS v4, shadcn/ui, Recharts, `qrcode.react`, `html5-qrcode`, Socket.IO client
- **Backend:** Node.js, Express 5, TypeScript, Socket.IO, Zod validation, Multer local image storage
- **Database:** MongoDB + Mongoose (`MONGODB_URI=mongodb://127.0.0.1:27017/eventease` with replica set `rs0` for atomic transactions)
- **Security:** `bcrypt` password hashing, JWT in HTTP-only cookies, double-submit CSRF protection, rate limiting, Helmet, NoSQL operator sanitization, strict Organizer/Student role authorization

## Roles
- **Student:** Sign up, browse events, register solo or as a 2–6 member team, download QR passes, export `.ics` calendar reminders, change or cancel passes before start, submit support requests.
- **Organizer:** Sign up with a server-configured invitation code (`ORGANIZER_INVITE_CODE`), create/edit/delete own events directly, configure halls/zones, scan QR passes (rejecting duplicates, too-early scans, wrong hall, wrong event), view analytics & scan logs, export participant CSVs, and reply to support requests for their own events.

## Prerequisites
- Node.js 20+ and npm
- MongoDB Community Server running locally on `127.0.0.1:27017` (with replica set `rs0` enabled for multi-document transactions)

## Environment Setup
1. Copy `.env.example` to `.env` and fill in secure secrets (`JWT_SECRET`, `ORGANIZER_INVITE_CODE`, `MONGODB_URI`).
2. Install dependencies:
```powershell
npm.cmd install
```

## Run Locally
Start both the Express API server (`http://127.0.0.1:5000`) and Vite React dev server (`http://localhost:5173`) with one command:
```powershell
npm.cmd run dev
```

## Build, Typecheck, Lint & Test
```powershell
npm.cmd run typecheck
npm.cmd run lint
npm.cmd test
npm.cmd run build
npm.cmd start
```
