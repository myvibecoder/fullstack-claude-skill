# Stack Options Reference

Use this to pick the right stack when the default (React + Node + PostgreSQL) isn't the best fit.

## When to Deviate from the Default Stack

### Backend Language

| Choice | Use When |
|--------|----------|
| **Node.js / Express** | Default. JavaScript team, I/O-heavy, fast prototyping |
| **Node.js / Fastify** | Performance-sensitive APIs, same team as above |
| **Python / FastAPI** | ML features, data science team, or user prefers Python |
| **Python / Django** | Admin-heavy apps, batteries-included needed |
| **Go / Gin** | High throughput, small binary, ops team prefers Go |

### Frontend Framework

| Choice | Use When |
|--------|----------|
| **React + Vite** | Default. Largest ecosystem, most familiar |
| **Next.js** | SEO matters, server-side rendering needed, marketing pages |
| **Vue 3** | User prefers Vue, smaller bundle size important |
| **SvelteKit** | Performance-critical, minimal JS bundle |
| **No SPA** | Simple CRUD admin tools → just use server-rendered HTML (EJS, Jinja2, etc.) |

### Database

| Choice | Use When |
|--------|----------|
| **PostgreSQL** | Default. Relational data, complex queries |
| **MySQL / PlanetScale** | User already on MySQL, PlanetScale's serverless appeals |
| **MongoDB** | Truly document-oriented data (rare), flexible schema needed early |
| **SQLite** | Local tools, single-user apps, desktop apps |
| **Redis** | Caching, sessions, pub/sub, rate limiting (usually alongside a primary DB) |

### Auth

| Choice | Use When |
|--------|----------|
| **JWT (custom)** | Default. Full control, no vendor dependency |
| **Auth0 / Clerk** | Fast MVP, social login required, team can't own auth infra |
| **Passport.js** | Complex OAuth flows, many social providers |
| **NextAuth** | Next.js apps |

### State Management (Frontend)

| Choice | Use When |
|--------|----------|
| **Zustand** | Default for React. Simple, minimal boilerplate |
| **React Query / TanStack Query** | Heavy data-fetching needs, caching, background sync |
| **Redux Toolkit** | Large team, complex state, need DevTools |
| **React Context** | Simple global state (theme, auth), no performance concerns |

### Hosting / Infrastructure

| Choice | Use When |
|--------|----------|
| **Docker Compose** | Default (local dev). Reproducible, runs everywhere |
| **Vercel + Railway** | Fast cloud deploy, zero-ops, small team |
| **Render** | Simple PaaS, good free tier |
| **AWS / GCP / Azure** | Enterprise, compliance needs, existing cloud contract |

## Full Stack Combinations That Work Well Together

### Startup Web App (Default)
React + TypeScript + Vite, Express + TypeScript, PostgreSQL + Prisma, Tailwind, Docker Compose

### Next.js Full-Stack (for SEO/Marketing-heavy apps)
Next.js 14 (App Router), PostgreSQL + Drizzle ORM, NextAuth, Tailwind, Vercel

### Python API + React Frontend
FastAPI + Pydantic, PostgreSQL + SQLAlchemy + Alembic, React + TypeScript, Docker Compose

### Lightweight Admin Tool
Express + EJS templates (no SPA), PostgreSQL, session auth, Bootstrap, single Docker container

### Real-time App (chat, notifications)
React, Node.js + Socket.io + Express, PostgreSQL + Redis, JWT auth
