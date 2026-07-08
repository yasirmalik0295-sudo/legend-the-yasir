# 🚀 LEGEND THE YASIR - Complete Setup Guide

This guide will walk you through setting up LEGEND THE YASIR from scratch.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Local Setup](#local-setup)
3. [Supabase Setup](#supabase-setup)
4. [Vercel Deployment](#vercel-deployment)
5. [GitHub Setup](#github-setup)
6. [Google Analytics Setup](#google-analytics-setup)
7. [Custom Domain Setup](#custom-domain-setup)
8. [Environment Variables](#environment-variables)
9. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Software

- **Node.js** 20+ ([Download](https://nodejs.org))
- **npm** 10+ (comes with Node.js)
- **Git** ([Download](https://git-scm.com))
- **PostgreSQL** 16+ (or use Supabase)
- **Docker** (optional, for containerization)

### Free Accounts Needed

- [GitHub](https://github.com) - For version control
- [Supabase](https://supabase.com) - For database
- [Vercel](https://vercel.com) - For frontend hosting
- [Google Cloud](https://cloud.google.com) - For Analytics
- [Resend](https://resend.com) - For email (optional)

---

## Local Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/legend-yasir.git
cd legend-yasir
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Set Up Environment Variables

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```env
# Database (Local PostgreSQL)
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/legend_db

# Next Auth
NEXTAUTH_SECRET=generate-a-32-character-secret-key-here
NEXTAUTH_URL=http://localhost:3000

# Supabase (setup later)
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Analytics (setup later)
NEXT_PUBLIC_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX
```

### Step 4: Set Up Local Database

**Option A: Using Docker (Recommended)**

```bash
# Start PostgreSQL and app
docker-compose up -d

# Verify it's running
docker-compose ps
```

**Option B: Manual PostgreSQL Setup**

```bash
# macOS (using Homebrew)
brew install postgresql@16
brew services start postgresql@16

# Ubuntu/Debian
sudo apt-get install postgresql postgresql-contrib
sudo service postgresql start

# Windows
# Download from https://www.postgresql.org/download/windows/

# Create database and user
createdb legend_db
psql -d legend_db -c "CREATE USER legend WITH PASSWORD 'password';"
psql -d legend_db -c "ALTER ROLE legend WITH CREATEDB;"
```

### Step 5: Initialize Database Schema

```bash
# Apply schema
npx drizzle-kit push

# Verify tables were created
psql -d legend_db -c "\dt"
```

### Step 6: Start Development Server

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) in your browser.

---

## Supabase Setup

Supabase provides FREE PostgreSQL database, authentication, and storage.

### Step 1: Create Supabase Account

1. Go to [supabase.com](https://supabase.com)
2. Click **"Sign Up"**
3. Sign up with GitHub for easier integration
4. Create a new organization

### Step 2: Create New Project

1. Click **"New Project"**
2. Fill in project details:
   - **Name**: legend-yasir
   - **Database Password**: Generate a strong password
   - **Region**: Choose closest to your users (e.g., us-east-1)
3. Wait for project to initialize (~2-3 minutes)

### Step 3: Get Connection Credentials

1. Go to **Settings** → **Database**
2. Copy the **"Connection String"**
3. It should look like: `postgresql://postgres:[PASSWORD]@[HOST]:5432/postgres`

### Step 4: Configure Environment Variables

Add to `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here
```

Get these values from:
- **Settings** → **API** → Copy the URLs and keys

### Step 5: Push Schema to Supabase

```bash
# Update DATABASE_URL to Supabase
export DATABASE_URL="postgresql://postgres:[PASSWORD]@[HOST]:5432/postgres"

# Push schema
npx drizzle-kit push

# Verify
npx drizzle-kit studio
```

### Step 6: Enable Authentication (Optional)

1. Go to **Authentication**
2. Click **Providers**
3. Enable:
   - ✅ Email/Password
   - ✅ Google OAuth
   - ✅ GitHub OAuth

---

## Vercel Deployment

### Step 1: Create Vercel Account

1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub
3. Authorize Vercel

### Step 2: Push Code to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/legend-yasir.git
git push -u origin main
```

### Step 3: Deploy from Vercel

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click **"Add New..."** → **"Project"**
3. Select your GitHub repository
4. Click **"Import"**

### Step 4: Add Environment Variables

In Vercel, go to **Settings** → **Environment Variables**:

```
DATABASE_URL = postgresql://...
NEXTAUTH_SECRET = your-secret-key
NEXTAUTH_URL = https://your-domain.vercel.app
NEXT_PUBLIC_SUPABASE_URL = https://...
NEXT_PUBLIC_SUPABASE_ANON_KEY = ...
SUPABASE_SERVICE_ROLE_KEY = ...
NEXT_PUBLIC_GOOGLE_ANALYTICS_ID = G-...
```

### Step 5: Deploy

1. Click **"Deploy"**
2. Wait for build to complete (~3-5 minutes)
3. Your app is live at `https://your-project.vercel.app`

---

## GitHub Setup

### Step 1: Create Repository

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/legend-yasir.git
git push -u origin main
```

### Step 2: Add Secrets for CI/CD

1. Go to **Settings** → **Secrets and variables** → **Actions**
2. Add secrets:

```
VERCEL_TOKEN = (get from Vercel account settings)
VERCEL_ORG_ID = (get from Vercel)
VERCEL_PROJECT_ID = (get from Vercel)
DATABASE_URL = postgresql://...
NEXTAUTH_SECRET = ...
```

### Step 3: Enable GitHub Actions

1. Go to **Actions** tab
2. Click **"Enable workflows"**
3. Workflows in `.github/workflows/deploy.yml` will run automatically

---

## Google Analytics Setup

### Step 1: Create Google Analytics Account

1. Go to [analytics.google.com](https://analytics.google.com)
2. Click **"Create an account"**
3. Fill in details:
   - **Account name**: LEGEND THE YASIR
   - **Website name**: Your site name
   - **Website URL**: your-domain.com
   - **Industry**: Technology
   - **Timezone**: Your timezone

### Step 2: Get Measurement ID

1. In the left sidebar, go to **Admin** → **Data Streams**
2. Click on your website
3. Copy the **Measurement ID** (G-XXXXXXXXXX)

### Step 3: Add to Environment Variables

```env
NEXT_PUBLIC_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX
```

### Step 4: Redeploy

```bash
git add .env.local
git commit -m "Add Google Analytics"
git push
```

Vercel will automatically redeploy with the new variable.

---

## Custom Domain Setup

### Step 1: Register Domain

Options:
- [Namecheap](https://www.namecheap.com) - $0.99 first year
- [Google Domains](https://domains.google)
- [Cloudflare](https://www.cloudflare.com)
- Any domain registrar

### Step 2: Point Domain to Vercel

1. In Vercel, go to **Settings** → **Domains**
2. Enter your domain
3. Vercel will provide DNS records
4. In your domain registrar, add these DNS records:
   - CNAME: `www.yourdomain.com` → `cname.vercel-dns.com`
   - A: `yourdomain.com` → `76.76.19.21`

### Step 3: Wait for DNS Propagation

DNS changes take 24-48 hours to propagate globally. Check status:

```bash
nslookup yourdomain.com
```

### Step 4: Enable SSL (Automatic with Vercel)

SSL is automatically enabled. Check the lock icon in your browser.

---

## Environment Variables

### Complete `.env.local` Template

```env
# ===========================
# DATABASE
# ===========================
DATABASE_URL=postgresql://postgres:password@localhost:5432/legend_db

# ===========================
# AUTHENTICATION
# ===========================
NEXTAUTH_SECRET=your-super-secret-key-min-32-characters-long-here
NEXTAUTH_URL=http://localhost:3000

# ===========================
# SUPABASE
# ===========================
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here

# ===========================
# ANALYTICS
# ===========================
NEXT_PUBLIC_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX

# ===========================
# EMAIL (OPTIONAL)
# ===========================
RESEND_API_KEY=re_your_api_key

# ===========================
# STORAGE (OPTIONAL)
# ===========================
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret

# ===========================
# APP SETTINGS
# ===========================
NEXT_PUBLIC_APP_NAME=LEGEND THE YASIR
NEXT_PUBLIC_APP_URL=http://localhost:3000
NODE_ENV=development
```

### Generating NEXTAUTH_SECRET

```bash
# Using OpenSSL
openssl rand -base64 32

# Using Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Using online generator (DEV ONLY)
# https://generate-secret.vercel.app/32
```

---

## Troubleshooting

### Issue: "Cannot connect to database"

**Solution:**
```bash
# Check PostgreSQL is running
psql --version

# Check connection string
psql postgresql://postgres:password@localhost:5432/legend_db

# If using Docker
docker-compose ps
docker-compose logs postgres
```

### Issue: "Port 3000 already in use"

**Solution:**
```bash
# Kill process on port 3000
# macOS/Linux
lsof -i :3000 | grep -v PID | awk '{print $2}' | xargs kill -9

# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

### Issue: "Module not found" errors

**Solution:**
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install

# Clear Next.js cache
rm -rf .next
npm run build
```

### Issue: "Drizzle schema mismatch"

**Solution:**
```bash
# Reset database and reapply schema
npx drizzle-kit drop
npx drizzle-kit push
```

### Issue: "Vercel deployment fails"

**Solution:**
1. Check GitHub Actions logs
2. Verify all environment variables are set in Vercel
3. Check build logs: Vercel Dashboard → Deployments → Logs
4. Ensure Node.js version matches locally

### Issue: "Google Analytics not tracking"

**Solution:**
```bash
# Verify tracking is enabled
1. Check browser DevTools → Network tab for gtag requests
2. Verify NEXT_PUBLIC_GOOGLE_ANALYTICS_ID is set
3. Wait 24 hours for data to appear in GA4
4. Check GA4 dashboard for real-time events
```

---

## Next Steps

1. ✅ Local development working
2. ✅ Database configured
3. ✅ Frontend deployed to Vercel
4. ⏳ Implement authentication flows
5. ⏳ Connect YouTube API
6. ⏳ Add email notifications
7. ⏳ Launch public beta

---

## Support

- 📧 Email: support@legendyasir.com
- 📚 Docs: [legendyasir.com/docs](https://legendyasir.com/docs)
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/legend-yasir/issues)
- 💬 Discord: [Join community](https://discord.gg/legendyasir)

---

**Happy Coding! 🚀**
