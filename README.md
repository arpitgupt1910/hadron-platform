# Hadron Internal Platform

Private internal platform for Hadron Founders Club — directory, requests, mentorship, CRM, and portfolio management.

## Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Set up environment
```bash
cp .env.example .env.local
# Fill in your Airtable and Supabase credentials
```

### 3. Set up Supabase database
- Go to your Supabase dashboard → SQL Editor
- Paste and run the contents of `supabase-setup.sql`

### 4. Set up Airtable
Make sure your existing Airtable base has:
- **Projects table** (existing — update column mapping in `.env.local` if names differ)
- **Applications table** (existing — don't touch)
- **Vendors table** (new — add as tab)
- **Mentors table** (new — add as tab)
- **Resources table** (new — add as tab)
- **Polygon POCs table** (new — add as tab)

### 5. Run locally
```bash
npm run dev
```
Open http://localhost:3000

### 6. Create admin account
1. Sign up at `/signup`
2. In Supabase SQL Editor, run:
```sql
UPDATE users SET role = 'admin' WHERE email = 'your-email@hadronfc.com';
```

### 7. Deploy to Vercel
```bash
npx vercel --prod
```
Set environment variables in the Vercel dashboard.

## Architecture
- **Frontend**: Next.js 14 (App Router) + Tailwind CSS
- **Auth + App DB**: Supabase (PostgreSQL)
- **Project Data**: Airtable (read-only, admin labels write back)
- **Hosting**: Vercel

## Data Flow
- Projects, Applications, Vendors, Mentors, Resources → **Airtable** (you manage)
- User accounts, Requests, CRM, Mentor sessions → **Supabase** (app manages)
- Admin labels (health score, BD flag, notes) → **Write back to Airtable**
