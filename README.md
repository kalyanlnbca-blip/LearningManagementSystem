# SkillBloom LMS

A full-stack Learning Management System with AI-powered tutoring, Stripe payments, and YouTube-embedded lessons.

## Tech Stack

- **Frontend**: React + TypeScript + Tailwind CSS (Vite)
- **Backend**: Node.js + Express + Prisma ORM
- **Database**: PostgreSQL
- **Auth**: JWT in HTTP-only cookies
- **Payments**: Stripe
- **AI**: OpenAI GPT-4
- **Videos**: YouTube IFrame API

## Local Development Setup

### Prerequisites
- Node.js 18+
- PostgreSQL database
- Stripe account (test keys)
- OpenAI API key

### 1. Clone and install

```bash
git clone <your-repo>
cd skillbloom
npm install
```

### 2. Configure environment variables

```bash
# Server
cp server/.env.example server/.env
# Edit server/.env with your values

# Client
cp client/.env.example client/.env
# Edit client/.env with your values
```

### 3. Set up the database

```bash
cd server
npx prisma migrate dev --name init
npm run seed
```

### 4. Start development servers

```bash
# Terminal 1 - Backend
cd server && npm run dev

# Terminal 2 - Frontend
cd client && npm run dev
```

Frontend: http://localhost:5173  
Backend: http://localhost:3001

## Environment Variables

### Server (`server/.env`)

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Secret for signing JWTs (min 32 chars) |
| `STRIPE_SECRET_KEY` | Stripe secret key (sk_test_...) |
| `OPENAI_API_KEY` | OpenAI API key |
| `CLIENT_URL` | Frontend URL for CORS (http://localhost:5173) |
| `PORT` | Server port (default: 3001) |

### Client (`client/.env`)

| Variable | Description |
|----------|-------------|
| `VITE_API_URL` | Backend API URL (http://localhost:3001) |
| `VITE_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key (pk_test_...) |

## Deployment

### Deploy Frontend to Vercel

1. Push code to GitHub
2. Import repo in [Vercel](https://vercel.com)
3. Set root directory to `client`
4. Add environment variables: `VITE_API_URL`, `VITE_STRIPE_PUBLISHABLE_KEY`
5. Deploy

### Deploy Backend to Railway

1. Create new project in [Railway](https://railway.app)
2. Connect GitHub repo, set root directory to `server`
3. Add a PostgreSQL plugin
4. Set environment variables: `DATABASE_URL`, `JWT_SECRET`, `STRIPE_SECRET_KEY`, `OPENAI_API_KEY`, `CLIENT_URL`
5. Deploy — Railway auto-detects Node.js

### Post-deploy

Update `vercel.json` to point `/api/*` rewrites to your Railway server URL.

## HTML Previews (No Build Required)

Open these files directly in your browser:

- `client/public/preview-home.html` — Landing page
- `client/public/preview-catalog.html` — Course catalog
- `client/public/preview-dashboard.html` — Student dashboard
- `client/public/preview-lesson.html` — Lesson viewer
- `client/public/preview-login.html` — Login page
- `client/public/preview-signup.html` — Signup page
