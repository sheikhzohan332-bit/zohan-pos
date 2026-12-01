# SADIO COSMETICS

Online cosmetics store for Saudi Arabia: website, admin dashboard, shared API, and (later) an Android app.

| Folder    | What it is |
| --------- | ---------- |
| `web/`    | Next.js website + admin dashboard + REST API (`/api/v1`) + database (Prisma, PostgreSQL) |
| `mobile/` | Android app (Expo / React Native) - added in step 7, uses the same API |

## Progress

| Step | Scope | Status |
| ---- | ----- | ------ |
| 1 | Project setup, full database design, secure accounts (customer / admin), base design, home + shop pages | Built - run `web/setup.cmd` to verify |
| 2 | Products: admin product management, images, variants/shades, expiry batches, product page, filters, sorting | Next |
| 3 | Cart, wishlist, coupons, delivery zones, checkout, orders, Cash on Delivery | |
| 4 | Admin dashboard: orders, customers, inventory, reports, low-stock and expiry alerts | |
| 5 | Online payments with Moyasar (mada, Visa/Mastercard, Apple Pay), refunds | |
| 6 | Reviews with photos, order tracking, returns, back-in-stock alerts, info pages | |
| 7 | Android app (Expo), push notifications, APK | |
| 8 | Production deployment, backups | |

## First-time setup (Windows)

### 1. Install the tools (once)
- **Node.js LTS** - https://nodejs.org (Windows Installer, accept the defaults)
- **Visual Studio Code** - https://code.visualstudio.com

### 2. Create the free database on Neon
1. Go to https://neon.com and sign up (free plan, no card needed).
2. Create a project: name `sadio-cosmetics`, the region closest to Saudi Arabia that Neon offers (for example Frankfurt).
3. Click **Connect**, turn **Connection pooling OFF**, and copy the connection string.
   It looks like `postgresql://neondb_owner:...@ep-xxxx.region.aws.neon.tech/neondb?sslmode=require`.

### 3. Run the setup
1. Open the `web` folder and double-click **`setup.cmd`**.
2. The first time, it creates a `.env` file and opens it in Notepad:
   - paste the Neon string after `DATABASE_URL=` (keep the quotes),
   - set `ADMIN_EMAIL` and a strong `ADMIN_PASSWORD` (at least 10 characters) for your admin login,
   - save and close Notepad.
3. Double-click **`setup.cmd`** again. It installs everything, creates the tables, adds the admin account,
   runs the tests and builds the site. Everything is written to `web\setup-log.txt`.

### 4. Start the website
```powershell
cd C:\Users\SAIF\Desktop\sadio-cosmetics\web
npm run dev
```
Open http://localhost:3000 - the store. Sign in with your admin email and open http://localhost:3000/admin.
Press `Ctrl + C` in the terminal to stop.

## Everyday commands (run inside `web`)

| Command | What it does |
| ------- | ------------ |
| `npm run dev` | Start the website with live reload |
| `npm test` | Run the automated tests (some use the database in `.env`) |
| `npm run build` | Production build - also checks every page for errors |
| `npm run db:studio` | Open Prisma Studio to look at the database in your browser |
| `npm run db:migrate` | After a change to `prisma/schema.prisma`: update the database |
| `npm run db:seed` | Re-add categories/settings/admin (never duplicates) |

## How it is built

- **Money** is stored in halalas (1 SAR = 100) as whole numbers; prices include 15% VAT.
- **Accounts**: passwords hashed with scrypt; sign-in creates a session whose token is stored only as a hash.
  The website uses an httpOnly cookie, the app sends `Authorization: Bearer <token>`.
  Sign-up always creates a customer - admins are created only by the seed or by another admin.
- **Security**: every API input is validated with zod (unknown fields are refused), requests that change
  data from another website are blocked (CSRF check), login attempts are rate-limited,
  admin pages and admin APIs check the role on the server.
- **Secrets** live only in `web/.env`, which is never committed or shared.

## API (used by the website and the app)

| Method | Path | Who |
| ------ | ---- | --- |
| POST | `/api/v1/auth/register` | anyone (`client: "mobile"` returns a token) |
| POST | `/api/v1/auth/login` | anyone |
| POST | `/api/v1/auth/logout` | signed in |
| GET / PATCH | `/api/v1/me` | signed in |
| POST | `/api/v1/me/password` | signed in |
| GET | `/api/v1/categories` | anyone |
| GET | `/api/v1/health` | anyone - checks the database connection |
