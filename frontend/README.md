# Task Management System Frontend

React frontend powered by Vite.

## Scripts

```bash
npm run dev
npm run build
npm run preview
```

## Environment Variables

Vite only exposes client-side variables that start with `VITE_`.

```env
VITE_API_URL=http://127.0.0.1:8000/api
```

For Vercel, add `VITE_API_URL` in the project environment variables and set it to your deployed backend API URL.

## Vercel Settings

- Framework preset: `Vite`
- Build command: `npm run build`
- Output directory: `dist`
