# VerifiedMeasure - Deployment Guide

## Quick Deploy (3 Steps)

### 1. Upload to GitHub
1. Download the zip file
2. Extract it
3. Go to github.com → New Repository → name it `verifiedmeasure`
4. Upload all files to the repo (drag and drop the entire folder)

### 2. Setup Supabase Database
1. Go to supabase.com → Create New Project
2. Name: `verifiedmeasure`
3. Choose a region and set a password
4. Once created, go to **SQL Editor**
5. Click **New Query**
6. Copy the ENTIRE contents of `DATABASE_SETUP.sql`
7. Paste and click **Run**
8. You should see "Success. No rows returned" - this is correct!
9. Go to **Settings** → **API** and copy:
   - **Project URL** (looks like https://xxxxx.supabase.co)
   - **anon/public key** (long string starting with eyJ...)

### 3. Deploy to Vercel
1. Go to vercel.com → Sign in with GitHub
2. Click **Add New** → **Project**
3. Import your `verifiedmeasure` repository
4. Before deploying, add Environment Variables:
   - `NEXT_PUBLIC_SUPABASE_URL` = (paste your Project URL)
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY` = (paste your anon key)
5. Click **Deploy**
6. Wait 1-2 minutes
7. Your site will be live at: https://verifiedmeasure.vercel.app (or similar)

## Create Admin Account

1. Go to your deployed site
2. Click **Sign Up**
3. Fill in your details (must use work email, not Gmail/Yahoo)
4. Check email → click verification link
5. Go back to Supabase → SQL Editor → New Query
6. Run this (replace with YOUR email):

```sql
UPDATE user_profiles 
SET role = 'admin', credits = 999999 
WHERE email = 'your@email.com';
```

7. Refresh your site → you should see the Admin Panel

## Test the Platform

### As Admin:
- Upload a CSV of leads (Upload CSV button)
- View leads in the table
- Go to Users section → grant credits to users

### As Client:
- Open incognito window
- Sign up with different work email
- Verify email → login
- You should see 0 credits
- Admin grants you credits
- Refresh → credits appear
- Select leads → Download → CSV downloads
- Credits deduct properly
- Re-download same leads → FREE (no credit cost)

## CSV Format for Leads

Your CSV should have these columns (header row required):

```
company_name,contact_name,email,phone,industry,location,company_size,revenue_range,capital_need
```

Example:
```
company_name,contact_name,email,phone,industry,location,company_size,revenue_range,capital_need
Acme Corp,John Doe,john@acme.com,555-1234,SaaS,CA,50-100,$5M-$10M,$500K-$1M
```

## Troubleshooting

**Database shows "Success. No rows returned"** - This is CORRECT! It means tables were created successfully.

**Build fails with TypeScript errors** - Make sure you uploaded ALL files including `tsconfig.json` and `package.json`

**Can't log in after signup** - Check your email for the verification link. Must click it first.

**Credits not showing** - Run the SQL query to make yourself admin. Refresh the page.

**CSV upload fails** - Check that your CSV has the correct column names and structure.

## Support

If you run into issues:
1. Check Vercel deployment logs
2. Check Supabase logs in the dashboard
3. Make sure environment variables are set correctly
4. Make sure you ran the complete DATABASE_SETUP.sql script

---

Built with Next.js 14, TypeScript, Tailwind CSS, and Supabase
