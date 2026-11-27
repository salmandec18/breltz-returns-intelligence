# Breltz Returns Intelligence

Decision-support prototype for analysing illustrative returns data. It is not connected to live Breltz, Shopify, Meta, Amazon, Myntra, Freshdesk, or Unicommerce systems.

## Run locally

```bash
npm install
npm run dev
```

Run `npm run build` for a production check. Deploy the resulting Vite app to Vercel by importing the repository; it detects the build command automatically.

## Architecture

Single-page React + TypeScript application using Tailwind styling and Recharts. `src/App.tsx` holds the local demo dataset and page components. Actions are initialized from demo data and stored in browser `localStorage`.

## Data limitations

All records, metrics, transcripts, evidence and dates are illustrative product-demo content. They show possible investigation workflows, not verified causes, connected source systems, campaign attribution, or actual return-reason percentages.
