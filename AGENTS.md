# AGENTS.md

## Cursor Cloud specific instructions

This is a monorepo with two independent services: `backend/` (Fastify + TypeScript API) and `frontend/` (React Native + Expo mobile app). Each has its own `package.json` and `node_modules`. There is no root workspace manager.

### Services

| Service | Directory | Dev Command | Port | Notes |
|---------|-----------|-------------|------|-------|
| Backend API | `backend/` | `npm run dev` | 3000 | Fastify + TypeScript. Falls back to mock DB/Neo4j in dev mode |
| Frontend Web | `frontend/` | `npx expo start --web` | 19006 | Expo SDK 49 with React Native. Uses mock API by default |

### Running the backend

- Copy `backend/.env.example` to `backend/.env` and fill in values (defaults work for mock mode).
- `cd backend && npm run dev` starts the dev server with nodemon hot-reload on port 3000.
- Without PostgreSQL or Neo4j running, the backend auto-falls back to mock data in `NODE_ENV=development`. This is sufficient for API route testing but returns hardcoded mock data.
- Swagger docs: `http://localhost:3000/documentation`
- TypeScript build: `cd backend && npm run build`

### Running the frontend (web mode)

- The frontend requires `react-native-web` and `react-dom` for web mode. Install them once via `cd frontend && npx expo install react-native-web@~0.19.6 react-dom@18.2.0`.
- `cd frontend && npx expo start --web` starts the Expo webpack dev server on port 19006.
- The frontend uses mock API by default (`shouldUseMock()` returns `true` in `src/services/mockApi.ts`), so it works standalone without the backend.
- Mock login credentials: `test@example.com` / `password123`.

### Lint / Test / Build

- **Backend build (TypeScript):** `cd backend && npm run build` (runs `tsc`)
- **Backend type-check:** `cd backend && npx tsc --noEmit`
- **Frontend type-check:** `cd frontend && npx tsc --noEmit`
- No ESLint config or automated test suites exist in this repo. The backend `test` script is a placeholder (`echo "Error: no test specified"`).

### Gotchas

- The backend `fast-jwt` package warns about Node >= 22 compatibility (`required: node >=16 <22`). It still works at runtime but watch for edge cases.
- Expo SDK 49 reports minor version mismatches (`react-native@0.72.6` vs expected `0.72.10`, `typescript@4.9.4` vs expected `^5.1.3`). These do not block development.
- The frontend `app.json` is missing; Expo generates defaults. This means `expo start` works but advanced Expo config (splash screens, icons, etc.) would need an `app.json` to be created.
