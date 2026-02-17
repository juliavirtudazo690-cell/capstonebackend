# Deployment Guide

This project needs both:
- Frontend (`index.html` and assets)
- Backend API (`server/index.php`)

## Recommended: Single-domain PHP deployment

Host frontend and PHP backend on one domain.

1. Deploy the repository to your host.
2. Ensure PHP 8+ is available and `server/` is web-accessible.
3. Route API requests to `server/index.php`:
   - `/api/*`
   - `/files/*`
4. Keep `index.html` on the same domain so API calls stay same-origin.

## Split deployment (frontend + backend on different domains)

If frontend and backend are separate:

1. Deploy backend from `server/` on a PHP host.
2. Set backend env:
   - `FRONTEND_ORIGIN=https://your-frontend-domain`
3. Set frontend API base using one of:
   - `window.__API_BASE__ = "https://your-backend-domain"` before app script runs
   - `<meta name="api-base" content="https://your-backend-domain">`
   - Browser localStorage: `localStorage.setItem('apiBaseOverride', 'https://your-backend-domain')`

## Local development (PHP built-in server)

From the repository root:

```bash
php -S 0.0.0.0:3000 -t server server/index.php
```

Then open frontend from the same host, or set `window.__API_BASE__` to `http://localhost:3000`.

## Data persistence notes

This app stores data in:
- `server/data/*.json`
- `server/uploads/`

Your host must provide persistent disk storage for those paths. If storage is ephemeral, users/files/sessions will reset on restart.

## Health check

Backend exposes:
- `GET /api/health` -> `{ ok: true, uptime: ... }`
