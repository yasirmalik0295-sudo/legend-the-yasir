# LEGEND THE YASIR

**The World's Best FREE AI Operating System for YouTube Creators**

> Create Smarter. Grow Faster. Dominate YouTube with AI.

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=flat-square&logo=next.js)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-blue?style=flat-square&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4.1-38B2AC?style=flat-square&logo=tailwind-css)](https://tailwindcss.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat-square&logo=postgresql)](https://www.postgresql.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

## 🚀 Features

### AI-Powered Content Generation
- ✅ **Script Generator** - Generate engaging scripts for any video type
- ✅ **Hook Creator** - Create attention-grabbing opening hooks
- ✅ **Title Generator** - Generate CTR-optimized titles
- ✅ **Description Generator** - SEO-friendly descriptions
- ✅ **Tags Generator** - Relevant and trending tags
- ✅ **Thumbnail Prompt Generator** - AI prompts for thumbnails

### Content Research & Analysis
- ✅ **Trend Predictor** - Discover viral topics before they trend
- ✅ **Competitor Analysis** - Deep dive into competitor strategies
- ✅ **Keyword Research** - Find high-potential keywords
- ✅ **Viral Opportunity Score** - Predict viral probability

### Project Management
- ✅ **Multi-Channel Management** - Manage multiple YouTube channels
- ✅ **Content Calendar** - Plan your uploads
- ✅ **Team Collaboration** - Invite team members with role-based permissions
- ✅ **Activity History** - Track all AI operations

### Advanced Analytics
- ✅ **Real-time Dashboard** - Monitor channel performance
- ✅ **Detailed Metrics** - Views, engagement, subscribers
- ✅ **Content Performance** - Track which videos perform best
- ✅ **Trend Analysis** - Identify growth opportunities

### Team Features
- ✅ **Role-Based Access** - Owner, Admin, Editor, Viewer
- ✅ **Workspace Sharing** - Collaborate with team members
- ✅ **Activity Tracking** - See who did what and when
- ✅ **Permission Management** - Control access to features

## 🛠️ Tech Stack

### Frontend
- **Next.js 15** - React framework
- **React 19** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS
- **Shadcn UI** - High-quality components
- **Framer Motion** - Smooth animations

### Backend
- **Next.js API Routes** - Serverless functions
- **Drizzle ORM** - Type-safe database access
- **PostgreSQL** - Relational database
- **Node.js** - Runtime

### Infrastructure (FREE TIER)
- **Frontend** - Vercel (Free)
- **Database** - Supabase PostgreSQL (Free: 500MB)
- **Auth** - Supabase Auth (Free)
- **Storage** - Supabase Storage (Free: 1GB)
- **Email** - Resend (Free: 100 emails/day)
- **Analytics** - Google Analytics (Free)
- **Session Replay** - Microsoft Clarity (Free)

## 📋 Requirements

- **Node.js** 20+
- **npm** or **yarn**
- **Git**
- **Docker** (optional, for local development)
- **PostgreSQL** 16+ (or use Supabase)

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/legend-yasir.git
cd legend-yasir
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Environment Variables

```bash
cp .env.example .env.local
```

Edit `.env.local` with your configuration:

```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/legend_db
NEXTAUTH_SECRET=your-secret-key-min-32-characters-long
NEXTAUTH_URL=http://localhost:3000
```

### 4. Set Up Database

**Option A: Using Docker (Recommended)**

```bash
docker-compose up -d
```

**Option B: Using Local PostgreSQL**

```bash
# Create database
createdb legend_db

# Run migrations
npx drizzle-kit push
```

### 5. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📚 Project Structure

```
legend-yasir/
├── src/
│   ├── app/
│   │   ├── api/              # API routes
│   │   ├── auth/             # Authentication pages
│   │   ├── dashboard/        # Dashboard pages
│   │   ├── layout.tsx        # Root layout
│   │   ├── page.tsx          # Landing page
│   │   └── globals.css       # Global styles
│   ├── components/
│   │   ├── ui/               # Reusable components
│   │   ├── analytics/        # Analytics integrations
│   │   ├── landing/          # Landing page components
│   │   └── dashboard/        # Dashboard components
│   ├── db/
│   │   ├── schema.ts         # Database schema
│   │   └── index.ts          # Database client
│   ├── lib/
│   │   ├── cn.ts             # Utility functions
│   │   └── supabase.ts       # Supabase client
│   ├── hooks/                # Custom React hooks
│   └── utils/                # Utility functions
├── public/
│   ├── robots.txt            # SEO robots file
│   └── sitemap.xml           # SEO sitemap
├── .github/
│   └── workflows/
│       └── deploy.yml        # GitHub Actions CI/CD
├── docker-compose.yml        # Docker compose config
├── Dockerfile                # Docker configuration
├── tsconfig.json             # TypeScript config
├── tailwind.config.ts        # Tailwind config
├── next.config.ts            # Next.js config
├── drizzle.config.json       # Drizzle ORM config
├── .env.example              # Environment variables template
└── README.md                 # This file
```

## 🔧 Available Commands

```bash
# Development
npm run dev              # Start development server

# Production
npm run build            # Build for production
npm start                # Start production server

# Database
npx drizzle-kit push     # Apply schema changes
npx drizzle-kit generate # Generate migrations
npx drizzle-kit studio   # Open Drizzle Studio

# Code Quality
npm run lint             # Run ESLint
npm exec tsc --noEmit    # Type check
npm run typecheck        # Full type check with Next.js

# Docker
docker-compose up        # Start Docker containers
docker-compose down      # Stop Docker containers
```

## 🌐 Deployment

### Deploy to Vercel (Recommended)

```bash
npm install -g vercel
vercel
```

### Deploy to Railway

```bash
npm install -g @railway/cli
railway login
railway up
```

### Deploy to Render

1. Connect your GitHub repository
2. Create new Web Service
3. Set environment variables
4. Deploy

## 🔐 Security

- JWT authentication
- Rate limiting on API endpoints
- SQL injection protection via Drizzle ORM
- XSS protection with React/Next.js defaults
- CSRF protection via SameSite cookies
- Input validation on all endpoints
- Environment variable secrets

## 📊 Database Schema

Key tables:
- `users` - User accounts
- `teams` - Team workspaces
- `team_members` - Team membership
- `projects` - YouTube channel projects
- `channels` - YouTube channels
- `videos` - Video data
- `scripts` - Generated scripts
- `ideas` - Video ideas
- `hooks` - Generated hooks
- `titles` - Generated titles
- `analytics` - Channel analytics
- `history` - User action history

## 🎯 Roadmap

- [ ] Voice-over generation (ElevenLabs integration)
- [ ] Thumbnail generation (Replicate integration)
- [ ] YouTube API integration
- [ ] Advanced competitor analysis
- [ ] Email notifications
- [ ] Mobile app (React Native)
- [ ] Community features
- [ ] Premium paid plans

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- 📧 Email: support@legendyasir.com
- 💬 Discord: [Join our server](https://discord.gg/legendyasir)
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/legend-yasir/issues)
- 📖 Documentation: [Docs](https://docs.legendyasir.com)

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org) - React framework
- [Tailwind CSS](https://tailwindcss.com) - CSS framework
- [Shadcn UI](https://ui.shadcn.com) - Component library
- [Supabase](https://supabase.com) - Backend as a service
- [Drizzle ORM](https://orm.drizzle.team) - Database ORM

## 📈 Status

- ✅ Development: Active
- ✅ Database: Configured
- ✅ API: Implemented
- ✅ Frontend: In Progress
- ⏳ Testing: Pending
- ⏳ Deployment: Ready

---

**Built with ❤️ for YouTube Creators**

Join thousands of creators using LEGEND THE YASIR to grow their channels!
