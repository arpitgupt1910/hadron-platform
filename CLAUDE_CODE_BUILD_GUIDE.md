# Hadron Internal Platform — Claude Code Build Guide

## Overview

Build an internal platform (codename: "Hadron Bookface") for Hadron Founders Club. This is a private, members-only web app serving two audiences:

1. **Founders** — directory, requests, mentorship, resources, vendor list
2. **Admins** (Hadron ops team) — project management, CRM, pipeline, portfolio health

A working React prototype is included as `hadron_platform_v2.jsx`. Use it as the UI reference — the design, layout, component structure, and color system are approved.

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Frontend                          │
│              Next.js 14+ (App Router)                │
│              Tailwind CSS + DM Sans                  │
│              Dark theme (see prototype)              │
└──────────┬──────────────────┬───────────────────────┘
           │                  │
           ▼                  ▼
┌──────────────────┐ ┌───────────────────────┐
│   Supabase       │ │   Airtable API        │
│   - Auth         │ │   - Projects (source  │
│   - PostgreSQL   │ │     of truth)         │
│   - Storage      │ │   - Applications      │
│   - Realtime     │ │   (inbound pipeline)  │
└──────────────────┘ └───────────────────────┘
```

### Key Architecture Decision: Existing Airtable Stays Intact

Hadron already has a working pipeline: hadronfc.com application form → Airtable. **This must not be modified.** The platform connects to the EXISTING Airtable base as a read layer and only writes back admin labels.

**CRITICAL: Do not create a new Airtable base.** Connect to the existing one. Add new tables (Vendors, Mentors, Resources, Polygon POCs) as new tabs in the same base.

**How the platform interacts with Airtable:**
- READS all project and application data from existing tables (no modification)
- READS from new tables: Vendors, Mentors, Resources, Polygon POCs
- WRITES BACK only admin labels: health score, BD pipeline flag, status, admin notes, last check-in date
- NEVER creates, deletes, or modifies core project/application records

**What lives in Airtable (existing + new tables):**
- Projects table (EXISTING) — name, founder, TG, email, X, website, sector, cohort, campus, location, funding, Polygon stats, attachments
- Applications table (EXISTING) — inbound from hadronfc.com website form, untouched
- Vendors table (NEW) — name, category, description, website, contact, location, rating
- Mentors table (NEW) — name, role, expertise, campus, bio, availability
- Resources table (NEW) — title, type, category, URL, description
- Polygon POCs table (NEW) — name, role, team, expertise, contact method

**What lives in Supabase (app-generated data only):**
- User accounts and auth (founders, mentors, admins)
- Requests (intro, meeting, office access, UX review)
- CRM contacts and deals (admin-entered via platform UI)
- Mentor session requests (founder-submitted)
- Forum posts (future)

---

## Airtable Schema

### EXISTING TABLE: Projects (DO NOT MODIFY STRUCTURE)
Connect to your existing Projects table. Map your column names in the API config. Add these columns if they don't already exist — but do NOT recreate the table:

| Field | Type | Notes |
|-------|------|-------|
| Project Name | Single line text | Primary field (likely exists) |
| Founder Name | Single line text | Likely exists |
| Founder Email | Email | Likely exists |
| Description | Long text | Likely exists |
| Sector | Single select | Likely exists |
| Status | Single select | Active, Alumni, On-hold, Rejected |
| Cohort | Single select | DXB-2025, NYC-2024, etc. |
| Campus | Single select | Dubai, New York, Remote |
| Location | Single line text | City, Country — ADD IF MISSING |
| Telegram | Single line text | ADD IF MISSING |
| Website | URL | Likely exists |
| X Handle | Single line text | ADD IF MISSING |
| Funding Runway | Currency | ADD IF MISSING |
| Last Round | Single select | ADD IF MISSING |
| Last Investors | Long text | ADD IF MISSING |
| Polygon Transactions | Number | ADD IF MISSING |
| Polygon TVL | Currency | ADD IF MISSING |
| Polygon Unique Users | Number | ADD IF MISSING |
| Health Score | Single select | Green, Yellow, Red — ADD IF MISSING (platform writes back) |
| BD Pipeline | Checkbox | ADD IF MISSING (platform writes back) |
| Admin Notes | Long text | ADD IF MISSING (platform writes back) |
| Last Check-in | Date | ADD IF MISSING (platform writes back) |
| Attachments | Attachment | Likely exists |

### EXISTING TABLE: Applications (DO NOT TOUCH)
The website form → Airtable pipeline stays 100% intact. The platform only READS this table to display the Pipeline kanban. Map your existing column names in the API config. The only write-back is status labels if you want to update them from the platform UI.

### NEW TABLE: Vendors (add as new tab in same base)
| Field | Type | Notes |
|-------|------|-------|
| Name | Single line text | Primary field |
| Category | Single select | Audit, Legal, Market Making, Growth, Design, Recruiting, DevOps |
| Description | Long text | |
| Website | URL | |
| Contact | Single line text | Name or "via Hadron" |
| Location | Single line text | |
| Rating | Number (1 decimal) | 1.0 - 5.0 |

### NEW TABLE: Mentors (add as new tab in same base)
| Field | Type | Notes |
|-------|------|-------|
| Name | Single line text | Primary field |
| Role | Single line text | e.g. "Co-Founder, Polygon" |
| Expertise | Multiple select | Strategy, Technical, Growth, Legal, Fundraising, etc. |
| Campus | Single select | Dubai, NYC, Remote |
| Bio | Long text | Short bio |
| Available | Checkbox | Currently accepting sessions? |

### NEW TABLE: Resources (add as new tab in same base)
| Field | Type | Notes |
|-------|------|-------|
| Title | Single line text | Primary field |
| Type | Single select | Video, Doc, Podcast, Template |
| Category | Single select | Fundraising, Market Making, Tokenomics, Legal, Growth, Technical |
| URL | URL | Link to resource |
| Description | Long text | |

### NEW TABLE: Polygon POCs (add as new tab in same base)
| Field | Type | Notes |
|-------|------|-------|
| Name | Single line text | Primary field |
| Role | Single line text | |
| Team | Single select | Engineering, BD, Marketing, Legal, Grants |
| Expertise | Long text | |
| Contact Method | Single line text | "via Hadron" or preferred method |

---

## Supabase Schema

### users
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  role TEXT NOT NULL CHECK (role IN ('founder', 'mentor', 'admin')),
  avatar_url TEXT,
  airtable_project_id TEXT, -- links founder to their Airtable project record
  created_at TIMESTAMPTZ DEFAULT now()
);
```

### requests
```sql
CREATE TABLE requests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  requester_id UUID REFERENCES users(id),
  type TEXT NOT NULL CHECK (type IN ('intro', 'meeting', 'office_access', 'ux_review')),
  target TEXT NOT NULL,
  urgency TEXT NOT NULL CHECK (urgency IN ('Normal', 'High', 'Critical')),
  category TEXT, -- for intros: Investor, Partner, Technical, Hiring, Legal
  status TEXT NOT NULL DEFAULT 'Pending' CHECK (status IN ('Pending', 'Approved', 'Declined', 'Completed')),
  notes TEXT,
  admin_notes TEXT,
  assigned_to UUID REFERENCES users(id),
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- RLS: founders only see their own requests
ALTER TABLE requests ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Founders see own requests" ON requests
  FOR SELECT USING (auth.uid() = requester_id);
CREATE POLICY "Admins see all requests" ON requests
  FOR ALL USING (
    EXISTS (SELECT 1 FROM users WHERE id = auth.uid() AND role = 'admin')
  );
```

### crm_contacts
```sql
CREATE TABLE crm_contacts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_name TEXT NOT NULL,
  contact_person TEXT,
  type TEXT CHECK (type IN ('Partner', 'Investor', 'Vendor', 'Partnership', 'Membership', 'Sponsor')),
  stage TEXT CHECK (stage IN ('Lead', 'Outreach', 'Negotiation', 'Active', 'Closed-Won', 'Closed-Lost')),
  notes TEXT,
  last_touch DATE,
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMPTZ DEFAULT now()
);
```

### mentor_sessions
```sql
CREATE TABLE mentor_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  founder_id UUID REFERENCES users(id),
  mentor_id UUID REFERENCES users(id),
  agenda TEXT NOT NULL,
  preferred_date DATE,
  notes TEXT,
  status TEXT DEFAULT 'Pending' CHECK (status IN ('Pending', 'Approved', 'Completed', 'Cancelled')),
  created_at TIMESTAMPTZ DEFAULT now()
);
```

### vendors — REMOVED: lives in Airtable, not Supabase

### resources — REMOVED: lives in Airtable, not Supabase

---

## Airtable Integration

### Setup
```bash
npm install airtable
```

### Server-side API route: `/app/api/projects/route.ts`

**IMPORTANT:** The field names below (e.g. 'Project Name', 'Founder Name') must match your EXISTING Airtable column names. If your columns are named differently, update the mapping. First step when connecting: open your Airtable base, note the exact column names, and update the `record.get('...')` calls below.

```typescript
import Airtable from 'airtable';

const base = new Airtable({ apiKey: process.env.AIRTABLE_API_KEY })
  .base(process.env.AIRTABLE_BASE_ID!);

export async function GET() {
  const records = await base('Projects').select({
    view: 'Grid view', // or a filtered view
    sort: [{ field: 'Modified', direction: 'desc' }],
  }).all();

  const projects = records.map(record => ({
    id: record.id,
    name: record.get('Project Name'),
    founder: record.get('Founder Name'),
    description: record.get('Description'),
    sector: record.get('Sector'),
    status: record.get('Status'),
    cohort: record.get('Cohort'),
    campus: record.get('Campus'),
    location: record.get('Location'),
    telegram: record.get('Telegram'),
    email: record.get('Founder Email'),
    website: record.get('Website'),
    x: record.get('X Handle'),
    fundingLeft: record.get('Funding Runway'),
    lastRound: record.get('Last Round'),
    lastInvestors: record.get('Last Investors'),
    polygonTxns: record.get('Polygon Transactions'),
    polygonTVL: record.get('Polygon TVL'),
    polygonUsers: record.get('Polygon Unique Users'),
    healthScore: record.get('Health Score')?.toLowerCase() || 'green',
    bdPipeline: record.get('BD Pipeline') || false,
    notes: record.get('Admin Notes'),
    lastCheckin: record.get('Last Check-in'),
    attachments: record.get('Attachments') || [],
  }));

  return Response.json(projects);
}
```

### Write-back for admin labels: `PATCH /app/api/projects/[id]/route.ts`
```typescript
export async function PATCH(req: Request, { params }: { params: { id: string } }) {
  const body = await req.json();

  // Only allow updating admin-controlled fields
  const allowedFields: Record<string, string> = {
    healthScore: 'Health Score',
    bdPipeline: 'BD Pipeline',
    notes: 'Admin Notes',
    status: 'Status',
    lastCheckin: 'Last Check-in',
  };

  const updates: Record<string, any> = {};
  for (const [key, airtableField] of Object.entries(allowedFields)) {
    if (key in body) {
      updates[airtableField] = key === 'healthScore'
        ? body[key].charAt(0).toUpperCase() + body[key].slice(1)
        : body[key];
    }
  }

  const record = await base('Projects').update(params.id, updates);
  return Response.json({ success: true, id: record.id });
}
```

### Applications pipeline: `GET /app/api/applications/route.ts`
```typescript
export async function GET() {
  const records = await base('Applications').select({
    sort: [{ field: 'Applied Date', direction: 'desc' }],
  }).all();

  const applications = records.map(record => ({
    id: record.id,
    teamName: record.get('Team Name'),
    summary: record.get('Project Summary'),
    email: record.get('Founder Email'),
    website: record.get('Website'),
    status: record.get('Status'),
    polygonBD: record.get('Polygon BD Status'),
    appliedDate: record.get('Applied Date'),
    reviewerNotes: record.get('Reviewer Notes'),
  }));

  return Response.json(applications);
}
```

---

## Environment Variables

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Airtable
AIRTABLE_API_KEY=your_airtable_pat
AIRTABLE_BASE_ID=your_base_id

# Optional: Telegram bot for notifications
TELEGRAM_BOT_TOKEN=your_bot_token
```

---

## Project Structure

```
hadron-platform/
├── app/
│   ├── layout.tsx                  # Root layout with DM Sans font
│   ├── page.tsx                    # Redirect to /dashboard
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── signup/page.tsx
│   ├── (app)/
│   │   ├── layout.tsx              # Sidebar layout (auth-gated)
│   │   ├── dashboard/page.tsx      # Founder: My Project stats
│   │   ├── directory/page.tsx      # Founder directory with location
│   │   ├── vendors/page.tsx        # Vendor directory
│   │   ├── mentors/page.tsx        # Mentorship tab
│   │   ├── requests/page.tsx       # My Requests (RLS-filtered)
│   │   ├── resources/page.tsx      # Resource library
│   │   └── admin/
│   │       ├── projects/page.tsx   # Airtable-synced project management
│   │       ├── pipeline/page.tsx   # Application pipeline (Airtable)
│   │       ├── crm/page.tsx        # CRM
│   │       └── portfolio/page.tsx  # Portfolio health
│   └── api/
│       ├── projects/
│       │   ├── route.ts            # GET all projects from Airtable
│       │   └── [id]/route.ts       # PATCH admin labels back to Airtable
│       ├── applications/
│       │   ├── route.ts            # GET applications from Airtable
│       │   └── [id]/route.ts       # PATCH application status
│       └── webhooks/
│           └── airtable/route.ts   # Optional: webhook for real-time sync
├── components/
│   ├── sidebar.tsx
│   ├── modal.tsx
│   ├── badge.tsx
│   ├── project-card.tsx
│   ├── request-form.tsx
│   ├── vendor-card.tsx
│   └── mentor-card.tsx
├── lib/
│   ├── supabase/
│   │   ├── client.ts
│   │   ├── server.ts
│   │   └── middleware.ts
│   ├── airtable.ts                 # Airtable client config
│   └── types.ts                    # Shared TypeScript types
├── middleware.ts                    # Auth middleware
├── tailwind.config.ts
├── .env.local
└── package.json
```

---

## Build Phases

### Phase 1 (Week 1-2): Foundation
- [ ] Next.js project setup with Tailwind
- [ ] Supabase project + auth (email + optional wallet connect)
- [ ] Airtable connection + projects API routes
- [ ] Sidebar layout (matching prototype exactly)
- [ ] Founder directory (with location, search, filters)
- [ ] Vendor directory
- [ ] Resources library
- [ ] Admin: Manage Projects (read from Airtable, filter/label/annotate)

### Phase 2 (Week 3-4): Requests & Mentorship
- [ ] Request forms (intro with urgency, meeting, office access, UX review)
- [ ] Row-level security: founders see only their own requests
- [ ] Mentor directory + session request flow
- [ ] Founder dashboard: My Project stats (funding, chain activity)
- [ ] Admin: request queue with approve/decline

### Phase 3 (Week 5-6): Pipeline & CRM
- [ ] Application pipeline from Airtable (kanban view)
- [ ] Application status updates (write back to Airtable)
- [ ] CRM for partnerships, memberships, events
- [ ] Portfolio health dashboard
- [ ] Email/TG notifications for request status changes

### Phase 4 (Week 7-8): Polish & Deploy
- [ ] Mobile responsive
- [ ] Admin dashboard with real metrics
- [ ] Airtable webhook for real-time sync (optional)
- [ ] Deploy to Vercel
- [ ] Seed production data

---

## Design Tokens (from prototype)

```css
:root {
  --bg: #0a0a0f;
  --surface: #12121a;
  --surface-hover: #1a1a28;
  --border: #1f1f2e;
  --border-active: #4a6cf7;
  --accent: #4a6cf7;
  --accent-glow: rgba(74, 108, 247, 0.15);
  --text: #e8e8ed;
  --text-muted: #8888a0;
  --text-dim: #55556a;
  --success: #34d399;
  --warning: #fbbf24;
  --danger: #f87171;
  --purple: #a78bfa;
  --cyan: #22d3ee;
  --font: 'DM Sans', -apple-system, sans-serif;
}
```

---

## Critical Implementation Notes

1. **Airtable rate limits**: Airtable allows 5 requests/second. Cache project data on the server side (revalidate every 30-60 seconds using Next.js ISR or SWR).

2. **Row-level security for requests**: Founders must ONLY see their own requests. Use Supabase RLS policies. Never expose other founders' request data.

3. **Admin role gating**: Admin routes should check user role server-side. Don't rely on client-side checks alone.

4. **Airtable write-back**: Only admin-controlled fields (health score, BD pipeline, status, notes, last check-in) should be writable from the platform. Raw project data should only be edited in Airtable directly.

5. **Attachments**: Airtable stores attachments natively. Display them in the UI using the Airtable attachment URLs. For new attachments, upload to Supabase Storage and link the URL back to Airtable.

6. **Polygon chain data**: For v1, these are manual fields in Airtable. For v2, consider pulling from Polygonscan API or Dune Analytics for real-time data.
