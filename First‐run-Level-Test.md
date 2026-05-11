# First-Run Level Test | ทดสอบระดับครั้งแรก

The **First-Run Level Test** is the entry point for all new students. It accurately assesses their starting point on the CEFR scale (A1- to C2+) to ensure they receive "Just Right" content.

## ⚙️ Test Logic | ตรรกะการทดสอบ

### 1. Sectional Structure
The test is divided into sections corresponding to CEFR levels.
- Each section pulls **3 random questions** from our validated question bank.
- Questions are served as JSON via the `/api/v1/level-test` endpoint.

### 2. Adaptive Termination
The test follows an "Upward-only" adaptive path:
- **Pass**: If a student answers **2/3 or 3/3** correctly, they advance to the next level section.
- **Fail**: If a student answers **1/3 or 0/3**, the test terminates immediately.
- **Result**: The student's starting level is set to the last successfully completed section.

---

## 🏗 Implementation | การพัฒนา

- **Component**: `components/first-run-level-test.tsx`.
- **State**: Uses local React state and `framer-motion` for smooth transitions between questions.
- **Backend**: The `level-test-controller.ts` handles the selection of questions and the final level calculation.
- **Persistence**: Upon completion, the student's `level` and `cefrLevel` are updated in the `User` model via Prisma.

---

## 🎨 UI/UX Design

- **Styling**: Built using **Tailwind CSS** and **Shadcn UI**.
- **Progress**: A visual progress bar indicates how many levels the student has successfully cleared.
- **Mobile First**: The interface is optimized for mobile devices, as many students take the test on their phones.

---

## 🛠 Maintenance

- **Adding Questions**: New questions can be added to the database via the Admin portal. Ensure each question is tagged with the correct CEFR level.
- **XP Reward**: Students earn a small amount of XP for every correct answer during the test to jumpstart their progression.

---
*Next: [[RA-Levels]]*
