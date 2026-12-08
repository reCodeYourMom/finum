# Finum App - Premium Personal CFO

Premium web SaaS platform for personal financial management.

## Sprint 0 - Foundations ✅

### Tech Stack
- **Frontend**: Next.js 15 + TypeScript + TailwindCSS + shadcn/ui
- **Backend**: Vercel Serverless + Neon PostgreSQL + Prisma ORM (v5)
- **Auth**: NextAuth.js v5 (Google SSO only)
- **Fonts**: Inter (body) + JetBrains Mono (figures)

### Project Structure

```
finum-app/
├── prisma/
│   └── schema.prisma          # DB schema with User, Budget, Transaction models, etc.
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   └── login/         # Google SSO login page
│   │   ├── (dashboard)/       # Protected routes group
│   │   │   ├── cockpit/       # Cash dashboard
│   │   │   ├── budget/        # Budget management
│   │   │   ├── transactions/  # Transactions list
│   │   │   ├── patterns/      # Recurrence detection
│   │   │   ├── coach/         # Weekly review
│   │   │   └── layout.tsx     # Layout with nav + header
│   │   ├── api/
│   │   │   └── auth/[...nextauth]/  # NextAuth routes
│   │   └── layout.tsx         # Root layout with fonts
│   ├── components/
│   │   ├── layout/
│   │   │   ├── DashboardNav.tsx    # Vertical navigation
│   │   │   └── DashboardHeader.tsx # Header with user dropdown
│   │   └── ui/                # shadcn/ui components
│   ├── lib/
│   │   ├── prisma.ts          # Prisma client singleton
│   │   ├── auth.ts            # NextAuth config
│   │   └── utils.ts           # shadcn utils
│   └── middleware.ts          # Route protection
├── .env.local                 # Environment variables (git-ignored)
├── .env.example               # Variables template
└── .nvmrc                     # Node v24.3.0
```

## Requirements

### 1. Node.js

The project uses Node.js v24.3.0 (required by Prisma 5.x).

```bash
nvm use
# or
nvm use 24.3.0
```

### 2. Environment Variables

Create `.env.local` from `.env.example`:

```bash
cp .env.example .env.local
```

**Variables to configure:**

#### Database (Neon)
1. Create an account on [neon.tech](https://neon.tech)
2. Create a new project
3. Copy the connection string into `DATABASE_URL` and `DIRECT_URL`

#### NextAuth
1. Generate a secret: `openssl rand -base64 32`
2. Paste it into `AUTH_SECRET`

#### Google OAuth
1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a project
3. Enable the Google+ API
4. Create OAuth 2.0 credentials:
   - Authorized redirect URIs:
     - `http://localhost:3000/api/auth/callback/google`
     - `https://your-domain.com/api/auth/callback/google`
5. Copy the Client ID and Client Secret into `.env.local`

### 3. Database

```bash
# Generate the Prisma client
npx prisma generate

# Push the schema to Neon (for dev)
npx prisma db push

# Open Prisma Studio to browse the data
npx prisma studio
```

## Development

```bash
# Install dependencies
npm install

# Start the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Premium Color Palette

- **finum-dark**: `#0A0E1A` - Dark mode backgrounds
- **finum-gray**: 50-900 scale - Text and borders
- **finum-blue**: `#3B82F6` - Primary actions
- **finum-green**: `#10B981` - Success
- **finum-red**: `#EF4444` - Danger

## Implemented Features

### ✅ Sprint 0 (Foundations)
- [x] Next.js 15 monorepo setup
- [x] Prisma + Neon configuration
- [x] NextAuth v5 (Google SSO)
- [x] Premium design system (fonts, colors)
- [x] Route structure with groups
- [x] Dashboard layout with navigation
- [x] Base pages (empty)

### ✅ Sprint 1 (Import & Dashboard)
- [x] CSV budget import (drag & drop)
- [x] CSV transaction import (deduplication)
- [x] Full cockpit dashboard:
  - [x] Daily run-rate
  - [x] End-of-month projection
  - [x] Financial health score (0-100)
  - [x] Runway (months remaining)
  - [x] Top spending categories
  - [x] Budget vs Actual (all buckets)
  - [x] 6-month trends chart
- [x] Multi-currency conversion (EUR, USD, GBP, CHF, CAD, JPY)
- [x] Budget and transaction statistics
- [x] Transactions table with filters

### 🚧 Sprint 2 (In progress)
- [ ] Buckets CRUD UI
- [ ] Automatic assignment rules
- [ ] Priority-based rules engine
- [ ] Unassigned transactions list

### 📋 Sprint 3+ (Planned)
- [ ] Save recurring patterns
- [ ] Weekly coach review
- [ ] Budget alerts
- [ ] PDF/CSV export
- [ ] AI/RAG for advice

## Sprint 0 Manual Tests

1. **Startup**: `npm run dev` → app starts on localhost:3000
2. **Login**: Click "Se connecter avec Google" (Sign in with Google) → OAuth redirect
3. **Auth**: Google login → redirect to /cockpit
4. **Navigation**: Test the 5 menu sections
5. **Logout**: User dropdown → Déconnexion (Log out)

## Deployment

### Vercel (Recommended)

1. Push the code to GitHub
2. Connect the repo to Vercel
3. Configure the environment variables:
   - `DATABASE_URL`
   - `DIRECT_URL`
   - `AUTH_SECRET`
   - `AUTH_GOOGLE_ID`
   - `AUTH_GOOGLE_SECRET`
   - `AUTH_URL` (production URL)
4. Deploy

## Code Conventions

- **Components**: PascalCase (`DashboardNav.tsx`)
- **Utility files**: camelCase (`prisma.ts`)
- **API routes**: kebab-case folders
- **CSS**: Tailwind classes only
- **Imports**: `@/` alias for `src/`

## Design Principles

1. **One function = one distinct UX space**
2. **No AI in calculations** (advice only)
3. **Human decision required**
4. **Intentional friction** (no "magic")
5. **Premium design** (dense + modern)

## Support

For questions or bugs, open an issue on GitHub.

---

## 📊 Project Statistics

- **Version**: Sprint 1 - Import & Dashboard
- **Date**: January 28, 2026
- **Stack**: Next.js 15 + Prisma 5 + NextAuth v5 + Neon
- **Files**: 40+ components and services
- **LOC**: ~3,300 lines
- **API Endpoints**: 5
- **Pages**: 5
- **Tests**: Manual ✅

---

## 📚 Documentation

- **README.md** (this file) - Overview
- **SETUP_GUIDE.md** - Step-by-step setup guide
- **QUICK_START.md** - 5-minute quick start
- **COMMANDS.md** - Useful commands reference
- **SPRINT_0_COMPLETE.md** - Sprint 0 details
- **SPRINT_1_COMPLETE.md** - Sprint 1 details

---

**Last updated**: January 28, 2026 - Sprint 1 completed 🎉
