# Frunco Ruiz Portfolio

A full-stack personal portfolio and content platform for presenting services, experience, projects, and case studies. It includes a responsive public portfolio, an admin dashboard, and an AI-powered visitor assistant.

## Technology

- Next.js 16 and React 19
- TypeScript
- Tailwind CSS
- Prisma ORM
- PostgreSQL
- Auth.js
- OpenAI-compatible AI integration
- Docker

## Features

- Responsive portfolio with light and dark themes
- Featured projects and detailed case-study views
- Profile, experience, skills, services, testimonials, and project management
- Protected administrator dashboard
- PostgreSQL-backed content and analytics
- AI portfolio assistant with visitor feedback
- Health check endpoint for deployments
- Containerized production setup

## Requirements

- Node.js 20 or later
- npm
- PostgreSQL
- An OpenAI API key for AI chat

## Local setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root:

   ```env
   DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"
   DIRECT_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"

   AUTH_SECRET="generate-a-long-random-secret"
   ADMIN_NAME="Portfolio Admin"
   ADMIN_EMAIL="admin@example.com"
   ADMIN_PASSWORD="use-a-password-with-at-least-12-characters"

   OPENAI_API_KEY="your-openai-api-key"
   OPENAI_MODEL="gpt-4o-mini"

   NEXT_PUBLIC_SITE_URL="http://localhost:3000"
   NEXT_PUBLIC_SITE_NAME="Frunco Ruiz Portfolio"
   NEXT_PUBLIC_SITE_TITLE="Frunco Ruiz | Full-stack developer & AI product builder"
   NEXT_PUBLIC_SITE_DESCRIPTION="Full-stack development and AI-powered digital products"
   ```

3. Initialize the database:

   ```bash
   npm run db:generate
   npm run db:push
   npm run db:seed
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

The site will be available at `http://localhost:3000`.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start development mode |
| `npm run build` | Generate Prisma Client and create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run TypeScript checks |
| `npm run db:generate` | Generate Prisma Client |
| `npm run db:push` | Apply the Prisma schema to the database |
| `npm run db:seed` | Seed initial portfolio and admin data |
| `npm run db:setup` | Push the schema and run the seed |
| `npm run db:studio` | Open Prisma Studio |

## Administration

Open `http://localhost:3000/admin/login` and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD` from the environment configuration.

Use a strong, unique password and keep all credentials outside source control.

## Deployment

Before deploying:

- Use a PostgreSQL database with a reachable `DATABASE_URL`
- Set `DIRECT_URL` when required by the hosting provider
- Generate a production `AUTH_SECRET`
- Replace development administrator credentials
- Configure the AI provider and model
- Set `NEXT_PUBLIC_SITE_URL` to the public site URL

The repository includes Docker and deployment configuration. For container setup and production guidance, refer to `DEPLOYMENT.md`.

## Health check

The application exposes `GET /api/health`.
