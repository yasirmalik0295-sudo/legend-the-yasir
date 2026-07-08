# 🔐 LEGEND THE YASIR - Security Checklist

Production-ready security configuration for LEGEND THE YASIR.

## Pre-Launch Security

### Authentication & Authorization

- [ ] Password hashing: bcrypt with salt rounds 12
- [ ] JWT token expiration: 24 hours
- [ ] Refresh token rotation implemented
- [ ] Session timeout: 30 minutes of inactivity
- [ ] Two-factor authentication: Optional setup
- [ ] OAuth providers verified (Google, GitHub)
- [ ] Rate limiting on login: 5 attempts/5 minutes
- [ ] Email verification required for signup
- [ ] Password requirements enforced:
  - [ ] Minimum 8 characters
  - [ ] At least one uppercase letter
  - [ ] At least one number
  - [ ] At least one special character

### Data Protection

- [ ] HTTPS/TLS 1.2+ enforced
- [ ] SSL certificate auto-renewal enabled
- [ ] Database encryption at rest enabled
- [ ] Database encryption in transit (SSL)
- [ ] Sensitive data not in logs
- [ ] Credit cards: PCI DSS compliant (or use Stripe)
- [ ] PII: Encrypted in database
- [ ] API keys: Not committed to repository
- [ ] Secrets: Only in environment variables
- [ ] Database backups: Encrypted

### API Security

- [ ] Rate limiting: 100 requests/minute per IP
- [ ] Request validation: All inputs validated
- [ ] SQL injection: Parameterized queries (Drizzle ORM)
- [ ] XSS protection: React defaults + sanitization
- [ ] CSRF tokens: Implemented on forms
- [ ] CORS: Restrictive whitelist only
- [ ] API versioning: /api/v1/...
- [ ] Error messages: No sensitive information
- [ ] Request logging: Audit trail maintained
- [ ] Deprecated endpoints: Properly removed

### Code Quality

- [ ] ESLint: All rules passing
- [ ] TypeScript: `--noImplicitAny` enabled
- [ ] Dependencies: No critical vulnerabilities
  ```bash
  npm audit
  ```
- [ ] Security headers: Implemented
  ```
  X-Content-Type-Options: nosniff
  X-Frame-Options: SAMEORIGIN
  X-XSS-Protection: 1; mode=block
  Strict-Transport-Security: max-age=31536000
  ```
- [ ] Secrets detection: No secrets in code
  ```bash
  npm install -D @secretlint/secretlint
  secretlint '**/*.{js,ts}'
  ```

### Infrastructure Security

- [ ] Firewall: Only ports 80/443 open
- [ ] DDoS protection: Cloudflare Free or Vercel
- [ ] Database: Private network only
- [ ] Database access: IP whitelisting
- [ ] Admin panels: Password protected
- [ ] Monitoring: Error tracking enabled
- [ ] Logging: Centralized logging
- [ ] Backups: Automated, encrypted, tested
- [ ] Disaster recovery: Plan documented

### Third-Party Services

- [ ] Supabase: Security best practices followed
- [ ] Vercel: Default secure settings used
- [ ] Google Analytics: No PII tracked
- [ ] Resend: Email domain verified
- [ ] All services: Using HTTPS only
- [ ] OAuth scopes: Minimal permissions requested

---

## Runtime Security

### Application Security Headers

Add to `next.config.ts`:

```typescript
export default {
  headers: async () => {
    return [
      {
        source: '/(.*)',
        headers: [
          // Prevent content type sniffing
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          
          // Prevent clickjacking
          { key: 'X-Frame-Options', value: 'SAMEORIGIN' },
          
          // XSS Protection
          { key: 'X-XSS-Protection', value: '1; mode=block' },
          
          // Content Security Policy
          {
            key: 'Content-Security-Policy',
            value: "default-src 'self'; script-src 'self' 'unsafe-inline' *.google-analytics.com",
          },
          
          // HSTS
          {
            key: 'Strict-Transport-Security',
            value: 'max-age=31536000; includeSubDomains; preload',
          },
          
          // Referrer Policy
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
          
          // Permissions Policy
          {
            key: 'Permissions-Policy',
            value: 'camera=(), microphone=(), geolocation=()',
          },
        ],
      },
    ];
  },
};
```

### Environment Variables Audit

Verify no secrets leaked:

```bash
# Check git history for secrets
git log --oneline --grep="secret\|password\|key" || echo "Clean"

# Scan current code
secretlint '**/*.{js,ts,json,md}'

# Check .env files
ls -la | grep ".env"  # Should only see .env.example

# Verify .gitignore
cat .gitignore | grep ".env"
```

### Dependency Security

```bash
# Audit dependencies
npm audit

# Fix vulnerabilities
npm audit fix

# Check for outdated packages
npm outdated

# Review dependency licenses
npm ls --depth=0

# Verify no typosquatting
npm search my-package --json | grep "_id"
```

---

## Database Security

### SQL Injection Prevention

✅ **Using Drizzle ORM** (parameterized queries):

```typescript
// SAFE - Parameterized
const user = await db.select().from(users).where(eq(users.id, userId));

// NEVER DO THIS - String interpolation
// const user = db.query(`SELECT * FROM users WHERE id = ${userId}`);
```

### Row Level Security (RLS)

Enable in Supabase:

```sql
-- Enable RLS on all tables
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE teams ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;

-- Users can only see own data
CREATE POLICY "Users view own data"
  ON users FOR SELECT
  USING (auth.uid()::text = id);

-- Users can only update own data
CREATE POLICY "Users update own data"
  ON users FOR UPDATE
  USING (auth.uid()::text = id)
  WITH CHECK (auth.uid()::text = id);

-- Team owners can manage teams
CREATE POLICY "Team owners manage teams"
  ON teams FOR ALL
  USING (auth.uid()::text = owner_id);
```

### Database Access

- [ ] Connection string in environment variables
- [ ] Never commit database URL
- [ ] Use read-only user for some operations
- [ ] Database user has minimal required permissions
- [ ] SSH tunneling for production access
- [ ] VPN required for admin access

---

## API Security

### Input Validation

```typescript
// Example validation schema using Zod
import { z } from 'zod';

const createProjectSchema = z.object({
  name: z.string().min(1).max(255),
  description: z.string().max(1000).optional(),
  category: z.enum(['gaming', 'education', 'finance', 'entertainment']),
});

// Validate input
const validData = createProjectSchema.parse(req.body);
```

### Rate Limiting

```typescript
// Example using next-rate-limit
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '1 h'),
});

export async function POST(req: NextRequest) {
  const { success } = await ratelimit.limit('user-' + userId);
  
  if (!success) {
    return new Response('Too many requests', { status: 429 });
  }
  
  // Process request
}
```

### API Logging

```typescript
// Log all API calls for audit trail
export async function logApiCall(
  method: string,
  path: string,
  userId: string,
  statusCode: number,
  details?: Record<string, any>
) {
  console.log(JSON.stringify({
    timestamp: new Date().toISOString(),
    method,
    path,
    userId,
    statusCode,
    details,
  }));
}
```

---

## Client-Side Security

### XSS Prevention

✅ **React defaults protect against XSS**

```typescript
// SAFE - React escapes by default
<div>{userInput}</div>

// DANGEROUS - Don't use dangerouslySetInnerHTML
<div dangerouslySetInnerHTML={{ __html: userInput }} />

// If needed, sanitize first
import DOMPurify from 'isomorphic-dompurify';
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userInput) }} />
```

### CSRF Protection

```typescript
// Implemented by NextAuth automatically
// For custom forms, include CSRF token

import { getCsrfToken } from 'next-auth/react';

export default async function MyForm() {
  const csrfToken = await getCsrfToken();
  
  return (
    <form method="POST" action="/api/custom-endpoint">
      <input name="csrfToken" type="hidden" value={csrfToken} />
      {/* form fields */}
    </form>
  );
}
```

### Secure Cookies

```typescript
// In next.config.ts
export default {
  experimental: {
    isrMemoryCacheSize: 52 * 1024 * 1024,
  },
  headers: async () => [
    {
      source: '/(.*)',
      headers: [
        {
          key: 'Set-Cookie',
          value: 'secure; httponly; samesite=strict',
        },
      ],
    },
  ],
};
```

---

## Monitoring & Logging

### Error Tracking

Setup Sentry (free tier):

```typescript
// src/instrumentation.ts
import * as Sentry from '@sentry/nextjs';

export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    await Sentry.init({
      dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
      tracesSampleRate: 1,
      debug: true,
    });
  }
}
```

### Performance Monitoring

```typescript
// Monitor API response times
import { performance } from 'perf_hooks';

export async function GET(req: NextRequest) {
  const start = performance.now();
  
  try {
    const result = await heavyOperation();
    const duration = performance.now() - start;
    
    console.log(`API call took ${duration}ms`);
    
    return NextResponse.json(result);
  } catch (error) {
    console.error('Error:', error);
    return NextResponse.json({ error }, { status: 500 });
  }
}
```

### Audit Logging

```typescript
// Log all important actions
export async function logAuditEvent(
  userId: string,
  action: string,
  resourceType: string,
  resourceId: string,
  result: 'success' | 'failure',
  reason?: string
) {
  await db.insert(auditLogs).values({
    userId,
    action,
    resourceType,
    resourceId,
    result,
    reason,
    timestamp: new Date(),
    ipAddress: req.ip,
    userAgent: req.headers['user-agent'],
  });
}
```

---

## Incident Response

### Security Incident Procedure

1. **Detect**: Monitor logs and alerts
2. **Assess**: Evaluate severity
3. **Contain**: Limit damage immediately
4. **Eradicate**: Remove the threat
5. **Recover**: Restore normal operations
6. **Learn**: Post-mortem analysis

### Emergency Contacts

```
Security Team Lead: security@legendyasir.com
On-Call Engineer: [phone number]
CEO: [email]
```

### Escalation Path

```
Level 1: Alerts → Logs → Investigation
Level 2: Security Team Lead → Engineering Team
Level 3: CEO → Legal → Customers
```

---

## Compliance

### GDPR Compliance

- [ ] Privacy Policy published
- [ ] Terms of Service published
- [ ] Consent for data collection
- [ ] Right to be forgotten implemented
- [ ] Data portability enabled
- [ ] DPA signed with Supabase
- [ ] Data retention policy set

### Privacy Policy Template

```markdown
# Privacy Policy

1. What data we collect
   - Account information
   - Usage analytics
   - Error logs

2. How we use data
   - Improve service
   - Provide support
   - Security

3. Data retention
   - User data: Until account deletion
   - Logs: 30 days
   - Backups: 30 days

4. Third parties
   - Supabase: Database hosting
   - Vercel: Application hosting
   - Google Analytics: Analytics
```

---

## Security Testing

### Before Each Deploy

```bash
# 1. Dependency audit
npm audit

# 2. Secrets scan
secretlint '**/*.{js,ts,json}'

# 3. Type checking
npm exec tsc -- --noEmit

# 4. Linting
npm run lint

# 5. Build
npm run build

# 6. Manual security review
# - Check all environment variables used
# - Verify no hardcoded secrets
# - Review new API endpoints
# - Check third-party integrations
```

### Regular Security Audits

```bash
# Weekly
npm audit fix
npm outdated

# Monthly
# - Review user access logs
# - Check for failed login attempts
# - Verify backup integrity

# Quarterly
# - Security code review
# - Penetration testing (hire third party)
# - Compliance audit
```

---

## Security Best Practices

### DO

- ✅ Use environment variables for secrets
- ✅ Enable HTTPS everywhere
- ✅ Validate all inputs
- ✅ Log important events
- ✅ Keep dependencies updated
- ✅ Use strong passwords
- ✅ Enable 2FA
- ✅ Regular backups
- ✅ Monitor systems
- ✅ Document procedures

### DON'T

- ❌ Commit secrets to git
- ❌ Use HTTP in production
- ❌ Trust user input
- ❌ Log sensitive data
- ❌ Use old dependencies
- ❌ Weak passwords
- ❌ Disable security headers
- ❌ Manual backups only
- ❌ Ignore warnings
- ❌ Undocumented changes

---

## Security Resources

- [OWASP Top 10](https://owasp.org/Top10/) - Common vulnerabilities
- [OWASP Cheat Sheet](https://cheatsheetseries.owasp.org/) - Security practices
- [npm Security](https://docs.npmjs.com/cli/v7/using-npm/security) - Dependency security
- [Vercel Security](https://vercel.com/docs/concepts/analytics/security) - Platform security
- [Supabase Security](https://supabase.com/docs/guides/security) - Database security

---

**Security is ongoing. Review this checklist monthly!**
