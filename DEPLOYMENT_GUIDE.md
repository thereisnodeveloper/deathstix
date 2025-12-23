# DEATHSTIX Production Deployment Guide

**Created for:** London & DEATHSTIX Team  
**Last Updated:** 2025-12-22  
**Owner:** Eugene  

This guide walks you through the entire deployment pipeline from local development through production, including GitHub Actions CI/CD automation.

---

## Table of Contents

1. [Prerequisites & Setup](#prerequisites--setup)
2. [Local Development Environment](#local-development-environment)
3. [GitHub & Repository Setup](#github--repository-setup)
4. [Vercel Setup & Configuration](#vercel-setup--configuration)
5. [GitHub Actions CI/CD Pipeline](#github-actions-cicd-pipeline)
6. [Database Management](#database-management)
7. [Deployment Process](#deployment-process)
8. [Monitoring & Troubleshooting](#monitoring--troubleshooting)
9. [Emergency Procedures](#emergency-procedures)

---

## Prerequisites & Setup

### What You'll Need

- **Node.js** 20+ ([download](https://nodejs.org/))
- **npm** 10+ (comes with Node.js)
- **Git** ([download](https://git-scm.com/))
- **Vercel Account** ([sign up](https://vercel.com))
- **GitHub Account** (with repository access)
- **PostgreSQL 15+** for local development ([download](https://www.postgresql.org/download/))
- **Text Editor** (VS Code recommended)

### Verify Your Setup

```bash
node --version      # Should be v20.x or higher
npm --version       # Should be 10.x or higher
git --version       # Any recent version
psql --version      # Should be PostgreSQL 15+
```

---

## Local Development Environment

### 1. Clone the Repository

```bash
git clone https://github.com/deathstix/deathstix-app.git
cd deathstix-app
```

### 2. Install Dependencies

```bash
npm install
```

This installs all packages listed in `package.json`, including React, build tools, and database libraries.

### 3. Set Up Environment Variables

Copy the template to your local machine:

```bash
cp .env.example .env.local
```

Edit `.env.local` with your local database and API credentials. **Never commit `.env.local` to Git.**

**Key Local Variables:**
- `DATABASE_URL`: Points to your local PostgreSQL database
- `JWT_SECRET`: Can be any random string locally (generate: `openssl rand -base64 32`)
- `STRIPE_PUBLISHABLE_KEY` & `STRIPE_SECRET_KEY`: Use Stripe test keys

### 4. Set Up PostgreSQL Locally

**On macOS (using Homebrew):**
```bash
brew install postgresql@15
brew services start postgresql@15
createdb deathstix_dev
```

**On Linux (Ubuntu/Debian):**
```bash
sudo apt-get install postgresql postgresql-contrib
sudo -u postgres createdb deathstix_dev
```

**On Windows:**
- Download PostgreSQL installer from [postgresql.org](https://www.postgresql.org/download/windows/)
- Run installer and create database via pgAdmin

**Connect to your database:**
```bash
psql deathstix_dev
# You should see: deathstix_dev=#
```

### 5. Run Database Migrations

```bash
npm run db:migrate
```

This creates all necessary database tables and schema.

**Verify the migration:**
```bash
npm run db:verify
```

You should see output confirming table creation.

### 6. Start Development Server

```bash
npm run dev
```

This starts the React dev server (usually on `http://localhost:3000`).

**Ctrl+C** to stop the server.

---

## GitHub & Repository Setup

### 1. Create GitHub Secrets

These are encrypted variables that GitHub Actions can access during deployment. **Never paste these values in code.**

Go to your repository: **Settings → Secrets and Variables → Actions**

**Create these secrets:**

| Secret Name | Value | Notes |
|---|---|---|
| `VERCEL_TOKEN` | Your Vercel API token | Generate at [https://vercel.com/account/tokens](https://vercel.com/account/tokens) |
| `VERCEL_ORG_ID` | Your Vercel organization ID | Find in Vercel project settings |
| `VERCEL_PROJECT_ID` | Your DEATHSTIX project ID | Find in Vercel project settings |
| `DATABASE_URL` | Production PostgreSQL URL | From your database provider |
| `JWT_SECRET` | Strong random 32-char string | `openssl rand -base64 32` |
| `STRIPE_SECRET_KEY` | Stripe production secret key | From [https://dashboard.stripe.com/apikeys](https://dashboard.stripe.com/apikeys) |
| `SLACK_WEBHOOK` | Slack webhook URL (optional) | For deployment notifications |

### 2. Branch Protection Rules

Go to **Settings → Branches → Add Rule**

**For the `main` branch, enable:**
- ✅ Require a pull request before merging
- ✅ Require status checks to pass (require `test-and-lint` job)
- ✅ Require code reviews

This ensures code is tested before deployment to production.

### 3. GitHub Actions Directory Structure

Create this directory structure in your repository:

```
.github/
└── workflows/
    ├── test.yml        # Runs tests and linting on every PR
    ├── deploy.yml      # Deploys to Vercel on merge to main/staging
    └── migrate.yml     # Runs database migrations
```

Copy the workflow files provided in this deployment package into `.github/workflows/`.

---

## Vercel Setup & Configuration

### 1. Connect Your Repository to Vercel

1. Go to [https://vercel.com/new](https://vercel.com/new)
2. Select "Import Git Repository"
3. Connect your GitHub account
4. Select the `deathstix-app` repository
5. Click "Import"

### 2. Configure Environment Variables in Vercel Dashboard

In Vercel project settings, go to **Settings → Environment Variables**

**Add these for Production:**

```
DATABASE_URL = postgresql://user:pass@db.example.com/deathstix_prod
JWT_SECRET = <strong-secret-key>
STRIPE_SECRET_KEY = sk_live_xxx
STRIPE_PUBLISHABLE_KEY = pk_live_xxx
NODE_ENV = production
REACT_APP_API_URL = https://deathstix.com
```

**For Staging (preview deployments):**

Use similar variables but with staging/test keys from Stripe.

### 3. Enable Automatic Deployments

**Settings → Git → Deploy on every push to main**

This is already configured in `vercel.json`, but verify it's enabled in the dashboard.

### 4. Custom Domain Setup

**Settings → Domains**

1. Add your custom domain (`deathstix.com`)
2. Update your domain registrar's DNS to point to Vercel
3. Vercel automatically provisions SSL certificate (takes ~5 minutes)

**DNS Records to Add (depends on registrar):**
```
Name: deathstix.com
Type: A
Value: 76.76.19.165
```

Or use CNAME if Vercel provides one.

---

## GitHub Actions CI/CD Pipeline

### How It Works

GitHub Actions automatically:
1. **Tests & Lints** on every pull request (runs before deployment)
2. **Deploys to Staging** on push to `staging` branch
3. **Deploys to Production** on push to `main` branch
4. **Runs Database Migrations** when DB files change

### Workflow: Pull Request → Testing

When you create a PR (e.g., from `develop` → `main`):

```
1. GitHub detects PR
2. Runs "Tests & Linting" workflow
3. Spins up test PostgreSQL database
4. Installs dependencies
5. Runs: npm run lint
6. Runs: npm test -- --coverage
7. Runs: npm run build (production build test)
8. Reports results in PR
```

**What you see in the PR:**

✅ All checks passed → Safe to merge  
❌ Tests failed → Fix errors before merging

### Workflow: Merge to Main → Production Deployment

When you merge a PR to `main`:

```
1. GitHub detects push to main
2. Runs "Deploy to Vercel" workflow
3. Installs dependencies
4. Runs production build (npm run build)
5. Deploys to Vercel production
6. Sends confirmation to Slack
7. Site goes live at https://deathstix.com
```

### Viewing Workflow Runs

1. Go to your GitHub repository
2. Click **"Actions"** tab
3. Select a workflow (e.g., "Deploy to Vercel")
4. Click on a run to see details

**Each workflow shows:**
- ✅ Passed jobs (green checkmarks)
- ❌ Failed jobs (red X)
- Timestamps and duration
- Logs for debugging

### Debugging Failed Workflows

If a deployment fails:

1. Click the failed workflow run
2. Click the failed job (e.g., "test-and-lint")
3. Expand the step that failed
4. Read the error message
5. Fix locally and push again

**Common Issues:**

| Problem | Solution |
|---------|----------|
| `npm install` fails | Check `package.json` syntax, run `npm ci` locally |
| Tests fail | Run `npm test` locally to reproduce |
| Missing secrets | Verify `DATABASE_URL`, `JWT_SECRET` in GitHub Settings |
| Vercel deployment fails | Check `vercel.json` and environment variables |

---

## Database Management

### Local Database: Create and Migrate

```bash
# Create local database
createdb deathstix_dev

# Run all migrations
npm run db:migrate

# Check migration status
npm run db:migrate:status

# Rollback last migration (if needed)
npm run db:rollback
```

### Creating a New Migration

When you change the database schema:

```bash
# Generate a new migration file
npm run db:migration:create "add_user_roles_table"

# Edit the generated file in migrations/
# Write SQL in the migration file

# Run the migration
npm run db:migrate
```

**Migration file structure:**
```javascript
// migrations/20250101120000_add_user_roles_table.js
exports.up = async (knex) => {
  return knex.schema.createTable('user_roles', (table) => {
    table.increments('id');
    table.string('name').notNullable();
    table.timestamps(true, true);
  });
};

exports.down = async (knex) => {
  return knex.schema.dropTable('user_roles');
};
```

### Production Database Setup

Your production database should be hosted on:
- **AWS RDS** (PostgreSQL)
- **DigitalOcean Managed Databases**
- **Supabase** (PostgreSQL with UI)
- **Heroku Postgres**

**Steps to set up:**

1. Create managed PostgreSQL instance (15+)
2. Copy connection string (`DATABASE_URL`)
3. Add to Vercel dashboard Environment Variables
4. Add to GitHub Secrets
5. Run migrations on production:

```bash
DATABASE_URL=<prod-connection-string> npm run db:migrate
```

---

## Deployment Process

### Standard Deployment (Main → Production)

**Step 1: Create Feature Branch**
```bash
git checkout -b feature/my-awesome-feature
```

**Step 2: Make Changes**
```bash
# Edit files, add designs, update code
npm run dev  # Test locally
```

**Step 3: Commit and Push**
```bash
git add .
git commit -m "Add new sticker collection"
git push origin feature/my-awesome-feature
```

**Step 4: Create Pull Request on GitHub**
- Go to repository
- Click "Create Pull Request"
- Describe your changes
- Assign reviewer

**Step 5: Wait for Tests**
- GitHub Actions automatically runs tests
- Check the "Checks" tab in PR
- Fix any failing tests locally

**Step 6: Code Review & Merge**
- Reviewer approves
- Click "Squash and merge" (keeps history clean)
- GitHub Actions deploys to production automatically
- Check Slack for deployment confirmation

**Step 7: Verify Deployment**
- Visit https://deathstix.com
- Verify your changes are live
- Check Vercel dashboard for build success

### Deploying to Staging First

To test before production:

**Step 1-4: Same as above, but merge to `staging` branch**

**Step 5: Check Staging Deployment**
- Go to Vercel dashboard
- View preview deployment
- Test thoroughly
- Check database works correctly

**Step 6: Merge to Main When Ready**
```bash
git checkout main
git pull origin main
git merge staging
git push origin main
```

---

## Monitoring & Troubleshooting

### 1. Real-Time Monitoring

**Vercel Dashboard:**
- Go to [https://vercel.com/dashboard](https://vercel.com/dashboard)
- Select DEATHSTIX project
- View recent deployments
- Check analytics and performance

**GitHub Actions:**
- Go to repository Actions tab
- Monitor workflow runs
- Check build times and success rate

### 2. Application Logs

**View Vercel Logs:**
```bash
vercel logs deathstix
```

**View production errors:**
- Vercel dashboard → Logs tab
- Or use Sentry for error tracking (if configured)

### 3. Database Issues

**Check database connection:**
```bash
psql $DATABASE_URL -c "SELECT NOW();"
```

**View database size:**
```bash
psql $DATABASE_URL -c "SELECT pg_size_pretty(pg_database_size(current_database()));"
```

**Common database errors:**

| Error | Fix |
|-------|-----|
| `ECONNREFUSED` | Database server not running |
| `FATAL: role "postgres" does not exist` | Create role: `createuser postgres` |
| `SSL: certificate problem` | Set `DB_SSL=true` in env vars |
| `Too many connections` | Database connection limit reached |

### 4. Performance Monitoring

**Page Load Speed:**
- Check Vercel Analytics (automatic)
- Use Google PageSpeed Insights
- Monitor Web Vitals

**Build Times:**
- Should be <5 minutes normally
- If exceeds 10 minutes, investigate:
  - Large dependencies
  - Slow database queries
  - Memory issues

---

## Emergency Procedures

### Rollback a Deployment

If production breaks:

**Option 1: Rollback in Vercel**
1. Go to Vercel dashboard
2. Click on DEATHSTIX project
3. Go to Deployments
4. Find the last working deployment
5. Click the three dots → "Promote to Production"

**Option 2: Revert Code**
```bash
git log --oneline              # Find problematic commit
git revert <commit-hash>       # Creates new commit that undoes changes
git push origin main           # Triggers automatic redeployment
```

### Disable Deployments Temporarily

If you need to prevent automatic deployments:

1. Go to GitHub repository
2. Settings → Branches
3. Edit `main` branch protection
4. Uncheck "Require status checks to pass"
5. **Re-enable after fixing the issue**

### Database Migration Failure

If a migration fails in production:

```bash
# Check migration status
DATABASE_URL=<prod-url> npm run db:migrate:status

# Rollback last migration
DATABASE_URL=<prod-url> npm run db:rollback

# Check database schema
psql $DATABASE_URL -c "\dt"   # List tables
```

### Secrets Compromise

If a secret (API key, password) is exposed:

1. **Immediately rotate the secret** at the service (e.g., Stripe, AWS)
2. Update GitHub secret with new value
3. Update Vercel environment variable
4. Force redeploy: Go to Vercel → Deployments → Three dots → "Redeploy"
5. Monitor for suspicious activity

---

## Quick Reference: Common Commands

```bash
# Local development
npm install              # Install dependencies
npm run dev            # Start dev server
npm test               # Run tests locally
npm run build          # Build for production
npm run lint           # Check code style

# Database
npm run db:migrate           # Run migrations
npm run db:rollback          # Undo last migration
npm run db:migration:create  # Create new migration

# Deployment (local)
vercel login           # Authenticate with Vercel
vercel deploy          # Deploy to staging
vercel deploy --prod   # Deploy to production
vercel logs deathstix  # View production logs

# Git workflow
git checkout -b feature/name    # Create branch
git add .                       # Stage changes
git commit -m "message"         # Commit changes
git push origin branch-name     # Push to GitHub
git pull origin main            # Get latest main branch
```

---

## Getting Help

**For issues, questions, or improvements to this guide:**

1. **Ask Eugene** directly (fastest response)
2. **Check GitHub Issues** for similar problems
3. **Review Vercel Docs**: https://vercel.com/docs
4. **PostgreSQL Docs**: https://www.postgresql.org/docs/
5. **React Docs**: https://react.dev

**Keep this guide updated** as processes change or improve. Update it with lessons learned.

---

**Happy Deploying! 🚀**  
— Eugene & DEATHSTIX Team
