# Common Implementation Patterns

Reference patterns for the most frequent requirements in web apps. Copy, adapt, don't reinvent.

---

## Authentication Pattern (JWT)

### Backend: auth middleware
```typescript
// middleware/auth.ts
import { Request, Response, NextFunction } from 'express'
import jwt from 'jsonwebtoken'

export interface AuthRequest extends Request {
  userId?: string
}

export function requireAuth(req: AuthRequest, res: Response, next: NextFunction) {
  const token = req.headers.authorization?.replace('Bearer ', '')
  if (!token) return res.status(401).json({ error: 'Unauthorized' })

  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET!) as { userId: string }
    req.userId = payload.userId
    next()
  } catch {
    return res.status(401).json({ error: 'Invalid token' })
  }
}
```

### Frontend: API client with auth
```typescript
// api/client.ts
const BASE_URL = import.meta.env.VITE_API_URL ?? 'http://localhost:3000'

async function request<T>(path: string, options: RequestInit = {}): Promise<T> {
  const token = localStorage.getItem('token')
  const res = await fetch(`${BASE_URL}${path}`, {
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...options.headers,
    },
    ...options,
  })
  if (!res.ok) {
    const body = await res.json().catch(() => ({}))
    throw new Error(body.error ?? `HTTP ${res.status}`)
  }
  return res.json()
}

export const api = {
  get: <T>(path: string) => request<T>(path),
  post: <T>(path: string, body: unknown) =>
    request<T>(path, { method: 'POST', body: JSON.stringify(body) }),
  put: <T>(path: string, body: unknown) =>
    request<T>(path, { method: 'PUT', body: JSON.stringify(body) }),
  delete: <T>(path: string) => request<T>(path, { method: 'DELETE' }),
}
```

---

## Pagination Pattern

### Backend
```typescript
const page = parseInt(req.query.page as string) || 1
const limit = Math.min(parseInt(req.query.limit as string) || 20, 100)
const skip = (page - 1) * limit

const [items, total] = await Promise.all([
  db.item.findMany({ skip, take: limit, orderBy: { createdAt: 'desc' } }),
  db.item.count(),
])

res.json({
  items,
  pagination: { page, limit, total, pages: Math.ceil(total / limit) },
})
```

---

## Input Validation (Zod)

```typescript
import { z } from 'zod'

const createPostSchema = z.object({
  title: z.string().min(1).max(200),
  content: z.string().min(1),
  published: z.boolean().default(false),
})

router.post('/', requireAuth, async (req, res) => {
  const result = createPostSchema.safeParse(req.body)
  if (!result.success) {
    return res.status(400).json({ error: result.error.flatten() })
  }
  // use result.data safely
})
```

---

## Global Error Handler

```typescript
// middleware/errorHandler.ts
export class AppError extends Error {
  constructor(public statusCode: number, message: string) {
    super(message)
  }
}

export function errorHandler(err: Error, _req: Request, res: Response, _next: NextFunction) {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({ error: err.message })
  }
  console.error(err)
  res.status(500).json({ error: 'Internal server error' })
}
```

---

## React Auth Context

```typescript
// store/auth.tsx
const AuthContext = createContext<AuthState | null>(null)

export function AuthProvider({ children }: { children: ReactNode }) {
  const [token, setToken] = useState<string | null>(localStorage.getItem('token'))
  const [user, setUser] = useState<User | null>(() => {
    const raw = localStorage.getItem('user')
    return raw ? JSON.parse(raw) : null
  })

  const login = (u: User, t: string) => {
    localStorage.setItem('token', t)
    localStorage.setItem('user', JSON.stringify(u))
    setUser(u); setToken(t)
  }

  const logout = () => {
    localStorage.removeItem('token'); localStorage.removeItem('user')
    setUser(null); setToken(null)
  }

  return <AuthContext.Provider value={{ user, token, login, logout }}>{children}</AuthContext.Provider>
}

export const useAuth = () => {
  const ctx = useContext(AuthContext)
  if (!ctx) throw new Error('useAuth must be used within AuthProvider')
  return ctx
}
```

---

## Docker Compose Template

```yaml
version: '3.9'
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    ports:
      - '5432:5432'
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U app']
      interval: 5s
      timeout: 5s
      retries: 5
volumes:
  pgdata:
```

---

## Environment Variables Template

```bash
# .env.example
PORT=3000
NODE_ENV=development
DATABASE_URL=postgresql://app:secret@localhost:5432/appdb
JWT_SECRET=change-me-in-production-use-long-random-string
JWT_EXPIRES_IN=7d
```
