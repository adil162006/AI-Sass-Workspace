<div align="center">
  <img src="./public/banner.png" alt="AI SaaS Workspace dashboard" width="100%" />

# AI SaaS Workspace

An all-in-one workspace for organizing AI conversations, reusable prompts, and subscriptions.

[Live demo](https://ai-sass-workspace.vercel.app) · [Getting started](#getting-started)

</div>

## Overview

AI SaaS Workspace is a full-stack web application for keeping AI-assisted work structured and easy to revisit. It combines authenticated workspaces, persistent chat sessions, a prompt library, profile management, and Stripe subscription plans in one responsive Next.js experience.

## Features

- **Organized workspaces** - Separate conversations and projects by workspace.
- **Persistent AI chat** - Stream responses from Groq and save conversation history.
- **Rich responses** - Render Markdown and syntax-highlighted code blocks.
- **Prompt library** - Categorize, favorite, and reuse prompts.
- **Account management** - Update profile details and avatar images.
- **Subscription plans** - Handle Stripe checkout, upgrades, and message credits.
- **Authentication** - Sign in with email or Google through Supabase.
- **Responsive interface** - Use the dashboard across desktop and mobile layouts.

## Built with

| Category | Technology |
| --- | --- |
| Framework | Next.js 16, React 19, TypeScript |
| Styling | Tailwind CSS, shadcn/ui |
| Database | PostgreSQL, Drizzle ORM |
| Authentication | Supabase Auth |
| Storage | Supabase Storage |
| AI | Groq |
| Payments | Stripe |
| Testing | Jest, Testing Library |
| Deployment | Vercel |

## Getting started

### Requirements

- Node.js 20 or newer
- npm
- Supabase project
- Groq API key
- Stripe account for billing features

### Installation

```bash
npm install
```

### Environment variables

Create a local environment file:

```bash
cp .env.example .env
```

Add the required service credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SERVICE_ROLE_KEY=
DATABASE_URL=

NEXT_PUBLIC_PUBLISHABLE_STRIPE_KEY=
STRIPE_SECRET_KEY=

GROQ_API_KEY=

NEXT_PUBLIC_APP_URL=http://localhost:3000
```

In the Supabase dashboard, set the application URL and redirect URL:

- **Site URL:** `http://localhost:3000`
- **Redirect URL:** `http://localhost:3000/auth/callback`

Use the corresponding production URLs after deployment.

### Database setup

Push the Drizzle schema to your PostgreSQL database:

```bash
npm run db:push
```

### Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create an optimized production build |
| `npm run start` | Run the production server |
| `npm run lint` | Run ESLint |
| `npm run test` | Run the Jest test suite |
| `npm run test:watch` | Run tests in watch mode |
| `npm run test:coverage` | Generate a coverage report |
| `npm run db:generate` | Generate Drizzle migrations |
| `npm run db:push` | Push the schema to PostgreSQL |

## Project structure

```text
src/
├── app/
│   ├── (dashboard)/  # Authenticated workspace interface
│   ├── (landing)/    # Public landing page
│   ├── api/          # Server API routes
│   └── auth/         # Authentication flows
├── components/       # Reusable UI components
├── constants/        # Shared application constants
└── lib/
    ├── actions/      # Server actions
    ├── db/           # Database schema and client
    ├── stripe/       # Billing integration
    ├── subscription/ # Credit and plan logic
    ├── supabase/     # Supabase clients
    └── validation/   # Form and data validation
```

## Deployment

The application can be deployed to Vercel:

1. Import the repository in Vercel.
2. Add the environment variables listed above.
3. Set `NEXT_PUBLIC_APP_URL` to the production domain.
4. Update the Supabase Site URL and redirect URL.
5. Configure Stripe products, prices, and webhook settings for production billing.
