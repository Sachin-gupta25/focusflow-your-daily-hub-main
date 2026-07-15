# FocusFlow

A small, beginner-friendly daily task & notes manager for students.
Modern soft-dark UI, sidebar navigation, dashboard with stats and a daily quote.

- **Frontend:** React + Tailwind CSS (Vite + TanStack Router)
- **Backend:** Node.js + Express
- **Database:** MongoDB (Mongoose)
- **Auth:** none (single-user, college-project friendly)

> The Lovable preview runs the **frontend only** and persists data in
> `localStorage` so you can demo it instantly. To use the real MERN backend,
> run the Express server in `/backend` locally and switch the data layer in
> `src/lib/storage.ts` to call `fetch("http://localhost:5000/api/...")`.

---

## 1. Frontend

```bash
# from the project root
npm install      # or: bun install
npm run dev
```

App runs at `http://localhost:5173`.

### Pages
- `/` Dashboard — total / completed / pending tasks, today's date, quote.
- `/tasks` Task manager — add, complete, delete, priority, search, filter.
- `/notes` Quick notes — add, edit, delete.

### Extras
- Sidebar navigation, cards with shadows, hover animations
- Toast notifications (sonner)
- Local loading spinner + empty-state messages
- Fully responsive (mobile + desktop)

---

## 2. Backend (Node + Express + MongoDB)

```bash
cd backend
cp .env.example .env       # then edit MONGO_URI if needed
npm install
npm run dev                # nodemon on http://localhost:5000
```

Make sure MongoDB is running locally (`mongod`) or point `MONGO_URI` at a
MongoDB Atlas cluster.

### REST API

Base URL: `http://localhost:5000/api`

| Method | Endpoint        | Body                                    | Description           |
|--------|-----------------|-----------------------------------------|-----------------------|
| GET    | `/tasks`        | — (query: `status`, `q`)                | List / search / filter |
| POST   | `/tasks`        | `{ title, priority }`                   | Create task            |
| PUT    | `/tasks/:id`    | `{ title?, priority?, completed? }`     | Update task            |
| DELETE | `/tasks/:id`    | —                                       | Delete task            |
| GET    | `/notes`        | —                                       | List notes             |
| POST   | `/notes`        | `{ text }`                              | Create note            |
| PUT    | `/notes/:id`    | `{ text }`                              | Update note            |
| DELETE | `/notes/:id`    | —                                       | Delete note            |
| GET    | `/health`       | —                                       | Health check           |

### Project structure

```
backend/
├── .env.example
├── package.json
└── src/
    ├── server.js
    ├── models/        # Task.js, Note.js  (Mongoose schemas)
    ├── controllers/   # taskController.js, noteController.js
    ├── routes/        # taskRoutes.js, noteRoutes.js
    └── middleware/    # errorHandler.js
```

---

## 3. Connecting the frontend to the real backend

Open `src/lib/storage.ts`. The current implementation reads/writes
`localStorage`. To use the Express API instead, replace the helpers with
`fetch` calls, e.g.:

```ts
const API = "http://localhost:5000/api";
export const api = {
  listTasks: () => fetch(`${API}/tasks`).then(r => r.json()),
  addTask:   (body) => fetch(`${API}/tasks`, { method: "POST", headers: {"Content-Type":"application/json"}, body: JSON.stringify(body) }).then(r => r.json()),
  // …etc.
};
```

That's it — the UI stays the same.

---

## 4. Sample `.env`

See [`backend/.env.example`](backend/.env.example):

```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/focusflow
CLIENT_ORIGIN=http://localhost:5173
```
