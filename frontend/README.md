# NCAA March Madness Bracket Simulator Frontend

React 19 + TypeScript frontend built with Vite and Bun. It talks to the FastAPI backend over HTTP for the initial bracket and over WebSocket for live simulation updates.

## Development

```bash
cd frontend
infisical run --env dev -- bun install
VITE_BACKEND_URL=http://localhost:8000 bun run start
```

The dev server runs on port 3000. Set `VITE_BACKEND_URL` to the backend origin; it is read at build time by Vite and used for both the HTTP API and the WebSocket URL.

## Build

```bash
VITE_BACKEND_URL=https://api.marchmadness.drose.io bun run build
```

Output goes to `dist/`. The production container serves it with nginx on port 3000 and falls back to `index.html` for client-side routes.

## Checks

```bash
bunx tsc --noEmit
bunx playwright test
```

Playwright tests mock all backend HTTP and WebSocket traffic. The config points the dev server at `http://localhost:8000` by default so the mocked WebSocket URL matches.
