# ShopHub

A multi-vendor marketplace: sellers list products, customers buy them and admins run the platform.

**Stack:** Next.js 16 (App Router) · React 19 · TypeScript · Prisma · PostgreSQL · Auth.js v5 · Tailwind CSS v4 · PayPal · Cloudinary · Resend

## Features

| Role | What they can do |
|---|---|
| Customer | Browse products, use a cart, check out, view orders, manage a profile |
| Seller | Apply to sell, manage products, view incoming orders, edit settings |
| Admin | Manage users, sellers, categories, orders and disputes |

- Role-based route protection for the admin, seller and customer pages
- Google and email/password sign-in
- Product image uploads through Cloudinary
- Order confirmation emails through Resend
- Prisma schema with 16 models

## Run locally

You need Node.js and a PostgreSQL database.

```bash
git clone https://github.com/ARDEV04/E-Commerce-FullStack.git
cd E-Commerce-FullStack
npm install
# create .env with the variables below
npx prisma generate
npm run db:push
npm run db:seed
npm run dev
```

Open http://localhost:3000.

Set `ADMIN_EMAIL` and `ADMIN_PASSWORD` before seeding so the admin account doesn't use the default.

## Environment variables

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection |
| `AUTH_SECRET`, `NEXTAUTH_URL` | Auth.js |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in |
| `NEXT_PUBLIC_PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`, `PAYPAL_MODE` | Payments (`sandbox`) |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Image uploads |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Email |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Seeded admin account |
| `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_APP_NAME` | App settings |

See [DEPLOYMENT.md](DEPLOYMENT.md) to deploy on Vercel with Supabase.

## Known limitations

- Checkout trusts prices sent by the browser. Use PayPal sandbox only until prices are recalculated on the server.
