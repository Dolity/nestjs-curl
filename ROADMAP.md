# NestJS Zero to Hero Roadmap (Bun Edition)

> Stack: **Bun** + NestJS + TypeScript + PostgreSQL + Prisma + Redis + BullMQ + Next.js + Docker + Minikube + GitHub Actions
> Background: เขียน Express.js มาก่อน
> เป้าหมาย: ทำ local ทั้งหมด ฟรี 100% ไม่ deploy cloud
> Capstone Project: **Task Queue Platform** — ระบบจัดการ task มี background job, real-time, auth ครบ

---

## หมายเหตุเรื่อง Bun + NestJS

Bun ใช้แทน Node.js + pnpm + ts-node ได้เกือบหมด แต่มีข้อควรระวัง:

- ใช้ `bun install` แทน `npm/pnpm install` (เร็วกว่า 10-20 เท่า)
- ใช้ `bun run start:dev` ได้ปกติ (Bun รัน script ผ่าน package.json)
- **NestJS CLI** (`nest g`) ยังต้องใช้ผ่าน `bunx @nestjs/cli` (อย่า global install ผ่าน npm)
- Native modules บางตัว (เช่น `argon2`, `bcrypt`) อาจต้อง rebuild — ถ้าเจอปัญหาเปลี่ยนใช้ `bun:password` (built-in) หรือ `argon2-browser`
- Prisma ใช้ได้ตั้งแต่ Bun 1.1+ (`bunx prisma generate` / `bunx prisma migrate dev`)
- ตอน build production ใช้ `bun build` หรือ `bun --bun run build` ก็ได้
- Docker image ใช้ `oven/bun:1-alpine` แทน `node:20-alpine` → image เล็กกว่ามาก

---

## Progress Checklist (ติ๊กเมื่อทำเสร็จ)

ใช้ checkbox นี้ track ความคืบหน้ารายวัน

### Part 0 — Environment Setup (Day 1)
- [ ] ติดตั้ง Bun: `curl -fsSL https://bun.sh/install | bash`
- [ ] ตรวจสอบ: `bun --version` (ต้อง ≥ 1.1)
- [ ] ติดตั้ง Docker Desktop + ทดสอบ `docker ps`
- [ ] ติดตั้ง Minikube + kubectl + helm
- [ ] ทดสอบ `minikube start` → `minikube status`
- [ ] ทดสอบ `bunx @nestjs/cli --version`
- [ ] ติดตั้ง VS Code extensions: Prisma, ESLint, Docker, Bun for VS Code
- [ ] สร้าง git repo + initial commit

---

### Part 1 — NestJS Fundamentals (Day 2-5)
- [ ] `bunx @nestjs/cli new task-platform` (เลือก `npm` ตอน prompt → ค่อยลบ `package-lock.json` แล้ว `bun install` ทับ)
- [ ] อ่าน docs: Modules, Controllers, Providers
- [ ] เข้าใจ Dependency Injection (เทียบกับ Express manual require)
- [ ] เข้าใจ Request Lifecycle: Middleware → Guard → Interceptor → Pipe → Controller → Filter
- [ ] `bunx nest g resource tasks` — สร้าง CRUD ใน memory
- [ ] ทดสอบ endpoint ด้วย curl/REST Client
- [ ] เพิ่ม `@nestjs/config` + `.env`
- [ ] เขียน custom Logger middleware
- [ ] **Daily Goal**: สร้าง tasks CRUD ใน memory ที่ทำงานได้

---

### Part 2 — Prisma + PostgreSQL (Day 6-8)
- [ ] เขียน `docker-compose.yml` รัน Postgres 16 local
- [ ] `bun add prisma -d` + `bun add @prisma/client`
- [ ] `bunx prisma init`
- [ ] เขียน schema: `User`, `Task` (มี relation)
- [ ] `bunx prisma migrate dev --name init`
- [ ] `bunx prisma db seed` — seed data ตัวอย่าง
- [ ] สร้าง `PrismaModule` + `PrismaService` แบบ singleton
- [ ] ย้าย tasks CRUD ไปใช้ Prisma
- [ ] ทดสอบ relation query (tasks ของ user)
- [ ] **Daily Goal**: tasks CRUD ใช้ Postgres ได้สมบูรณ์

---

### Part 3 — Validation, Pipes, Filters (Day 9-10)
- [ ] `bun add class-validator class-transformer`
- [ ] เขียน DTO ทั้งหมด (CreateTaskDto, UpdateTaskDto, ฯลฯ)
- [ ] เปิด `ValidationPipe` แบบ global ใน `main.ts`
- [ ] เขียน Custom Pipe (เช่น `ParseIdPipe`)
- [ ] เขียน Global Exception Filter — error format มาตรฐาน
- [ ] เขียน Logger Interceptor (log request/response time)
- [ ] **Daily Goal**: ทุก endpoint validate input + error format สม่ำเสมอ

---

### Part 4 — Auth: JWT + RBAC (Day 11-14)
- [ ] `bun add @nestjs/passport @nestjs/jwt passport passport-jwt passport-local`
- [ ] `bun add -d @types/passport-jwt @types/passport-local`
- [ ] Hash password (ลองใช้ `Bun.password.hash` built-in ก่อน)
- [ ] Local Strategy → endpoint `POST /auth/login`
- [ ] JWT Strategy → `JwtAuthGuard`
- [ ] Refresh token (เก็บ id ใน db ก่อน, ย้ายไป Redis ใน Part 5)
- [ ] `@Roles()` decorator + `RolesGuard`
- [ ] `@CurrentUser()` decorator (custom param decorator)
- [ ] ทดสอบ flow: register → login → access protected route → refresh → logout
- [ ] **Daily Goal**: auth flow ครบ + role USER/ADMIN ใช้งานได้

---

### Part 5 — Redis + Caching (Day 15-16)
- [ ] เพิ่ม Redis ใน `docker-compose.yml`
- [ ] `bun add @nestjs/cache-manager cache-manager cache-manager-redis-yet`
- [ ] เปิด CacheInterceptor ที่ `GET /tasks`
- [ ] Custom cache key (per user)
- [ ] Invalidate cache เมื่อ mutate
- [ ] ย้าย refresh token storage ไป Redis
- [ ] `bun add @nestjs/throttler` + Redis storage
- [ ] **Daily Goal**: cache hit + rate limit ใช้งานได้

---

### Part 6 — BullMQ Background Jobs (Day 17-19)
- [ ] `bun add @nestjs/bullmq bullmq`
- [ ] เพิ่ม MailHog ใน `docker-compose.yml`
- [ ] สร้าง `notifications` queue + processor
- [ ] เมื่อสร้าง task → enqueue job ส่ง email
- [ ] ทดสอบ delayed job + retry policy
- [ ] เพิ่ม repeatable cron job (cleanup task เก่า)
- [ ] ติดตั้ง BullBoard UI สำหรับ monitor
- [ ] **Daily Goal**: ดู queue ใน BullBoard + email เด้งมาที่ MailHog

---

### Part 7 — Testing (Day 20-22)
- [ ] เข้าใจความต่างของ `bun test` vs `jest` (NestJS default ใช้ jest — แนะนำคงไว้ก่อน)
- [ ] Unit test: tasks.service กับ Prisma mock
- [ ] Unit test: auth.service
- [ ] E2E test ด้วย `supertest` + Postgres testcontainer
- [ ] เขียน test สำหรับ Guards
- [ ] ตั้ง coverage threshold ≥ 70%
- [ ] **Daily Goal**: `bun run test` + `bun run test:e2e` เขียวหมด

---

### Part 8 — Next.js Frontend (Day 23-26)
- [ ] `bun create next-app web` (เลือก App Router + TS + Tailwind)
- [ ] ตั้งค่า monorepo (workspaces ใน `package.json` root)
- [ ] เปิด CORS ฝั่ง Nest
- [ ] หน้า login → เก็บ JWT ใน httpOnly cookie ผ่าน Route Handler
- [ ] `bun add @tanstack/react-query`
- [ ] ติดตั้ง shadcn/ui (`bunx shadcn@latest init`)
- [ ] หน้า dashboard: list tasks + create form + edit/delete
- [ ] Toast notification เมื่อ mutate สำเร็จ
- [ ] **Daily Goal**: full-stack flow ใช้งานได้ end-to-end ใน browser

---

### Part 9 — Dockerize (Day 27-28)
- [ ] เขียน Multi-stage `Dockerfile` ฝั่ง api ใช้ `oven/bun:1-alpine`
- [ ] เขียน Multi-stage `Dockerfile` ฝั่ง web (Next.js standalone output)
- [ ] `.dockerignore` ครบ (`node_modules`, `.next`, `dist`, `.env`)
- [ ] ขยาย `docker-compose.yml`: api + web + postgres + redis + mailhog
- [ ] เพิ่ม healthcheck ทุก service
- [ ] ทดสอบ `docker compose up --build` แล้วเปิดเบราว์เซอร์ใช้งานได้
- [ ] **Daily Goal**: รัน production stack ได้ด้วย compose คำสั่งเดียว

---

### Part 10 — Minikube / Kubernetes (Day 29-33)
- [ ] `minikube start --cpus=4 --memory=6g --driver=docker`
- [ ] `minikube addons enable ingress`
- [ ] เขียน manifest มือ: Deployment + Service สำหรับ api และ web
- [ ] ConfigMap (config สาธารณะ) + Secret (JWT_SECRET, DB password)
- [ ] Ingress route: `task.local` → web, `api.task.local` → api
- [ ] Postgres + Redis ผ่าน Bitnami Helm chart
- [ ] Job สำหรับรัน `prisma migrate deploy` ตอน deploy
- [ ] CronJob สำหรับ cleanup
- [ ] เปิด HPA (CPU > 70% → scale)
- [ ] เปิด `minikube dashboard` ดู resource
- [ ] **Daily Goal**: ระบบทั้งหมดรันใน minikube + เข้าผ่าน hostname ได้

---

### Part 11 — CI/CD with GitHub Actions (Day 34-35)
- [ ] เขียน `.github/workflows/ci.yml`: setup-bun → install → lint → test
- [ ] Cache `~/.bun/install/cache`
- [ ] Build & push image ไป `ghcr.io` (free tier ส่วนตัว)
- [ ] ติดตั้ง `act` ทดสอบ workflow ใน local
- [ ] เพิ่ม deploy step: `minikube image load` + `kubectl set image`
- [ ] เพิ่ม branch protection + require CI pass
- [ ] **Daily Goal**: push → CI เขียว → image update ใน minikube อัตโนมัติ

---

### Part 12 — Bonus / Hero Level (เพิ่มเมื่อพร้อม)
- [ ] WebSocket Gateway (`@nestjs/websockets`) — task update real-time
- [ ] Swagger auto-doc (`@nestjs/swagger`)
- [ ] Microservice pattern (แตก worker เป็น service แยก, Redis transport)
- [ ] OpenTelemetry → Jaeger + Prometheus + Grafana ใน minikube
- [ ] Zero-downtime migration strategy
- [ ] เปลี่ยน package manager test runner ไป `bun test` ดูประสิทธิภาพ

---

## ตารางเวลาแบบสรุป

| Phase | Parts | Day | สัปดาห์ |
|---|---|---|---|
| Backend core | 0-4 | 1-14 | สัปดาห์ 1-2 |
| Infra in app | 5-7 | 15-22 | สัปดาห์ 3 |
| Full-stack | 8-9 | 23-28 | สัปดาห์ 4 |
| DevOps | 10-11 | 29-35 | สัปดาห์ 5 |
| Bonus | 12 | ตามใจ | — |

**รวม ~5 สัปดาห์** ถ้าทำ part-time วันละ 2-3 ชม.

---

## คำแนะนำสำคัญ

1. **อย่าข้าม Dependency Injection** — Express dev ส่วนใหญ่พยายามเขียน NestJS แบบ Express จะเจ็บภายหลัง
2. **ใช้ `bunx nest g` ตลอด** — generator เซต boilerplate ตามแพทเทิร์น
3. **commit ทุก Part จบ** — เห็น diff แต่ละขั้นชัดเจน
4. ดู official samples: https://github.com/nestjs/nest/tree/master/sample
5. ถ้า minikube หนักเครื่อง → ใช้ **k3d** (k3s ใน docker เบากว่า)
6. Bun + native module เจอปัญหา → fallback ไป `bun --bun=false` หรือใช้ Node.js เฉพาะคำสั่งนั้น

---

## วันนี้ต้องทำอะไร?

ดู **Part 0 — Environment Setup (Day 1)** ด้านบน → เริ่มจากติดตั้ง Bun แล้วไล่ checkbox ลงไป

เมื่อทำเสร็จแต่ละ part ให้ติ๊ก `[x]` แล้ว commit ด้วยข้อความ `chore(roadmap): complete Part N`
