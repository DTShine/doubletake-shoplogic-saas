# DoubleTake ShopLogic — SaaS Skeleton (Next.js App Router)
A multi-tenant SaaS skeleton ready for Vercel: landing site, signup flow, dashboard, jobs, inventory, billing (Stripe), Twilio voice webhook, and a simple AI stub.
## Quickstart
\`\`\`bash
npm install
cp .env.example .env
# Fill env vars (Firebase, Stripe, Twilio, AI)
npm run dev
\`\`\`
Deploy on Vercel, set the same environment variables.
- Firestore admin is used for server actions (`/api/*`); add your service account to `.env`.
- Stripe checkout wired to `/api/stripe/create-checkout`.
- Twilio webhook at `/api/calls/twilio/voice` returns TwiML with an AI reply.
- Scraper endpoint allowlisted to `SCRAPER_ALLOWLIST_DOMAIN`.
