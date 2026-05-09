# FUUGSUB AI — Railway Deployment Guide

## Deploy in 5 steps

### 1. Push to GitHub
Create a GitHub repo and push this project to it.

### 2. Create a Railway account
Go to [railway.app](https://railway.app) and sign up with GitHub.

### 3. Create a new project
- Click **New Project** → **Deploy from GitHub repo**
- Select your FUUGSUB AI repository
- Railway will auto-detect it as a Node.js app

### 4. Add a PostgreSQL database
- In your Railway project, click **New** → **Database** → **Add PostgreSQL**
- Railway automatically sets `DATABASE_URL` in your app's environment

### 5. Set environment variables
In Railway → your app service → **Variables** tab, add:

| Variable | Value |
|---|---|
| `JWT_SECRET` | Run `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` and paste the output |
| `NODE_ENV` | `production` |

That's it — Railway will build and deploy automatically.

## Running locally

```bash
# Install dependencies
pnpm install

# Set up environment
cp .env.example .env
# Edit .env with your local PostgreSQL URL and a JWT secret

# Run database migrations
pnpm db:migrate

# Start dev server
pnpm dev
```

## Tech stack
- **Frontend**: React + Vite + TypeScript + Tailwind + shadcn/ui
- **Backend**: Express + tRPC
- **Database**: Prisma + PostgreSQL
- **Auth**: Email/password with bcrypt + JWT cookies
- **Video**: Mock generation (ready for OpenAI, ElevenLabs, Pexels, Shotstack)
