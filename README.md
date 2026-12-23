<div align="center">

# 🌙 Midnight Ledger

### *Every application, accounted for.*

A private internship application tracker with a calm, dark editorial interface

[**✨ Open Midnight Ledger**](https://midnightledger.vercel.app)

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

<br>

<img src="https://open-sdg.org/sdg-translations/assets/img/goals/en/4.png" width="60" alt="SDG 4: Quality Education">
<img src="https://open-sdg.org/sdg-translations/assets/img/goals/en/8.png" width="60" alt="SDG 8: Decent Work and Economic Growth">
<img src="https://open-sdg.org/sdg-translations/assets/img/goals/en/9.png" width="60" alt="SDG 9: Industry, Innovation and Infrastructure">

<br><br>

[Features](#-features) · [Security](#-security-model) · [Setup](#-setup) · [Deploy](#-deploying-to-vercel) · [API](#-api-routes) · [Tests](#-test-checklist)

</div>

---

## ✨ Features

| | Feature |
|:-:|---|
| 🔑 | Private accounts with email-delivered access tokens |
| 🗂️ | Board and list views with search, filters and sorting |
| ⏰ | Automatic “days since applied” counters and follow-up reminders |
| 📊 | Dashboard totals for active applications, interviews, offers and rejections |
| 🖱️ | Drag-and-drop status updates with an accessible selector alternative |
| 🌗 | Responsive dark and light themes |
| 📦 | JSON import and export |
| 🔄 | One-time migration of legacy browser-local applications |
| 🌕 | Account-linked feedback with optional moon ratings and device context |
| 🔗 | Developer credit linking to GitHub from every screen |

## 🧰 Technology

React and Vite · Vercel Functions · PostgreSQL (Supabase or Neon) · Resend · Zod · Lucide icons · Plain CSS with responsive design tokens

---

## 🔒 Security model

- Tokens contain at least 32 random bytes, are delivered by email and are stored only as SHA-256 hashes.
- Token verification uses a constant-time comparison.
- Session identifiers are random, HMAC-protected and stored as digests.
- Session cookies are `HttpOnly`, `Secure`, `SameSite=Lax` and expire after 30 days.
- Authentication endpoints are rate limited by IP and account identifier.
- Every application query is scoped to the authenticated `user_id`.
- API inputs are strict, normalized and length limited.

---

## 🚀 Setup

### Requirements

- Node.js 20 or later
- A Supabase or Neon Postgres database
- A Resend account
- A Vercel account for deployment

### 1. Database (Supabase)

1. Create a project in the [Supabase dashboard](https://supabase.com/dashboard).
2. Open **SQL Editor** and run [`database/migration.sql`](database/migration.sql).
3. Block direct access through Supabase’s public Data API:

```sql
alter table public.users enable row level security;
alter table public.applications enable row level security;
alter table public.sessions enable row level security;
alter table public.rate_limits enable row level security;
alter table public.feedback enable row level security;
```

4. Select **Connect → Transaction pooler → URI**.
5. Replace the password placeholder and use port `6543`.
6. Append `?sslmode=require` if the URI has no query string.

```text
postgresql://postgres.PROJECT_REF:PASSWORD@POOLER_HOST:6543/postgres?sslmode=require
```

> [!NOTE]
> Already ran the original migration? Run [`database/002_feedback.sql`](database/002_feedback.sql) in the SQL Editor, add `OWNER_EMAIL` and `VITE_GITHUB_USERNAME` in Vercel, then redeploy.

### 2. Email (Resend)

1. Create an account at [Resend](https://resend.com/).
2. Add a sending domain and publish the supplied DNS records.
3. Wait for the domain to be verified.
4. Create a sending-only API key.
5. Use a sender on the verified domain, such as `Midnight Ledger <access@mail.example.com>`.

`onboarding@resend.dev` is suitable only for limited testing with the Resend account owner’s email.

### 3. Environment variables

```powershell
Copy-Item .env.example .env.local
```

```dotenv
DATABASE_URL=postgresql://...
RESEND_API_KEY=re_...
RESEND_FROM=Midnight Ledger <access@mail.example.com>
SESSION_SECRET=replace-with-a-secure-random-value
APP_URL=http://localhost:3000
OWNER_EMAIL=owner@example.com
VITE_GITHUB_USERNAME=atiqahadryiana
```

Generate `SESSION_SECRET` in Windows PowerShell:

```powershell
$bytes = New-Object byte[] 48; $rng = [Security.Cryptography.RandomNumberGenerator]::Create(); $rng.GetBytes($bytes); [Convert]::ToBase64String($bytes); $rng.Dispose()
```

> [!CAUTION]
> Never commit `.env.local` or expose secrets through variables prefixed with `VITE_`.

### 4. Run locally

```powershell
npm install
npx vercel login
npx vercel dev
```

Plain `npm run dev` starts only Vite and does not emulate the `/api` functions. Create a production build with `npm run build`.

---

## ☁️ Deploying to Vercel

1. Push the repository to GitHub.
2. In Vercel, select **Add New → Project** and import it.
3. Use these settings:

```text
Framework: Vite
Build command: npm run build
Output directory: dist
Install command: npm install
```

4. Under **Settings → Environment Variables**, add `DATABASE_URL`, `RESEND_API_KEY`, `RESEND_FROM`, `SESSION_SECRET`, `APP_URL`, `OWNER_EMAIL` and `VITE_GITHUB_USERNAME`.
5. Deploy, set `APP_URL` to the final HTTPS address and redeploy.

### Redeploying changes

```powershell
npm run build
git add .
git commit -m "Describe the change"
git push origin main
```

Vercel publishes changes pushed to the connected production branch automatically.

---

## 🔌 API routes

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/auth/register` | Register or replace an existing token |
| `POST` | `/api/auth/login` | Exchange a token for a session |
| `POST` | `/api/auth/recover` | Replace a lost token |
| `POST` | `/api/auth/regenerate` | Regenerate a token while logged in |
| `POST` | `/api/auth/logout` | End the current session |
| `GET` | `/api/auth/me` | Read the current session |
| `GET` | `/api/applications` | List the user’s applications |
| `POST` | `/api/applications` | Create an application |
| `PUT` | `/api/applications/:id` | Update an owned application |
| `DELETE` | `/api/applications/:id` | Delete an owned application |
| `POST` | `/api/feedback` | Submit authenticated user feedback |

---

## ✅ Test checklist

- [ ] Register and confirm that no token appears in the browser.
- [ ] Receive the email and log in with its `ml_` token.
- [ ] Add, edit, move, follow up on and delete an application.
- [ ] Log out and confirm that the ledger is inaccessible.
- [ ] Log in from another browser and confirm the same data appears.
- [ ] Regenerate the token and verify that the old token cannot create a new session.
- [ ] Test recovery with registered and unknown emails; both must show the same neutral message.
- [ ] Register a second account and confirm that the accounts cannot see each other’s data.
- [ ] Open the footer GitHub link and confirm it opens in a new tab.
- [ ] Submit feedback and confirm the owner email and database row arrive.
- [ ] Submit five notes within an hour and confirm the sixth is rate limited.

---

## 📁 Project structure

```text
api/          Vercel authentication and application endpoints
database/     PostgreSQL migration
lib/          Database, auth, email, validation, and rate limiting
src/          React interface and design system
```

<div align="center">

🌙 **Every application, accounted for.** 🌙

</div>
