# SECURITY HOST

Game server hosting platform for **Minecraft**, **FiveM**, **Rust**, Discord bots and VPS.

Needs Node 22.13+.

```bash
npm install
cp .env.example .env.local
npm run dev          # production: npm run build && npm start
```

## Features
- Minecraft, FiveM, Rust, Discord Bots, VPS plans
- Stripe payments
- Client area + Admin panel
- PWA support
- DDoS protection messaging & Germany location

## Payments
Set APP_URL and STRIPE_SECRET_KEY. In Stripe, add a webhook to APP_URL/api/stripe for
checkout.session.completed and checkout.session.async_payment_succeeded, then set STRIPE_WEBHOOK_SECRET.

## Before going live
- Edit lib/plans.js: prices, specs and locations are samples.
- Replace public/logo.png with your final logo (the purple server shield is already prepared).
- Check every security, uptime and support claim against your real infrastructure.
- Serve over HTTPS.

## Admin
Set ADMIN_PASSWORD (16+ characters), open /admin, user name: admin.

## Logo
The futuristic purple/silver server shield logo is ready to use as logo.png.
