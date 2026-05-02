# fullstack-architect

A Claude Code skill that acts as a senior full-stack engineer — taking your app idea from concept to complete, production-ready MVP code in one session.

---

## What it does

When you describe an app you want to build, this skill guides Claude through a structured 7-phase process:

| Phase | Output |
|-------|--------|
| 1 · Requirements | Clarifies scope, makes explicit assumptions |
| 2 · Architecture | System diagram + tech stack table with justifications |
| 3 · File structure | Complete annotated directory tree |
| 4 · Database schema | Full schema (Prisma / SQLAlchemy / SQL) with design decisions |
| 5 · API design | Every endpoint documented with request/response shapes |
| 6 · Code | Complete, working files — no `// TODO` placeholders |
| 7 · Run instructions | Exact commands to get the app running locally |

---

## Installation

Copy the skill folder into your Claude skills directory:

```bash
cp -r fullstack-architect ~/.claude/skills/
```

Claude Code picks it up automatically — no restart needed.

---

## Usage

Just describe what you want to build:

```
Build me a SaaS for tracking gym workouts
```

```
Help me create a job board where companies post listings and candidates apply
```

```
I need an MVP for a subscription newsletter platform
```

Claude will ask 1–2 clarifying questions, state its assumptions, then produce the full architecture and code.

---

## Default stack

| Layer | Default | Override by saying... |
|-------|---------|----------------------|
| Frontend | React + TypeScript + Vite + Tailwind | "use Next.js" / "use Vue" |
| Backend | Node.js + Express + TypeScript | "use Python" / "use Go" |
| Database | PostgreSQL + Prisma | "use MongoDB" / "use SQLite" |
| Auth | JWT + bcrypt | "use Auth0" / "use Clerk" |
| Dev infra | Docker Compose | "deploy to Vercel + Railway" |

---

## File structure

```
fullstack-architect/
├── SKILL.md                  ← Main skill instructions (7-phase workflow)
└── references/
    ├── stack-options.md      ← When to use Python, Next.js, Go, etc.
    └── patterns.md           ← Reusable code: auth, pagination, validation, Docker
```

---

## Tips

- **Scope large ideas:** Say "just the MVP" to keep output focused on 3–5 core features
- **Request one layer:** "just give me the database schema" works — it thinks through full context but focuses the output
- **Specify your stack upfront:** "build this in Python with FastAPI" and it adapts automatically
- **Iterate:** Use the output as a starting point and ask follow-up questions on any part

---

## What makes this different from just asking Claude

Without the skill, Claude produces good output but with variable structure and no guaranteed justifications for tech choices. This skill enforces:

- Consistent 7-phase structure every time
- Explicit "Why" for every technology decision
- Scalability notes (what breaks first and how to fix it)
- Code quality standards (no magic strings, Zod validation, typed everything)
- Production patterns baked in (pagination from day one, global error handler, env vars)
