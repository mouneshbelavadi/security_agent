# VS Techsol - Internal Visitor Verification System

An internal gate pass and visitor verification web application built for **VS Techsol** security guards, administrators, and employee hosts using Next.js 14 (App Router), TypeScript, Prisma, PostgreSQL (Neon-ready), and Gmail SMTP.

---

## 1. Key Capabilities

### Guard Portal (`/guard`)
- **3-Step Visitor Intake (`/guard/new`)**:
  - **Returning Visitor Lookup (`/api/visitors/lookup`)**: Search by phone, email, name, or ID number to auto-fill returning visitor details (`Visit #2+`) and optionally reuse a saved ID photo on file or take a fresh photo.
  - **Host Selection**: Search active employees by name or department with masked host emails.
  - **Flexible Govt ID Verification**: Select `AADHAAR`, `DRIVING_LICENCE`, `VOTER_ID`, `PASSPORT`, `PAN`, or `OTHER` and provide **either** an **ID Photo** (compressed client-side and stored in PostgreSQL `UploadedFile`) **or** an **ID Number** (minimum 4 characters), plus an optional visitor face photo.
- **Live Request Tracking & OTP Gate Check (`/guard/request/[id]`)**:
  - Auto-polls host decision (`WAITING_HOST` -> `APPROVED` / `DENIED` / `EXPIRED`) with retry email option if delivery fails.
  - Guard verifies the 6-digit OTP sent to the visitor's email (max 3 attempts before automatic `LOCKED` state).
- **Today's Visitors (`/guard/today`)**:
  - Tracks all visitors checked in today (IST day boundaries), highlights repeat visitors (`Visit #N`), and lets guards record **Visitor Left** exit timestamps.

### Host Employee Portal (`/host`, `/host/requests/[id]`)
- **Zero ID Document Exposure**: Hosts see visitor name, masked phone number, purpose, and optional face photo only. Government ID photos and ID numbers are strictly restricted to guards (at capture) and admins (`/api/uploads/[filename]` enforces role-based privacy checks).
- **Gmail SMTP Arrival Alerts & Visitor OTP**: Host receives `"A visitor has arrived to meet you"` via Gmail SMTP (also mirrored in `/demo/email-inbox` for `@example.com` demo hosts). Clicking **Approve** generates a 6-digit OTP stored only as an HMAC-SHA256 hash (valid for 5 minutes) and emails it directly to the visitor.

### Admin Console (`/admin/log`, `/admin/employees`, `/admin/guards`)
- **Prominent Aadhaar / Govt ID Inspection**: Table **ID / Aadhaar** column shows thumbnail previews, ID type, photo indicator, recorded ID number, full non-cropped image viewer, and **Open Full Image** link.
- **Three Unified Views on `/admin/log`**:
  - **All Visit Logs**: Search across visitor name, phone, email, ID number, host, or guard; filter by IST date, status, Host Employee, Guard, or Same Visitor with pagination.
  - **Same-Visitor Histories**: Groups all visits and historical ID uploads chronologically under each unique `Visitor` profile (`phone` as canonical key).
  - **All User & System Activity**: Tracks sign-ins, failed logins, sign-outs, password changes, guard/employee management updates, host decisions, OTP attempts, expirations, and gate entry/exit events.
- **Staff Directory Management**: Add/import/deactivate host employees (`/admin/employees`) and create, toggle, or reset passwords for gate guards (`/admin/guards`).

---

## 2. Quick Start (Local Development)

### Prerequisites
- Node.js 18+ and npm
- PostgreSQL database (local PostgreSQL or Neon Postgres)
- Gmail account with an App Password for SMTP

### Setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Configure environment variables by copying `.env.example` to `.env` and filling in your database and Gmail SMTP credentials:
   ```bash
   cp .env.example .env
   ```
3. Push the Prisma schema and seed demo accounts:
   ```bash
   npm run prisma:push
   npm run seed
   ```
   To wipe visit logs/uploads/outbox and re-seed clean demo accounts:
   ```bash
   npm run demo:reset
   ```
4. Start the application:
   ```bash
   npm run build
   npm start
   # Or run in development mode:
   npm run dev
   ```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 3. Demo User Accounts & Credentials

All seeded demo accounts share the default demo password (`mustChangePassword: false`):

**Default Demo Password:** `GatePass2026!`

| Role | Username (Login) | Full Name / Department | Initial Route |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin` | System Administrator | `/admin` |
| **Guard 1** | `guard1` | Gate Guard Alpha | `/guard` |
| **Guard 2** | `guard2` | Gate Guard Bravo | `/guard` |
| **Employee (HR)** | `priya.sharma@example.com` | Priya Sharma (Human Resources) | `/host` |
| **Employee (Finance)** | `anita.desai@example.com` | Anita Desai (Finance) | `/host` |
| **Employee (IT)** | `arun.kumar@example.com` | Arun Kumar (IT & Systems) | `/host` |
| **Employee (Operations)** | `sunita.rao@example.com` | Sunita Rao (Operations & Facilities) | `/host` |

---

## 4. Environment Variables (`.env` / Vercel)

Set these variables in `.env` locally or in **Vercel Project Settings -> Environment Variables**:

| Variable | Description | Example / Default |
| :--- | :--- | :--- |
| `DATABASE_URL` | PostgreSQL connection string (e.g. Neon Postgres) | `postgresql://...?sslmode=require` |
| `SESSION_SECRET` | Random 32+ character HMAC session signing key | Strong random 32+ char string |
| `COMPANY_NAME` | Organization name shown across UI and emails | `VS Techsol` |
| `APP_BASE_URL` | Public URL (optional on Vercel; auto-resolved from `VERCEL_URL`) | `http://localhost:3000` |
| `SMTP_HOST` | Outgoing SMTP host | `smtp.gmail.com` |
| `SMTP_PORT` | Outgoing SMTP port (`465` for SSL) | `465` |
| `SMTP_USER` | Gmail sender address | `your-gmail@gmail.com` |
| `SMTP_PASS` | 16-character Gmail App Password | `xxxx xxxx xxxx xxxx` |
| `MAIL_FROM` | Email sender header | `"VS Techsol Gate Security <your-gmail@gmail.com>"` |
| `OTP_PROVIDER` | OTP delivery channel | `email` |
| `REQUEST_EXPIRY_MINUTES` | Host approval timeout window in minutes | `10` |
| `OTP_EXPIRY_MINUTES` | Visitor OTP validity window in minutes | `5` |
| `UPLOAD_DIR` | Fallback local upload directory (primary uploads saved in DB) | `./uploads` |

---

## 5. Available npm Scripts

- `npm run dev` - Run Next.js dev server
- `npm run build` - Run `prisma generate && next build`
- `npm start` - Start compiled Next.js production server
- `npm run lint` - Run Next.js ESLint checks
- `npm run prisma:generate` - Generate Prisma Client
- `npm run prisma:push` - Sync `prisma/schema.prisma` to PostgreSQL
- `npm run seed` - Seed demo users and employees
- `npm run demo:reset` - Reset visits, visitors, emails, uploads, and audit logs and re-seed demo accounts
