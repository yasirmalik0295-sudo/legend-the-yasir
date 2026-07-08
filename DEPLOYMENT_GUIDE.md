# 🚀 LEGEND THE YASIR - Deployment Guide

Complete guide to deploy LEGEND THE YASIR to production.

## Quick Deployment Summary

| Service | Platform | Cost | Setup Time |
|---------|----------|------|-----------|
| Frontend | Vercel | **FREE** | 5 min |
| Backend | Same as Frontend | **FREE** | - |
| Database | Supabase | **FREE (500MB)** | 10 min |
| Auth | Supabase Auth | **FREE** | 5 min |
| Storage | Supabase Storage | **FREE (1GB)** | 5 min |
| Analytics | Google Analytics | **FREE** | 5 min |
| Email | Resend | **FREE (100/day)** | 5 min |
| Domain | Namecheap | **$0.99/yr** | 2 min |
| **TOTAL COST** | | **~$1/year** | ~45 min |

---

## Step-by-Step Deployment

### Phase 1: Preparation (5 minutes)

#### 1.1 Verify Code Quality

```bash
# Run tests and checks
npm run lint              # ESLint
npm exec tsc --noEmit    # TypeScript
npm run build            # Build check
```

#### 1.2 Update Version

```bash
# Update package.json version
npm version patch

# Or manually update version in package.json
# 1.0.0 → 1.0.1
```

#### 1.3 Create Git Tag

```bash
git add .
git commit -m "Release v1.0.1"
git tag -a v1.0.1 -m "Production release"
git push origin main
git push origin v1.0.1
```

---

### Phase 2: Supabase Setup (10 minutes)

#### 2.1 Create Supabase Project

1. Go to [supabase.com](https://supabase.com)
2. Click **"New Project"**
3. Fill in project details:
   - **Name**: legend-yasir-prod
   - **Database Password**: Use 32-character password
   - **Region**: US East (us-east-1) or closest to your users
4. Click **"Create new project"**
5. Wait for initialization (~3 minutes)

#### 2.2 Get Credentials

From Supabase Dashboard:

1. **Settings** → **API**
   - Copy **Project URL** → `NEXT_PUBLIC_SUPABASE_URL`
   - Copy **Anon Public key** → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - Copy **Service Role Secret** → `SUPABASE_SERVICE_ROLE_KEY`

2. **Settings** → **Database**
   - Copy **Connection string** → Use for `DATABASE_URL`

#### 2.3 Push Schema to Supabase

```bash
# Set production database URL
export DATABASE_URL="postgresql://postgres:[PASSWORD]@db.[PROJECT].supabase.co:5432/postgres"

# Push schema
npx drizzle-kit push

# Verify in Supabase Dashboard → SQL Editor
```

#### 2.4 Enable Auth Methods (Optional)

In Supabase Dashboard:
1. Go to **Authentication** → **Providers**
2. Enable:
   - Email/Password: ✅
   - Google OAuth: ✅
   - GitHub OAuth: ✅

#### 2.5 Configure RLS (Row Level Security)

In Supabase Dashboard → **SQL Editor**, enable RLS on tables:

```sql
-- Example for users table
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- Users can only see their own data
CREATE POLICY "Users can see their own data"
  ON users FOR SELECT
  USING (auth.uid()::text = id);
```

---

### Phase 3: Vercel Deployment (10 minutes)

#### 3.1 Push to GitHub

```bash
git push origin main
```

#### 3.2 Connect to Vercel

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click **"Add New"** → **"Project"**
3. Select your GitHub repository
4. Click **"Import"**

#### 3.3 Add Environment Variables

In Vercel:
1. Go to **Settings** → **Environment Variables**
2. Add all variables from `.env.example`:

```
DATABASE_URL=postgresql://postgres:[PASSWORD]@db.[PROJECT].supabase.co:5432/postgres
NEXTAUTH_SECRET=your-32-character-secret
NEXTAUTH_URL=https://yourdomain.vercel.app
NEXT_PUBLIC_SUPABASE_URL=https://[PROJECT].supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ0eXAi...
SUPABASE_SERVICE_ROLE_KEY=eyJ0eXAi...
NEXT_PUBLIC_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX
NODE_ENV=production
```

#### 3.4 Deploy

1. Click **"Deploy"**
2. Wait for build (~5 minutes)
3. View logs in **Deployments**
4. Once complete, visit https://yourdomain.vercel.app

#### 3.5 Verify Deployment

```bash
# Check health endpoint
curl https://yourdomain.vercel.app/api/health

# Should return:
# {"status":"ok","timestamp":"2024-...","service":"LEGEND THE YASIR API","database":"connected"}
```

---

### Phase 4: Domain Setup (10 minutes)

#### 4.1 Register Domain

Options (FREE first year or very cheap):
- **Namecheap**: $0.99 first year, then $8.88/year
- **Google Domains**: $12/year
- **Cloudflare**: $10/year (with free DNS)

1. Register at your chosen registrar
2. Choose domain (e.g., `legendyasir.com`)
3. Complete payment

#### 4.2 Connect Domain to Vercel

**In Vercel Dashboard:**

1. Go to **Settings** → **Domains**
2. Enter your domain (e.g., `legendyasir.com`)
3. Click **"Add"**
4. Vercel shows DNS records:
   - Type: **CNAME**
   - Name: `www`
   - Value: `cname.vercel-dns.com`

**In Domain Registrar:**

1. Find **DNS Settings**
2. Add Vercel's CNAME record for `www`:
   ```
   www CNAME cname.vercel-dns.com
   ```

3. (Optional) Add root domain A record:
   ```
   @ A 76.76.19.21
   ```

#### 4.3 Wait for DNS Propagation

```bash
# Check DNS resolution (may take 24-48 hours)
nslookup www.legendyasir.com

# Should resolve to Vercel
```

---

### Phase 5: Analytics Setup (5 minutes)

#### 5.1 Create Google Analytics Account

1. Go to [analytics.google.com](https://analytics.google.com)
2. Click **"Start measuring"**
3. Create account:
   - **Account name**: LEGEND THE YASIR
   - **Website name**: Your website
   - **Website URL**: https://yourdomain.com
   - **Industry**: Technology / SaaS
   - **Timezone**: Your timezone

#### 5.2 Create Web Data Stream

1. After account creation, go to **Data Streams**
2. Add new stream:
   - **Website URL**: https://yourdomain.com
   - **Stream name**: Web
3. Copy **Measurement ID** (G-XXXXXXXXXX)

#### 5.3 Add to Environment Variables

In Vercel:
1. **Settings** → **Environment Variables**
2. Add: `NEXT_PUBLIC_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX`
3. Redeploy (click **Redeploy** on latest deployment)

#### 5.4 Verify Tracking

1. Visit your website
2. Go to Google Analytics Dashboard
3. Go to **Realtime** → **Overview**
4. You should see your visit within seconds

---

### Phase 6: Security & Monitoring (10 minutes)

#### 6.1 Enable HTTPS/SSL

**Automatic with Vercel:**
- SSL is automatically enabled
- Certificate is auto-renewed

**Verify:**
```bash
curl -I https://yourdomain.com
# Should show: SSL connection established
```

#### 6.2 Set Security Headers

In Vercel, go to **Settings** → **Edge Config** (if available) or create `next.config.ts`:

```typescript
/** @type {import('next').NextConfig} */
const nextConfig = {
  headers: async () => {
    return [
      {
        source: '/(.*)',
        headers: [
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN',
          },
          {
            key: 'X-XSS-Protection',
            value: '1; mode=block',
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
          {
            key: 'Permissions-Policy',
            value: 'camera=(), microphone=(), geolocation=()',
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

#### 6.3 Enable Monitoring

1. Install Vercel Analytics:
```bash
npm install @vercel/analytics
```

2. Add to `src/app/layout.tsx`:
```typescript
import { Analytics } from "@vercel/analytics/react";

export default function RootLayout({...}) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

#### 6.4 Set Up Error Tracking

1. Create free account at [Sentry.io](https://sentry.io)
2. Create project (Next.js)
3. Get DSN
4. Add to `.env`:
```
NEXT_PUBLIC_SENTRY_DSN=your-dsn
```

---

### Phase 7: Email Setup (5 minutes, Optional)

#### 7.1 Create Resend Account

1. Go to [resend.com](https://resend.com)
2. Sign up (FREE tier: 100 emails/day)
3. Create API key
4. Verify domain (add DNS record)

#### 7.2 Add to Environment Variables

```env
RESEND_API_KEY=re_your_api_key_here
```

#### 7.3 Create Email Component

```typescript
// src/lib/email.ts
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

export async function sendEmail(to: string, subject: string, html: string) {
  return await resend.emails.send({
    from: 'noreply@legendyasir.com',
    to,
    subject,
    html,
  });
}
```

---

## Post-Deployment Checklist

### Functionality
- [ ] Homepage loads correctly
- [ ] Authentication works (signup, login)
- [ ] Dashboard is accessible
- [ ] API endpoints respond correctly
- [ ] Database queries work
- [ ] Error handling displays properly

### Performance
- [ ] Page load time < 3 seconds
- [ ] Images optimized
- [ ] No console errors
- [ ] Mobile responsive

### SEO
- [ ] Meta tags correct
- [ ] Open Graph tags working
- [ ] Sitemap.xml accessible
- [ ] robots.txt correct
- [ ] Canonical tags present

### Security
- [ ] HTTPS working
- [ ] No sensitive data in client code
- [ ] API auth working
- [ ] CORS properly configured
- [ ] Rate limiting active

### Analytics
- [ ] Google Analytics tracking
- [ ] Events firing correctly
- [ ] Realtime data showing
- [ ] All pages tracked

### Monitoring
- [ ] Error tracking configured
- [ ] Performance monitoring active
- [ ] Alerts set up
- [ ] Uptime monitoring enabled

---

## Deployment Troubleshooting

### Build Fails

**Check:**
```bash
# Local build
npm run build

# View logs
npm run build -- --debug

# Check for missing env vars
echo $DATABASE_URL
echo $NEXTAUTH_SECRET
```

### Performance Issues

```bash
# Analyze bundle
npm run build -- --analyze

# Check API response times
curl -w "@curl-format.txt" https://yourdomain.com/api/health
```

### Database Connection Error

```bash
# Test connection string
psql $DATABASE_URL -c "SELECT version();"

# Verify Supabase network access
# Supabase Dashboard → Settings → Network → Add your IP
```

### High Costs

**Ensure using FREE tiers:**
- Vercel: Free tier (12 serverless function hours/month)
- Supabase: Free tier (500MB database)
- Domain: Use free subdomain or cheap domain
- Analytics: Google Analytics (free)

---

## Scaling Strategy

When you outgrow free tier:

### Database
- **Supabase Pro**: $25/month (100GB)
- **AWS RDS**: ~$20/month (1GB)

### Hosting
- **Vercel Pro**: $20/month (100GB, priority support)
- **Railway**: Pay-as-you-go (similar to AWS)

### Email
- **SendGrid**: $20/month (100k emails)
- **Mailgun**: $20/month (50k emails)

### Video Processing
- **Replicate**: $0.000350 per second of API usage
- **AWS Lambda**: $0.20 per 1M requests

---

## Update & Maintenance

### Weekly
- [ ] Monitor error logs
- [ ] Check analytics
- [ ] Review user feedback

### Monthly
- [ ] Update dependencies: `npm update`
- [ ] Security audit: `npm audit`
- [ ] Database backup (Supabase auto-backups)

### Quarterly
- [ ] Major version updates
- [ ] Performance optimization
- [ ] Security review

---

## Disaster Recovery

### Backup Strategy

**Supabase (Automatic):**
- Backups every 24 hours
- Retained for 30 days
- Automatic replication

**Manual Backup:**
```bash
# Export database
pg_dump $DATABASE_URL > backup.sql

# Import if needed
psql $DATABASE_URL < backup.sql
```

### Rollback

**If deployment breaks:**
```bash
# Go to Vercel Dashboard → Deployments
# Click on previous working deployment
# Click "Redeploy"
```

---

## Monitoring & Alerts

### Set Up Uptime Monitoring

**Free options:**
- [Uptime Robot](https://uptimerobot.com) - Monitor every 5 minutes
- [Statuspages](https://www.statuspage.io/) - Create status page

### Get Alerts

1. Go to [UptimeRobot](https://uptimerobot.com)
2. Create monitor for `https://yourdomain.com/api/health`
3. Set notification to email
4. Alert if down > 5 minutes

---

## Launch Checklist

- [ ] All functionality tested locally
- [ ] All tests passing
- [ ] Build succeeds
- [ ] Environment variables set
- [ ] Database schema applied
- [ ] Domain configured
- [ ] SSL certificate installed
- [ ] Analytics tracking works
- [ ] Error tracking enabled
- [ ] Backup strategy in place
- [ ] Monitoring configured
- [ ] Team notified
- [ ] Documentation updated

---

**Deployment Complete! 🎉**

Your LEGEND THE YASIR is now live in production!

For issues, check [troubleshooting](#troubleshooting) or contact support.
