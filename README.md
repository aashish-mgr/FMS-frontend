# FMS Frontend

React + TypeScript single-page app for the FMS multi-tenant finance platform.
It is built with Vite and talks to the FMS backend API.

## Development

```bash
npm install
cp .env.example .env   # set VITE_API_URL
npm run dev
```

`VITE_API_URL` is the public backend API origin **including** the `/api` prefix,
for example `http://localhost:3000/api`.

## Production build

```bash
npm run build
```

The output is written to `dist/`. Vite embeds `VITE_API_URL` at build time, so
set it in the build environment before running the build:

```bash
VITE_API_URL=https://api.example.com/api npm run build
```

## Deployed Link

https://fmsnp.vercel.app/

