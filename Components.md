# Component Architecture | สถาปัตยกรรมคอมโพเนนต์

Reading Advantage uses a modular, feature-based component architecture built on **React 19** and **Shadcn UI**.

## 📂 Folder Structure | โครงสร้างโฟลเดอร์

### 1. `components/ui`
Base UI primitives provided by **Shadcn UI** (built on **Radix UI**). These are atomic components like Buttons, Dialogs, and Selects. They should be modified sparingly to maintain consistency.

### 2. `components/[feature]`
Domain-specific components grouped by feature (e.g., `admin`, `dashboard`, `flashcards`, `lesson`, `teacher`). This keeps related logic together and makes the codebase easier to navigate.

### 3. `components/shared`
Commonly used layouts and widgets that are shared across different routes (e.g., `app-layout.tsx`, `sidebar-goals-widget.tsx`).

### 4. `components/models`
**CRITICAL**: This folder does **NOT** contain React components. It contains **TypeScript Interfaces** and **Models** used throughout the application (e.g., `article-model.ts`, `user-activity-log-model.ts`).

---

## 🎨 Styling Patterns | รูปแบบการจัดสไตล์

- **Tailwind CSS**: Used for the majority of styling. We leverage the `cn()` utility (clsx + tailwind-merge) for conditional classes.
- **Framer Motion**: Used for smooth transitions, especially in the SRS Flashcard interface and game elements.
- **Lucide React**: Our primary icon library.

---

## 🔄 Interaction Patterns | รูปแบบการโต้ตอบ

- **Controlled vs. Uncontrolled**: We prefer **React Hook Form** with **Zod** for complex forms (found in `components/teacher`, `components/admin`).
- **State Management**:
  - **Jotai**: Used for simple, shared client state (e.g., UI toggles).
  - **Zustand**: Used for complex domain state, particularly the **Audio Player** and **Flashcard session logic**.
  - **SWR**: Used for client-side data fetching and optimistic updates.

---

## 🛠 Best Practices | แนวปฏิบัติที่ดีที่สุด

1. **Server vs. Client**: Always default to Server Components. Only add `"use client"` when you need interactivity, hooks, or browser APIs.
2. **Composition**: Favor component composition (passing `children`) over large prop-drilling configurations.
3. **Skeleton Loading**: Provide a `loading.tsx` or skeleton components for data-heavy sections like the Article Library or Student Dashboard.

---
*Next: [[Architecture]]*
