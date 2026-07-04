# BESC Frontend

Frontend statis BESC berbasis React, Vite, dan Tailwind CSS.

## Setup

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Output production ada di folder `dist`.

## Environment

Salin `.env.example` menjadi `.env` untuk development lokal.

```env
VITE_API_URL=http://localhost:8080/api/v1
VITE_GOOGLE_CLIENT_ID=
```

Untuk Vercel, isi environment variable tersebut di dashboard project.
