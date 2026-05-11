# Reading Advantage: AI-Enhanced Language Learning | ประสบการณ์การเรียนภาษาที่เสริมด้วย AI

Welcome to the **Reading Advantage** internal wiki. This project combines the principles of **Extensive Reading** with state-of-the-art **AI technologies** to create a personalized, engaging, and effective language master platform.

ยินดีต้อนรับสู่วิกิภายในของ **Reading Advantage** โปรเจกต์นี้ผสมผสานหลักการของการ **อ่านอย่างกว้างขวาง (Extensive Reading)** เข้ากับ **เทคโนโลยี AI** ล่าสุด เพื่อสร้างแพลตฟอร์มการเรียนรู้ภาษาที่เป็นส่วนตัว น่าสนใจ และมีประสิทธิภาพ

---

## 🧭 Navigation | การนำทาง

### 🛠 For Developers | สำหรับนักพัฒนา
- **[[Getting-Started]]**: Setup your local environment and start contributing.
- **[[Architecture]]**: High-level overview of our system design and AI pipeline.
- **[[Database-schema]]**: Detailed breakdown of our Prisma models and relationships.
- **[[API-and-Server-Actions]]**: How we handle data fetching and mutations via next-connect.
- **[[Development-Guidelines]]**: Standards for Zod, State Management, and UI styling.
- **[[Deployment-CI-CD]]**: Our production pipeline and hosting on GCP.

### 🧪 Technical Deep Dives | เจาะลึกทางเทคนิค
- **[[AI-Implementation]]**: Details on our OpenAI/Google model split and Vercel AI SDK.
- **[[Components]]**: Breakdown of Shadcn usage and feature-based folder structure.
- **[[Controllers]]**: Understanding the Controller/Service separation in the backend.
- **[[Internationalization-and-localization]]**: Implementing bilingual support with next-international.
- **[[Jest-for-unit-testing]]**: Our testing strategy and patterns.
- **[[Zod-Schemas]]**: How we use Zod for validation and AI structured output.
- **[[First‐run-Level-Test]]**: Logic and implementation of the student placement test.

### 🎓 For Support & Educators | สำหรับฝ่ายสนับสนุนและผู้สอน
- **[[Support-Manual]]**: Standard operating procedures for the help desk.
- **[[Help-Desk-Scripts]]**: Bilingual templates for common user interactions.
- **[[Student-FAQ]]**: Common questions from our learners.
- **[[Teacher-FAQ]]**: Guidance for classroom management and teacher tools.
- **[[RA-Levels]]**: Understanding our 0-18 reading level system.
- **[[XP-System]]**: How gamification and progress tracking work.

---

## 🚀 Vision & Core Pillars | วิสัยทัศน์และเสาหลัก

### 📖 Student Choice | ทางเลือกของนักเรียน
The "Advantage" in our name comes from **choice**. Students decide what to read, which activities to perform, and which vocabulary to master. This autonomy is the primary driver of motivation.
"Advantage" ในชื่อของเรามาจาก **ทางเลือก** นักเรียนตัดสินใจเองว่าจะอ่านอะไร ทำกิจกรรมอะไร และจะฝึกคำศัพท์ไหน ความเป็นอิสระนี้เป็นแรงผลักดันหลักของแรงจูงใจ

### 🤖 AI-Enhanced Growth | การเติบโตที่เสริมด้วย AI
We use AI not to replace the learning process, but to remove friction.
เราใช้ AI ไม่ใช่เพื่อแทนที่กระบวนการเรียนรู้ แต่เพื่อลดอุปสรรค
- **On-demand Content:** Articles and stories generated at the perfect difficulty level.
- **Instant Support:** Context-sensitive translations, definitions, and a language chatbot.
- **Smart Feedback:** AI-generated comprehension questions and writing feedback.

### 📈 Evidence-Based Progress | ความก้าวหน้าที่อิงตามหลักฐาน
Using the **Spaced Repetition System (SRS)** and a robust **XP framework**, we ensure that learning is durable and progress is measurable.
ด้วยการใช้ **ระบบการทวนซ้ำ (SRS)** และ **โครงสร้าง XP** ที่แข็งแกร่ง เรามั่นใจว่าการเรียนรู้จะยั่งยืนและความก้าวหน้าสามารถวัดผลได้

---

## 💻 Technical Stack | เทคโนโลยีที่ใช้

- **Framework:** [Next.js 15](https://nextjs.org/) (App Router, Server Components)
- **Database:** [PostgreSQL](https://www.postgresql.org/) via [Prisma ORM](https://www.prisma.io/)
- **Auth:** [Firebase Authentication](https://firebase.google.com/products/auth) + [Next-Auth](https://next-auth.js.org/)
- **UI:** [Shadcn UI](https://ui.shadcn.com/), [Tailwind CSS](https://tailwindcss.com/), [Framer Motion](https://www.framer.com/motion/)
- **AI:** OpenAI (GPT-4o, DALL-E 3), Google Cloud (Neural2 TTS, Translate)
- **State:** [Jotai](https://jotai.org/) (Client-side), [Zustand](https://docs.pmnd.rs/zustand/) (Complex Stores)

---

## 🗺 Roadmap | แผนงาน

1.  [x] **Core Reading Engine:** Audio sync, highlighting, and translations.
2.  [x] **AI Content Pipeline:** Article and Image generation.
3.  [x] **Gamification:** XP System, Levels, and Activity tracking.
4.  [x] **Learning Tools:** SRS Flashcards (Sentences & Vocabulary).
5.  [x] **Comprehension:** AI-generated MCQ, SAQ, and LAQ.
6.  [x] **Management:** Teacher, Classroom, and School Admin portals.
7.  [ ] **Gamified World:** Interactive maps and avatar progression.
8.  [ ] **Offline Support:** PWA capabilities for low-bandwidth environments.
9.  [ ] **Running Records:** Automated reading fluency assessment.

---
*Last Updated: May 2026*
