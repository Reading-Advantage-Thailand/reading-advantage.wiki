# Getting Started | เริ่มต้นใช้งาน

Welcome to the Reading Advantage development team! This guide will help you set up your local development environment.

## 📋 Prerequisites | สิ่งที่ต้องมีก่อน
- **Node.js**: v20 or later.
- **npm**: v10 or later.
- **Docker**: Optional, but recommended for running PostgreSQL locally.
- **Git**: For version control.

## 🛠 Local Setup | การตั้งค่าในเครื่อง

### 1. Clone the Repositories
```bash
git clone https://github.com/Reading-Advantage-Thailand/reading-advantage.git
cd reading-advantage/web
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Environment Variables
Create a `.env` file in the `web` directory. You can copy the template from `.env.example`.
```bash
cp .env.example .env
```
Ensure you have the following keys (request them from the team lead):
- `DATABASE_URL`: PostgreSQL connection string.
- `NEXTAUTH_SECRET`: Random string for session encryption.
- `FIREBASE_SERVICE_ACCOUNT`: JSON for Firebase admin access.
- `OPENAI_API_KEY`: For content and question generation.
- `GOOGLE_APPLICATION_CREDENTIALS`: Path to GCP service account key.

### 4. Database Setup
We use Prisma as our ORM. Run these commands to initialize your local database:
```bash
# Generate the Prisma client
npm run db:generate

# Apply migrations to your local DB
npm run db:migrate

# (Optional) Seed the database with demo data
npm run db:seed:demo
```

### 5. Start the Development Server
```bash
npm run dev
```
The application will be available at `http://localhost:3000`.

---

## 🧪 Running Tests | การรันเทสต์
We use Jest and React Testing Library for our unit and integration tests.
```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch
```

---

## 🏗 Project Structure | โครงสร้างโปรเจกต์
- `/app`: Next.js 15 App Router (Pages, Layouts, Server Actions).
- `/components`: Reusable UI components (Shadcn UI).
- `/hooks`: Custom React hooks.
- `/lib`: Utility functions and shared logic (Prisma client, AI helpers).
- `/prisma`: Database schema and migrations.
- `/public`: Static assets (Images, Fonts).
- `/scripts`: Maintenance and backfill scripts.

---

## 🤝 Git Workflow | ขั้นตอนการใช้ Git
1. **Branching**: Create a feature branch from `main` (e.g., `feat/xp-system`).
2. **Commit**: Use descriptive commit messages.
3. **Pull Request**: Open a PR against `main`. Ensure all tests pass.
4. **Review**: Wait for at least one approval before merging.

---
*Next: [[Architecture]]*
