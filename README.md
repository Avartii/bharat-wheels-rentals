# Jit Tours and Travels: car rental booking site

A React and Express web app for a car rental and tour business in Prayagraj. Visitors check a route, choose a car, send a booking inquiry and download a PDF voucher.

## Features

- **Booking wizard:** a multi-step form for route, vehicle, dates and contact details
- **Distance calculator:** haversine distance between cities, multiplied by 1.25 to approximate road distance, with a 1,500 km trip limit
- **PDF voucher:** made in the browser with jsPDF, which loads only when it is needed
- **Email notifications:** Nodemailer sends the inquiry to the business and a receipt to the customer
- **Local attractions and fleet pages:** driven by plain data files in `src/data`

## How it works

```mermaid
flowchart LR
    A[React booking wizard] -->|POST /api/inquiry| B{Where it runs}
    B -->|Local| C[Express: server.js]
    B -->|Vercel| D[Serverless: api/inquiry.js]
    C --> E[Validate and escape input]
    D --> E
    E --> F[Nodemailer and Gmail SMTP]
    A --> G[jsPDF voucher in the browser]
```

Without Gmail settings the API runs in mock mode: it accepts the inquiry and sends no email.

## Tech stack

React 19, Vite 6, Tailwind CSS 4, Framer Motion, Node.js, Express, Nodemailer, jsPDF, Vercel.

## Run it locally

```bash
npm install
cp .env.example .env   # optional: add Gmail settings
npm run server         # API on http://localhost:5000
npm run dev            # site on http://localhost:3000, in a second terminal
```

## API

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/inquiry` | Send a booking inquiry |
| GET | `/api/health` | Status, and whether email is configured |
| GET | `/api/inquiries` | Recent inquiries (Express server only). Needs `Authorization: Bearer <INQUIRIES_TOKEN>` |

Inquiries are kept in memory, so they are lost when the Express server restarts.

## Folders

| Path | What it is |
|---|---|
| `src/components` | Page sections and the booking wizard |
| `src/data` | Cities, fleet and attractions |
| `api` | Vercel serverless functions |
| `server.js` | Express server for local use |
| `utils` | Helpers shared by both back ends |
