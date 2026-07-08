# 🔧 LEGEND THE YASIR - Commands Reference

Copy-paste ready commands for all common tasks.

---

## 📦 Installation & Setup

### Install Dependencies
```bash
npm install
```

### Setup Environment
```bash
cp .env.example .env.local
# Edit .env.local with your values
```

### Database Setup

**Start Docker (Recommended)**
```bash
docker-compose up -d
docker-compose ps  # Verify running
```

**Apply Schema**
```bash
npx drizzle-kit push
```

**Open Drizzle Studio**
```bash
npx drizzle-kit studio
```

---

## 🚀 Development

### Start Dev Server
```bash
npm run dev
```

Visit: `http://localhost:3000`

### Run in Different Port
```bash
PORT=3001 npm run dev
```

### Build for Production
```bash
npm run build
```

### Start Production Server
```bash
npm start
```

### Type Check
```bash
npm exec tsc -- --noEmit
```

### Lint Code
```bash
npm run lint
```

### Generate Types
```bash
npx next typegen
```

---

## 🗄️ Database Commands

### Apply Migrations
```bash
npx drizzle-kit push
```

### Generate Migration Files
```bash
npx drizzle-kit generate
```

### Introspect Database
```bash
npx drizzle-kit introspect
```

### Open SQL Editor
```bash
npx drizzle-kit studio
```

### Drop All Tables (Use with Caution!)
```bash
npx drizzle-kit drop
```

### Database Backup
```bash
pg_dump $DATABASE_URL | gzip > backup-$(date +%Y%m%d).sql.gz
```

### Restore Database
```bash
gunzip -c backup-$(date +%Y%m%d).sql.gz | psql $DATABASE_URL
```

### Connect to Database
```bash
psql $DATABASE_URL
```

### Check Database Size
```bash
psql $DATABASE_URL -c "SELECT pg_size_pretty(pg_database_size('legend_db'));"
```

### List All Tables
```bash
psql $DATABASE_URL -c "\dt"
```

### Vacuum Database
```bash
psql $DATABASE_URL -c "VACUUM ANALYZE;"
```

---

## 🐳 Docker Commands

### Start All Services
```bash
docker-compose up -d
```

### Stop All Services
```bash
docker-compose down
```

### View Logs
```bash
docker-compose logs app        # App logs
docker-compose logs postgres   # Database logs
docker-compose logs -f         # Follow all logs
```

### Rebuild Images
```bash
docker-compose build --no-cache
```

### Clean Up
```bash
docker-compose down -v         # Remove volumes too
docker system prune            # Clean all unused
```

### SSH into Container
```bash
docker-compose exec app bash
docker-compose exec postgres bash
```

---

## 📚 Git Commands

### Initial Setup
```bash
git init
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

### Add Remote
```bash
git remote add origin https://github.com/yourusername/legend-yasir.git
```

### First Push
```bash
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

### Ongoing Updates
```bash
git add .
git commit -m "feat: Add feature"
git push
```

### Create Tag
```bash
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0
```

### View Commits
```bash
git log --oneline -10
```

### View Branches
```bash
git branch -a
```

### Switch Branch
```bash
git checkout -b feature/new-feature
```

### Stash Changes
```bash
git stash
git stash pop
```

---

## 📦 Dependency Management

### Check for Updates
```bash
npm outdated
```

### Update Dependencies
```bash
npm update
```

### Update Specific Package
```bash
npm install package-name@latest
```

### Install New Package
```bash
npm install package-name
```

### Install as Dev Dependency
```bash
npm install -D package-name
```

### Remove Package
```bash
npm uninstall package-name
```

### Audit for Vulnerabilities
```bash
npm audit
npm audit fix
npm audit fix --force  # Force update
```

### Clean Cache
```bash
npm cache clean --force
```

### Rebuild node_modules
```bash
rm -rf node_modules package-lock.json
npm install
```

---

## 🔒 Security

### Scan for Secrets in Code
```bash
npm install -g @secretlint/secretlint
secretlint '**/*.{js,ts,json}'
```

### Check Commit History for Secrets
```bash
git log --oneline | xargs -I {} git diff-tree --no-commit-id -r {}
```

### Generate Secure Secret
```bash
openssl rand -base64 32

# Or with Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

---

## 📝 Environment Variables

### Show Environment Variables
```bash
echo $DATABASE_URL
echo $NEXTAUTH_SECRET
```

### Set Environment Variable (Temporary)
```bash
export DATABASE_URL="postgresql://..."
export NEXTAUTH_SECRET="..."
```

### Verify All Required Variables
```bash
echo "DATABASE_URL: $DATABASE_URL"
echo "NEXTAUTH_SECRET: $NEXTAUTH_SECRET"
echo "NEXTAUTH_URL: $NEXTAUTH_URL"
echo "NEXT_PUBLIC_SUPABASE_URL: $NEXT_PUBLIC_SUPABASE_URL"
```

---

## 🌐 Deployment

### Deploy to Vercel
```bash
npm install -g vercel
vercel
```

### Deploy to Production
```bash
vercel --prod
```

### View Deployment
```bash
vercel list
```

### Redeploy Specific Version
```bash
vercel deploy --archive=tgz
```

---

## 📊 Performance Testing

### Lighthouse
```bash
npm install -g lighthouse
lighthouse https://yourdomain.com --view
```

### Bundle Analysis
```bash
npm run build -- --analyze
```

### Check Page Load Time
```bash
curl -w "@curl-format.txt" -o /dev/null -s https://yourdomain.com
```

**curl-format.txt:**
```
    time_namelookup:  %{time_namelookup}
       time_connect:  %{time_connect}
    time_appconnect:  %{time_appconnect}
   time_pretransfer:  %{time_pretransfer}
      time_redirect:  %{time_redirect}
 time_starttransfer:  %{time_starttransfer}
                     ----------
         time_total:  %{time_total}
```

---

## 🔍 API Testing

### Test Health Endpoint
```bash
curl http://localhost:3000/api/health
```

### Test GET Request
```bash
curl -H "Content-Type: application/json" \
     -H "x-user-id: user-123" \
     http://localhost:3000/api/users/profile
```

### Test POST Request
```bash
curl -X POST http://localhost:3000/api/auth/register \
     -H "Content-Type: application/json" \
     -d '{
       "name": "John Doe",
       "email": "john@example.com",
       "password": "SecurePassword123!"
     }'
```

### Test with Headers
```bash
curl -X GET http://localhost:3000/api/users/profile \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer your-token" \
     -H "x-user-id: user-123"
```

### Using HTTPie (Better than curl)
```bash
# Install
npm install -g httpie

# GET
http GET http://localhost:3000/api/health

# POST
http POST http://localhost:3000/api/auth/register \
  name="John" email="john@example.com"

# With headers
http GET http://localhost:3000/api/users/profile \
  Authorization:"Bearer token" x-user-id:"user-123"
```

---

## 📈 Monitoring

### Check Vercel Status
```bash
vercel whoami
vercel projects
```

### Check Supabase
```bash
# Via CLI
supabase projects list
supabase db push
supabase db pull
```

### Check Database Connection
```bash
psql $DATABASE_URL -c "SELECT version();"
```

### Monitor Logs
```bash
# Vercel
vercel logs --prod

# Local
npm run dev 2>&1 | tee app.log
```

---

## 🧹 Cleanup

### Clear Next.js Cache
```bash
rm -rf .next
```

### Clear Node Cache
```bash
npm cache clean --force
```

### Remove Docker Containers
```bash
docker-compose down
docker container prune
```

### Remove Unused Dependencies
```bash
npm prune
```

### Cleanup Git History
```bash
git reflog expire --expire=now --all
git gc --prune=now --aggressive
```

---

## 🔧 Troubleshooting Commands

### Check Port Usage
```bash
# macOS/Linux
lsof -i :3000

# Windows
netstat -ano | findstr :3000
```

### Kill Process on Port
```bash
# macOS/Linux
kill -9 [PID]

# Windows
taskkill /PID [PID] /F
```

### Check Node Version
```bash
node --version
npm --version
```

### Check Database Version
```bash
psql --version
```

### Verify Environment Setup
```bash
node -v
npm -v
docker -v
git -v
```

### Test Database Connection
```bash
psql -U postgres -h localhost -d legend_db -c "SELECT 1;"
```

### Check Disk Space
```bash
df -h
```

### Check Memory Usage
```bash
free -h  # Linux
memory_pressure  # macOS
```

---

## 📋 Useful Aliases

Add to `~/.bashrc` or `~/.zshrc`:

```bash
# Legend Commands
alias legend-dev="npm run dev"
alias legend-build="npm run build"
alias legend-lint="npm run lint"
alias legend-db="npx drizzle-kit studio"
alias legend-docker="docker-compose up -d"
alias legend-docker-down="docker-compose down"
alias legend-health="curl http://localhost:3000/api/health"

# Git Shortcuts
alias g="git"
alias ga="git add"
alias gc="git commit -m"
alias gp="git push"
alias gl="git log --oneline -10"

# Docker Shortcuts
alias dc="docker-compose"
alias dcup="docker-compose up -d"
alias dcdown="docker-compose down"
alias dclogs="docker-compose logs -f"
```

Usage:
```bash
legend-dev          # Start development
legend-build        # Production build
legend-health       # Check API health
```

---

## 🚨 Emergency Commands

### Rollback Deployment (Vercel)
```bash
# Go to Vercel Dashboard → Deployments
# Click on previous deployment
# Click "Redeploy"

# Or via CLI
vercel rollback
```

### Emergency Backup
```bash
pg_dump $DATABASE_URL > emergency-backup-$(date +%Y%m%d-%H%M%S).sql
```

### Restart Everything
```bash
# Stop all services
docker-compose down

# Clear cache
rm -rf .next node_modules package-lock.json

# Reinstall
npm install

# Restart
docker-compose up -d
npm run dev
```

### Hard Reset (Last Resort!)
```bash
# Git clean
git clean -fd
git reset --hard HEAD

# NPM clean
rm -rf node_modules package-lock.json
npm install

# Docker clean
docker-compose down -v
docker system prune -a

# Restart
docker-compose up -d
npm run dev
```

---

## 📞 Get Help

### Check Log Files
```bash
# Next.js build logs
npm run build 2>&1 | tee build.log

# Development server logs
npm run dev 2>&1 | tee dev.log

# Docker logs
docker-compose logs postgres > db.log
docker-compose logs app > app.log
```

### Search for Error
```bash
# In git history
git log --all --oneline | grep "error\|bug\|fix"

# In code
grep -r "TODO" src/
grep -r "FIXME" src/
```

### Documentation
```bash
# Open README
cat README.md

# Open guides
cat SETUP_GUIDE.md
cat DEPLOYMENT_GUIDE.md
cat SECURITY_CHECKLIST.md
```

---

## 💡 Pro Tips

### One-liner: Full Setup
```bash
git clone https://github.com/yourusername/legend-yasir.git && \
cd legend-yasir && \
npm install && \
cp .env.example .env.local && \
docker-compose up -d && \
npx drizzle-kit push && \
npm run dev
```

### One-liner: Full Deploy
```bash
npm run build && git add . && git commit -m "Build" && \
git push && vercel --prod
```

### Monitor Everything
```bash
watch -n 1 'curl -s http://localhost:3000/api/health | jq'
```

### Create Release
```bash
npm version patch && git push origin main && git push origin --tags && \
vercel --prod
```

---

**Happy Coding! 🚀**

Bookmark this page for quick reference!
