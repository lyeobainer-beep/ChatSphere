# ⚡ ChatSphere – Intelligent Real-Time Chat & Task Management Platform

ChatSphere is a full-stack team collaboration platform built with **React (Vite + Tailwind CSS)**, **Node.js / Express**, **MongoDB Atlas (Mongoose)**, **Socket.IO**, **Nodemailer**, and **node-cron**. It unifies real-time messaging, dependency-aware Kanban task management, automated multi-channel deadline reminders, rule-based task recommendations, smart workload balancing, project health monitoring, and daily team stand-ups.

---

## Key Capabilities

- **Authentication & 6-Digit Email OTP**: Registration with bcrypt-hashed passwords, cryptographically generated 6-digit OTPs hashed before storage (5-minute TTL, 60s resend cooldown, 3-attempt limit), OTP-based password reset, and JWT session protection.
- **Workspaces & RBAC**: Multi-workspace support with `admin`, `manager`, and `member` roles, 7-day tokenized email invitations, strict dependency toggles, and workspace activity feeds.
- **Real-Time Chat & Chat-to-Task**: Direct 1-on-1 messages, group chats, channels, live typing indicators, online/offline presence, read receipts, message editing/deletion, file/image sharing, message search, AI-ready conversation summarization, and one-click Chat-to-Task conversion.
- **Task Management, Kanban & Calendar**: Full task CRUD, priorities (`low`, `medium`, `high`, `urgent`), drag-and-drop 4-column Kanban board, monthly deadline calendar, comments, file attachments, and activity timelines.
- **DAG Dependency & Cycle Detection**: Finish-to-start prerequisite links with Breadth-First Search (BFS) cycle detection preventing circular dependencies and blocking premature task progression.
- **Automatic Deadline Reminder System**: `node-cron` scheduler scanning MongoDB every 15 minutes for 3-day, 1-day, due-day, and overdue horizons across In-App, Socket.IO, and HTML Email channels with idempotency keys (`TaskReminder`) and automatic cancellation on task completion.
- **Smart Recommendations, Workload Balancing & Project Health**: Transparent rule-based prioritization scoring, member capacity classification (`available`, `optimal`, `overloaded`) with manager-approved reassignments, and 0–100 Project Health risk diagnostics.
- **Daily Team Stand-ups**: Async daily check-ins, blocker aggregation, and consolidated HTML email summaries.
- **Modern SaaS UI**: Responsive light/dark mode dashboard, `Ctrl+K` Global Search across tasks/messages/files/users, and distraction-free Focus Mode.

---

## Project Structure

```
sjjcs/
├── API_DOCUMENTATION.md
├── README.md
├── backend/
│   ├── .env.example
│   ├── package.json
│   ├── uploads/
│   └── src/
│       ├── config/          # env.js, db.js (MongoDB Atlas), mailer.js (SMTP / dev logger)
│       ├── controllers/     # auth, user, workspace, chat, task, dependency, recommendation, workload, health, notification, standup, analytics
│       ├── middleware/      # auth.js (JWT + RBAC), rateLimiter.js, validate.js (Joi), upload.js (Multer), errorHandler.js
│       ├── models/          # 15 Mongoose schemas with compound & TTL indexes
│       ├── routes/          # Express route modules mounted under /api
│       ├── services/        # otpService, emailService, tokenService, reminderService, cronService, dependencyService, recommendationService, workloadService, healthService
│       ├── sockets/         # Socket.IO JWT auth, rooms, presence, typing
│       ├── scripts/         # seed.js, testPhase1.js .. testPhase5_6.js
│       ├── utils/           # apiResponse.js, crypto.js, logger.js
│       └── server.js
└── frontend/
    ├── .env.example
    ├── package.json
    ├── vite.config.js
    ├── tailwind.config.js
    └── src/
        ├── api/             # Axios client with JWT interceptor
        ├── context/         # AuthContext, WorkspaceContext, SocketContext
        ├── components/      # common/ (Sidebar, Navbar, Modal, ConfirmDialog, GlobalSearchModal), layout/, tasks/
        └── pages/           # auth/ + 12 SaaS dashboard pages
```

---

## VS Code Installation & Setup Instructions

### Prerequisites
- **Node.js** v18+ (verified on v24.19.0)
- **MongoDB Atlas** cluster URI (or local MongoDB running on port `27017`)
- **VS Code** with recommended extensions: *ES7+ React/Redux/React-Native snippets*, *Tailwind CSS IntelliSense*, *Prettier*

### 1. Open Project in VS Code
```bash
code .
```

### 2. Configure Backend Environment Variables
Open a terminal in VS Code (`Ctrl + ~`):
```bash
cd backend
cp .env.example .env
```
Edit `backend/.env`:
- Set `MONGODB_URI` to your MongoDB Atlas connection string (e.g. `mongodb+srv://<user>:<password>@cluster.mongodb.net/chatsphere_platform?retryWrites=true&w=majority`) or local MongoDB (`mongodb://127.0.0.1:27017/chatsphere_platform`).
- Set `JWT_SECRET` and `JWT_REFRESH_SECRET` to strong random secrets.
- Configure `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` (e.g., Gmail App Password) for real email delivery. *(If left empty in development, emails are safely logged to the backend terminal console including OTP codes.)*

### 3. Install Dependencies
Backend:
```bash
cd backend
npm install
```
Frontend (in a second terminal):
```bash
cd frontend
npm install
```

### 4. Seed Demo Data (Optional, Non-Destructive)
```bash
cd backend
npm run seed
```

### 5. Run the Application
Terminal 1 (Backend API + Socket.IO + Cron Scheduler on port `5000`):
```bash
cd backend
npm run dev
```

Terminal 2 (Frontend Vite Dev Server on port `5173`):
```bash
cd frontend
npm run dev
```

Open **`http://localhost:5173`** in your browser.

---

## Testing Instructions

### Automated Backend & Integration Test Suites
Ensure MongoDB is running and configured in `backend/.env`, then run:

```bash
cd backend
npm run test:phase1     # Auth, 6-digit OTP hashing/expiry/cooldown, Password Reset, Profile
npm run test:phase2     # Workspaces, RBAC, Tasks, Dependencies, Chat-to-Task, Socket.IO
npm run test:phase3     # Cron Deadline Reminders, Idempotency, Notifications, Stand-ups, Emails
npm run test:phase4     # DAG Cycle Detection, Smart Recommendations, Workload Balancing, Health
npm run test:phase5_6   # Dashboard Analytics, Global Search, AI Summary, Security Isolation
```

### Frontend Production Build Verification
```bash
cd frontend
npm run build
```

---

## Deployment Preparation

1. **Backend (`backend/`)**:
   - Set `NODE_ENV=production`.
   - Set `CLIENT_URL` to your deployed frontend origin (e.g., `https://chatsphere.yourdomain.com`).
   - Provide production `MONGODB_URI`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, and SMTP credentials.
   - Start with `npm start` (or PM2: `pm2 start src/server.js --name chatsphere-api`).
2. **Frontend (`frontend/`)**:
   - Create `frontend/.env` with `VITE_API_URL=https://api.yourdomain.com/api` and `VITE_SOCKET_URL=https://api.yourdomain.com`.
   - Build static assets with `npm run build` and deploy `frontend/dist/` to Vercel, Netlify, or Nginx.
