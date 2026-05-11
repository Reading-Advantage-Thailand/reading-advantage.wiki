# Architecture Overview | ภาพรวมสถาปัตยกรรม

Reading Advantage is a modern, full-stack web application built on **Next.js 15.5.7**. It follows a serverless-first approach on **Google Cloud Platform (GCP)**.

## 🏗 System Components | ส่วนประกอบของระบบ

### 1. Full-Stack Framework (Next.js 15)
The application utilizes the **App Router** (`/app`) and **Server Components** by default.
- **Data Fetching**: Performed directly in Server Components using **Prisma**. This eliminates client-side waterfalls.
- **API Routes**: Located in `app/api/v1/`. We use `next-connect` with `createEdgeRouter` to provide a clean, middleware-based API structure similar to Express.
- **Client Components**: Used for interactive features like the Audio Player, SRS Flashcards, and Arcade games.

### 2. Database Layer (PostgreSQL + Prisma)
- **Initialization**: Managed in `@/lib/prisma.ts`.
- **Connection Pooling**: Optimized for serverless environments (GCP Cloud Run) with a `connection_limit=10` and `pool_timeout=20`.
- **Global Instance**: To prevent connection exhaustion during development, the Prisma instance is attached to the `global` object.

### 3. Authentication & RBAC
A three-layered authentication and authorization system:
1.  **Identity**: Managed via **Firebase Authentication** (Google login).
2.  **Session**: Handled by **Next-Auth** (`@/lib/auth.ts`).
3.  **User Context**: The `@/lib/session.ts` file exports `getCurrentUser()`, which enriches the basic session with data from PostgreSQL (XP, Level, School, and Classroom IDs).
4.  **Middleware**: API routes are protected using `protect` and `restrictTo(Role)` middlewares defined in `@/server/controllers/auth-controller.ts`.

### 4. AI & Media Pipeline
- **Orchestration**: Managed in `server/controllers/generator-controller.ts`.
- **Text-to-Speech**: **Google Cloud TTS (Neural2)**. It generates MP3s and captures word-level timepoints for the highlighting feature.
- **Translations**: Uses `@google-cloud/translate`.
- **Content**: Generated using **OpenAI GPT-4o** via the `ai` SDK.

---

## 🔄 Core Data Flows | ผังการไหลของข้อมูลหลัก

### Secure API Request Flow
1. **Client Request**: A client component fetches data from `/api/v1/...`.
2. **Middleware**: `next-connect` runs `protect`.
3. **Session Verification**: `protect` calls `getServerSession` to verify identity.
4. **RBAC**: `restrictTo` checks if the user's role (STUDENT, TEACHER, ADMIN) is allowed.
5. **Controller**: The request is passed to a controller (e.g., `article-controller.ts`) which interacts with Prisma.
6. **Response**: A standard `NextResponse.json()` is returned.

### XP & Level Advancement
- **Event**: A user completes an activity (e.g., an MCQ quiz).
- **Log**: A POST request is sent to `/api/v1/activitylog`.
- **Logic**: The `activity-controller.ts` calculates the earned XP based on the `UserXpEarned` enum and updates the user's `xp` and `level` in the database.

---

## 🛠 File Map | แผนที่ไฟล์สำคัญ
- **`@/lib/prisma.ts`**: Database client and pooling logic.
- **`@/lib/session.ts`**: Server-side session retrieval and user enrichment.
- **`@/server/controllers/`**: Core business logic for all features.
- **`@/components/models/`**: Shared TypeScript interfaces for domain objects (Articles, Users, Activities).

---
*Next: [[Database-schema]]*
