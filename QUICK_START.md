# DEATHSTIX Production Deployment - Quick Start

**For experienced developers: 5-minute setup**

## Prerequisites

- Node.js 20+
- PostgreSQL 15+ (or Docker)
- Git
- Vercel account
- GitHub account with admin access

## 1. Local Setup (2 minutes)

```bash
# Clone and setup
git clone https://github.com/deathstix/deathstix-app.git
cd deathstix-app
npm install

# Copy environment template
cp .env.example .env.local

# Edit .env.local with your local database URL
nano .env.local
```

**Option A: PostgreSQL installed locally**
```bash
createdb deathstix_dev
npm run db:migrate
```

**Option B: Using Docker**
```bash
docker-compose up -d
npm run db:migrate
```

**Test locally:**
```bash
npm run dev
# Open http://localhost:3000
```

## 2. Vercel Setup (2 minutes)

```bash
# Install Vercel CLI globally
npm install -g vercel

# Login and create project
vercel login
vercel project add

# Link to existing project or create new
vercel link
```

**OR via Vercel Dashboard:**
1. Go to [https://vercel.com/new](https://vercel.com/new)
2. Connect GitHub
3. Select `deathstix-app` repository
4. Configure environment variables (see below)
5. Deploy

## 3. Add Environment Variables to Vercel

Go to Vercel Dashboard → DEATHSTIX Project → Settings → Environment Variables

**Add these (get values from your services):**

```
DATABASE_URL = postgresql://user:pass@db.example.com:5432/deathstix_prod
JWT_SECRET = <generate: openssl rand -base64 32>
STRIPE_SECRET_KEY = sk_live_xxxxx (from Stripe dashboard)
STRIPE_PUBLISHABLE_KEY = pk_live_xxxxx
REACT_APP_API_URL = https://deathstix.com
NODE_ENV = production
```

## 4. GitHub Setup (1 minute)

Go to GitHub → deathstix-app repo → Settings → Secrets and variables → Actions

**Add these secrets:**

```
VERCEL_TOKEN = (from https://vercel.com/account/tokens)
VERCEL_ORG_ID = (from Vercel project settings)
VERCEL_PROJECT_ID = (from Vercel project settings)
DATABASE_URL = (production PostgreSQL URL)
JWT_SECRET = (same as Vercel)
SLACK_WEBHOOK = (optional, for notifications)
```

## 5. Deploy GitHub Actions Workflows

```bash
# Create workflows directory
mkdir -p .github/workflows

# Copy workflow files
cp .github-workflows-*.yml .github/workflows/
mv .github/workflows/.github-workflows-test.yml .github/workflows/test.yml
mv .github/workflows/.github-workflows-deploy.yml .github/workflows/deploy.yml
mv .github/workflows/.github-workflows-migrate.yml .github/workflows/migrate.yml

# Commit and push
git add .github/workflows/
git commit -m "Add GitHub Actions CI/CD pipelines"
git push origin main
```

## 6. Test the Pipeline

**Create a test PR:**
```bash
git checkout -b test/deployment-setup
echo "# Test PR" >> README.md
git add README.md
git commit -m "Test PR for deployment pipeline"
git push origin test/deployment-setup
```

Go to GitHub → Create Pull Request → See tests run automatically

**Merge to main to test production deployment:**
```bash
git checkout main
git pull origin main
git merge test/deployment-setup
git push origin main
```

Monitor at: GitHub → Actions → Deployment workflow

## 7. Setup Domain (Optional)

In Vercel Dashboard:
1. Settings → Domains
2. Add custom domain (e.g., deathstix.com)
3. Update DNS at your registrar
4. SSL certificate auto-provisioned in ~5 minutes

## Verification Checklist

- [ ] Local dev server runs on `npm run dev`
- [ ] Database migrations run successfully
- [ ] Tests pass: `npm test`
- [ ] Production build works: `npm run build`
- [ ] GitHub Actions secrets are all set
- [ ] Vercel environment variables are configured
- [ ] Custom domain (if using) points to Vercel
- [ ] Production deployment shows green status in Vercel

## Common Issues

| Issue | Solution |
|-------|----------|
| `DATABASE_URL` error | Check secret is set in GitHub and Vercel |
| Tests fail on PR | Run `npm test` locally to debug |
| Deployment fails | Check Vercel logs: `vercel logs deathstix` |
| Domain not working | DNS propagation takes 24h, check Vercel status |

## Next Steps

1. **Read full guide**: See `DEPLOYMENT_GUIDE.md` for comprehensive docs
2. **Setup monitoring**: Add Sentry for error tracking
3. **Add analytics**: Enable Vercel Analytics
4. **Configure CDN**: Consider Cloudflare for performance
5. **Backup strategy**: Set up automated PostgreSQL backups

## Deploy New Changes

Standard workflow:
```bash
git checkout -b feature/new-feature
# Make changes
git commit -am "Add new feature"
git push origin feature/new-feature
# Create PR on GitHub → Wait for tests → Merge → Auto-deploys to production
```

## Emergency Rollback

```bash
# In Vercel Dashboard:
# Deployments → Find last working version → Click menu → Promote to Production

# OR via Git:
git log --oneline | head -5
git revert <commit-hash>
git push origin main
```

## Support

- **Quick questions**: Ask Eugene
- **Detailed guide**: Read `DEPLOYMENT_GUIDE.md`
- **Vercel docs**: https://vercel.com/docs
- **GitHub Actions**: https://docs.github.com/actions

---

**You're live! 🚀**
