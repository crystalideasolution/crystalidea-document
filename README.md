# Invoice Company

Next.js invoice app with authentication, invoice dashboard, CRUD API, live editor, preview, signature capture, and PDF download.

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create `.env` from the example file:

```bash
cp .env.example .env
```

3. Set these values in `.env`:

```env
DATABASE_URL="file:./dev.db"
NEXTAUTH_SECRET="replace-with-a-long-random-secret"
NEXTAUTH_URL="http://localhost:3000"
```

4. Create/update the SQLite database and Prisma client:

```bash
npm run db:push
npm run db:generate
```

5. Start the app:

```bash
npm run dev
```

Open `http://localhost:3000`.

## Features

- Register and sign in with email/password.
- Dashboard at `/:locale/dashboard`.
- Create invoices at `/:locale/invoice/new`.
- Edit invoices at `/:locale/invoice/:id`.
- Live invoice preview while editing.
- Draw a signature and show it at the end of the invoice.
- Add additional notes or terms at the end of the invoice.
- Download a PDF file directly, or use browser Print.
- CRUD API:
  - `GET /api/invoices`
  - `POST /api/invoices`
  - `GET /api/invoices/:id`
  - `PUT /api/invoices/:id`
  - `DELETE /api/invoices/:id`

## Notes

The app uses SQLite through Prisma by default. Invoice totals are recalculated on the server before saving, so the stored subtotal, discount, tax, and total stay consistent with invoice items.

## Push To GitHub

1. Create a new GitHub repository.
2. Initialize Git locally if this folder is not already a repo:

```bash
git init
git add .
git commit -m "Initial invoice app"
```

3. Connect the local folder to GitHub:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

Do not commit `.env`, `node_modules`, `.next`, or the local SQLite database. They are ignored by `.gitignore`.

## Deploy

The easiest deployment target is Vercel because this is a Next.js app.

### Option 1: Vercel

1. Push the project to GitHub.
2. Go to `https://vercel.com/new`.
3. Import the GitHub repository.
4. Add environment variables in Vercel Project Settings:

```env
DATABASE_URL="your-production-database-url"
NEXTAUTH_SECRET="a-long-random-secret"
NEXTAUTH_URL="https://your-domain.vercel.app"
```

5. Deploy the project.
6. Run Prisma database setup against the production database:

```bash
npx prisma db push
```

For production, use PostgreSQL, MySQL, or another hosted database. SQLite is fine for local development, but it is not a good fit for serverless production because files are not persistent across deployments.

### Option 2: VPS / Own Server

1. Install Node.js 20+ on the server.
2. Clone the GitHub repo.
3. Create `.env` on the server.
4. Install and build:

```bash
npm install
npm run db:push
npm run build
npm run start
```

5. Put the app behind Nginx or another reverse proxy.
6. Point your domain to the server and set `NEXTAUTH_URL` to the final `https://` domain.

## Production Checklist

- Upgrade Next.js to the latest patched version before public launch.
- Use a strong unique `NEXTAUTH_SECRET`.
- Use a hosted production database instead of local SQLite.
- Enable HTTPS on the final domain.
- Test register, login, invoice save, PDF download, and print before sharing with users.
