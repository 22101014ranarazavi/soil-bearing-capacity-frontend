# Soil Bearing Capacity System — Frontend

React + Vite single-page application.

## Setup

```bash
npm install
npm run dev        # starts on http://localhost:3000
                   # proxies /api to http://localhost:8000 (Django)
```

## Build for production (outputs to dist/)

```bash
npm run build
```

## Notes
- Make sure the Django backend is running on port 8000
- The vite.config.js proxy handles /api routing in development
- For production: copy dist/ into Django's static files
