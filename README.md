# Attendly — QR-Based Smart Attendance System

Attendly is a full-stack classroom attendance platform built around short-lived rotating QR tokens and real-time roster updates. It includes a Node.js/Express + MongoDB + Socket.IO backend, a vanilla HTML/CSS/JS web dashboard served directly by the backend, and an Expo (React Native) mobile application for teachers and students.

- **Live Deployment:** https://attendly-app-gg6q.onrender.com/

## How It Works

```text
Teacher starts a course session
        │
        ▼
Server generates a 24-byte random token (default TTL: 8s)
        │
        ▼
QR payload { sessionId, token } is pushed via Socket.IO
        │
        ▼
Student scans current QR code (Web jsQR / Mobile expo-camera)
        │
        ▼
Backend validates active session, token match, expiry & uniqueness
        │
        ▼
Attendance recorded in MongoDB & broadcast live to teacher roster
```

## Key Features

### Teacher Console (Web & Mobile)
- **Course Management:** Create courses with course code, section, room, and schedule (`POST /api/courses`). Existing students are automatically enrolled.
- **Rotating QR Sessions:** Start and stop attendance sessions (`POST /api/sessions/start`, `POST /api/sessions/:id/stop`). Tokens rotate every `QR_TTL_SECONDS` (default `8` seconds) and sessions auto-close after `SESSION_AUTO_END_MINUTES` (default `15` minutes).
- **Live Roster Updates:** Joins `session:<sessionId>` via Socket.IO to receive `session:token` rotations and `attendance:marked` check-ins in real time.
- **Student Directory & History:** View all registered students with overall attendance percentages and inspect per-student, per-course history (`GET /api/auth/students`, `GET /api/attendance/student/:studentId/history`).
- **CSV Export:** Download attendance records for closed sessions as CSV (`GET /api/attendance/export/:courseId`).

### Student Console (Web & Mobile)
- **QR Scanning:** Scan classroom QR codes via browser camera (`jsQR` in `app.js`) or native camera (`expo-camera` in `mobile/src/screens/StudentScreen.js`).
- **Attendance Tracking:** View per-course attendance percentages (`GET /api/attendance/student/:studentId/course/:courseId`) with a 75% threshold indicator and chronological scan history (`GET /api/attendance/history`).
- **Profile & Demo Access:** Update profile details (`PUT /api/auth/profile`) and use quick demo login buttons on the login screen (`teacher@attendly.edu` / `arjun@attendly.edu`, password `password123` after seeding).

## Tech Stack

| Layer | Implementation |
|---|---|
| Backend API | Node.js (ESM), Express 4, Mongoose 8, Socket.IO 4 |
| Auth & Security | JWT (`7d` expiry), `bcryptjs` (12 rounds), `helmet`, `cors`, `compression`, `express-rate-limit` |
| Database | MongoDB (User, Course, Session, Attendance schemas) |
| Web Client | Static HTML/CSS/JS (`index.html`, `styles.css`, `app.js`), Lucide Icons, `socket.io-client`, `jsQR` |
| Mobile App | Expo SDK 51, React Native 0.74, `expo-camera`, `react-native-qrcode-svg`, `axios`, `socket.io-client`, `AsyncStorage` |

## Project Structure

```text
.
├── index.html                  # Web UI entry point (served by Express)
├── styles.css                  # Web UI styles
├── app.js                      # Web client logic, Socket.IO & jsQR scanner
├── package.json                # Root workspace scripts (build, start, dev, seed, mobile)
├── server/
│   ├── .env.example            # Environment variable template
│   ├── package.json            # Backend dependencies & scripts
│   └── src/
│       ├── server.js           # Express app, static hosting, rate limits & Socket.IO
│       ├── seed.js             # Demo data seeder (teacher, 8 students, 4 courses, sessions)
│       ├── config/db.js        # MongoDB connection helper
│       ├── middleware/auth.js  # JWT verification & role guard
│       ├── models/             # Mongoose models: User, Course, Session, Attendance
│       └── routes/             # auth, course, session, and attendance routes
├── mobile/
│   ├── App.js                  # Expo root component & persisted session restore
│   ├── app.json                # Expo config (com.attendly.app, camera permissions)
│   ├── package.json            # Mobile dependencies & scripts
│   ├── android/                # Native Android Gradle project
│   └── src/
│       ├── api.js              # Axios client + AsyncStorage server URL configuration
│       ├── theme.js            # Shared colors and formatting helpers
│       └── screens/            # LoginScreen, TeacherScreen, StudentScreen
└── docs/                       # Architecture, PRD, API, database, security & planning docs
```

## Setup & Running Locally

### Prerequisites
- Node.js (v20+ recommended for `--watch` and `--env-file` flags used in scripts)
- MongoDB instance (Atlas or local)

### 1. Configure Environment Variables

Create `server/.env` from `server/.env.example`:

```bash
cp server/.env.example server/.env
```

Environment variables used by `server/`:

| Variable | Required | Default | Description |
|---|---|---|---|
| `MONGODB_URI` | Yes | — | MongoDB connection string |
| `JWT_SECRET` | Yes | — | Signing secret for JWTs (must be **at least 32 characters**) |
| `PORT` | No | `4000` | HTTP + Socket.IO server port |
| `QR_TTL_SECONDS` | No | `8` | QR token rotation interval in seconds |
| `SESSION_AUTO_END_MINUTES` | No | `15` | Automatic session timeout in minutes |
| `CORS_ORIGIN` | No | `*` in dev | Comma-separated allowed origins when `NODE_ENV=production` |
| `NODE_ENV` | No | `development` | `development` or `production` |

### 2. Install Dependencies & Seed Demo Data

```bash
npm --prefix server install
npm run seed
```

Seeding creates:
- **Teacher:** `teacher@attendly.edu` / `password123`
- **Students:** `arjun@attendly.edu` (plus 7 additional student accounts) / `password123`
- **Courses:** `CS301`, `CS302`, `CS303`, `CS401` with 4 historical sessions each

### 3. Run the Backend + Web Client

```bash
# Development mode (file watching)
npm run dev

# Production mode
npm start
```

Open `http://localhost:4000` in your browser.

To run syntax checks on key server files:

```bash
npm --prefix server run check
```

### 4. Run the Mobile App (`mobile/`)

```bash
npm --prefix mobile install
npm run mobile
```

Additional Expo scripts inside `mobile/`:
- `npm --prefix mobile run android`
- `npm --prefix mobile run ios`

By default, `mobile/src/api.js` connects to `https://attendly-app-gg6q.onrender.com`. To point the mobile app at your local server, tap the **Server: ...** footer on the login screen and enter your machine's LAN or emulator URL (for example `http://10.0.2.2:4000` on Android emulator).

## API Endpoints

| Method | Endpoint | Auth / Role | Description |
|---|---|---|---|
| `GET` | `/health` | Public | Service health check |
| `POST` | `/api/auth/register` | Public | Register a `student` or `teacher` |
| `POST` | `/api/auth/login` | Public | Authenticate and receive JWT |
| `GET` | `/api/auth/me` | Authenticated | Get current user profile |
| `PUT` | `/api/auth/profile` | Authenticated | Update name, email, or student roll number |
| `GET` | `/api/auth/students` | Teacher | List students with aggregate attendance stats |
| `POST` | `/api/courses` | Teacher | Create a course |
| `GET` | `/api/courses` | Authenticated | List taught (`teacher`) or enrolled (`student`) courses |
| `GET` | `/api/courses/:id` | Authenticated | Get course details and enrolled students |
| `POST` | `/api/sessions/start` | Teacher | Start an attendance session with rotating QR token |
| `POST` | `/api/sessions/:id/stop` | Teacher | Stop an active session |
| `GET` | `/api/sessions/:id/token` | Authenticated | Fetch current session token and expiry |
| `POST` | `/api/attendance/mark` | Student | Submit scanned `{ sessionId, token }` |
| `GET` | `/api/attendance/session/:id` | Teacher | Get attendance roster for a session |
| `GET` | `/api/attendance/student/:studentId/course/:courseId` | Student (self) | Get attendance stats for a course |
| `GET` | `/api/attendance/student/:studentId/history` | Teacher | Get a student's course stats and scan history |
| `GET` | `/api/attendance/history` | Student | Get own attendance history |
| `GET` | `/api/attendance/export/:courseId` | Teacher | Export closed-session attendance as CSV |

## Notes & Known Limitations

- **Physical Presence:** Rotating QR tokens limit screenshot reuse across intervals, but no geofencing, Bluetooth, or campus Wi-Fi verification is implemented.
- **Database Fallback:** `server/src/config/db.js` includes a fallback to `mongodb-memory-server` if `MONGODB_URI` is unset/placeholder or `USE_MEMORY_DB=true`, though `mongodb-memory-server` is not declared in `server/package.json`. Provide a real `MONGODB_URI` unless you install it separately.
- **Keep-Alive Ping in `server.js`:** The optional self-ping timer triggered when `RENDER_EXTERNAL_URL` or `SELF_PING_URL` is set calls `require('node:https')` inside an ES module, which will fail if triggered.
- **Web QR Image Generation:** The web teacher screen (`app.js`) renders QR codes via `api.qrserver.com` and loads `lucide`, `socket.io-client`, and `jsQR` from `unpkg.com`, requiring internet access in the browser.
- **Tests & Docs:** No automated test suite is currently implemented in the repository (`server/package.json` only includes a `node --check` syntax script). Planning files in [`docs/`](docs/docs-index.md) reflect earlier PRD specifications (such as React/React Router) rather than the implemented vanilla JS web client and Expo mobile app.
