# Fixit AI — Supabase-connected Phase 1

A responsive Flask website with a working repair-request form connected to Supabase.

## What's included

- Refined responsive landing page and navigation.
- Accessible repair-request form with client-side validation and submission status.
- Supabase connection configured from environment variables.
- Supabase SQL setup for a `repair_requests` table with Row Level Security (RLS).
- Flask health endpoint at `/health`.

**Important scope note:** This phase saves repair requests. It does not yet provide AI diagnosis, image analysis, repair estimates, technician booking, or user login.

## 1. Configure Supabase

1. Open your Supabase project dashboard.
2. Open **SQL Editor** and create a new query.
3. Copy the contents of `supabase_setup.sql` into the editor and run it.
4. Confirm that `public.repair_requests` exists in Table Editor.

The SQL grants anonymous visitors permission to INSERT repair requests only. It does not grant public SELECT, UPDATE, or DELETE access. Before a public launch, add rate limiting/CAPTCHA and review the RLS policy for your threat model.

## 2. Configure environment variables

The supplied local `.env` file contains the project URL and publishable key you provided. The publishable key is intended for browser use, but access is controlled by RLS. Never put a Supabase secret/service-role key in this file or in frontend code.

For another machine or a fresh checkout, copy `.env.example` to `.env` and fill in your own values:

```powershell
Copy-Item .env.example .env
```

Do not commit `.env` to Git. `.gitignore` excludes it.

## 3. Run on Windows PowerShell

Open this folder in VS Code, then run:

```powershell
python -m venv .venv
```

If PowerShell blocks activation:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Activate the environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies (use `python -m pip`):

```powershell
python -m pip install -r requirements.txt
```

Start Flask:

```powershell
python app.py
```

Open `http://127.0.0.1:5000`.

## 4. Test the Supabase connection

1. Submit a repair request on the page.
2. In Supabase Dashboard, open **Table Editor → repair_requests**.
3. Confirm the new row appears.
4. You can also visit `http://127.0.0.1:5000/health` to check that Flask is running.

If submission fails, check that the SQL setup ran successfully, the table is exposed through the Data API, RLS is enabled, and the browser has internet access.

## Production notes

- Set `FLASK_DEBUG=false` and a strong `FLASK_SECRET_KEY` in the hosting provider's environment settings.
- Configure `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` as deployment environment variables.
- Keep the publishable key paired with RLS policies. Never expose secret/service-role keys.
- Add CAPTCHA or equivalent abuse prevention before accepting public submissions at scale.
- Use a production WSGI server and HTTPS-capable hosting; do not use Flask's development server for production.
