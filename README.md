# humanity Nepal 7G AI — Mallik Group

Multi-page 7G AI workspace (Chat, Live Code Canvas, Autonomous Agent, Student Plugins) with Free & Paid Tier Mallik Group API Key routing and automated Stripe, Khalti, and eSewa provisioning.

## Setup
1. Copy `.env.example` to `.env.local` and set `GEMINI_API_KEY` plus your Mallik Group keys.
2. Run `npm install` and start locally with `npm run dev`.

## Deployment
1. Push to GitHub (`main` branch).
2. Import the repository into Vercel (`outputDirectory: "public"` with `api/*.js` serverless functions).
3. Configure environment variables in **Vercel Project Settings > Environment Variables**.
