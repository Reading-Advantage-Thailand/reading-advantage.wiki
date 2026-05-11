# Database Schema | สคีมาฐานข้อมูล

Reading Advantage uses **PostgreSQL** as its primary database, managed through **Prisma ORM**. Below is a logical grouping of our core data models.

## 👤 User & Identity | ผู้ใช้และตัวตน
- **User**: The central model. Stores profile info, `xp`, `level`, `cefrLevel`, and `role` (USER, STUDENT, TEACHER, ADMIN).
- **Account / Session**: Next-Auth tables for managing social logins and active sessions.
- **School**: Represents an educational institution. Linked to Users and Classrooms.
- **License**: Manages subscription access for Schools or Individual users.

## 📚 Content Models | โมเดลเนื้อหา
- **Article**: Standalone reading content. Stores `passage`, `translatedPassage` (Json), `raLevel`, and `audioUrl`.
- **Story**: A collection of **Chapters**.
- **Chapter**: A single unit of a Story. Similar to an Article but linked to a parent Story.
- **MultipleChoiceQuestion / ShortAnswerQuestion / LongAnswerQuestion**: Linked to either an Article or a Chapter. Stores the prompt, options, and correct answers.

## 📈 Learning & Progress | การเรียนรู้และความก้าวหน้า
- **UserActivity**: Tracks interactive sessions (e.g., "Reading an article", "Answering questions"). Used for analytics.
- **XPLog**: Records every instance of XP earned. Linked to `User` and `ActivityType`.
- **UserWordRecord / UserSentenceRecord**: Stores saved vocabulary and sentences. Includes **SRS** fields (e.g., `difficulty`, `due`, `stability`, `state`) using the **ts-fsrs** algorithm.
- **LessonRecord**: A 14-phase state tracker for the core reading curriculum.

## 🏫 Classroom & Assignments | ห้องเรียนและการมอบหมายงาน
- **Classroom**: Groups students and teachers together. Managed via `classCode`.
- **Assignment**: A task created by a teacher for a classroom (linked to an Article).
- **StudentAssignment**: Tracks an individual student's status (`NOT_STARTED`, `IN_PROGRESS`, `COMPLETED`) and `score` for a specific Assignment.
- **AssignmentNotification**: Tracks whether a student has been notified of a new task.

## 🤖 AI & Insights | AI และข้อมูลเชิงลึก
- **AIInsight**: Generated recommendations or alerts for students/teachers based on performance data.
- **AIInsightCache**: Optimization table to store expensive AI computations.
- **LearningGoal**: User-defined or system-assigned targets (e.g., "Read 5 articles this week").

---

## 🛠 Enums | ประเภทข้อมูลคงที่
We use several Enums to ensure data integrity:
- **Role**: `USER`, `STUDENT`, `TEACHER`, `ADMIN`, `SYSTEM`.
- **ActivityType**: `ARTICLE_READ`, `MC_QUESTION`, `LEVEL_TEST`, etc.
- **Status**: `NOT_STARTED`, `IN_PROGRESS`, `COMPLETED`.
- **GoalType**: `XP_TOTAL`, `READING_TIME`, `VOCABULARY`, etc.

---
*For the full technical definition, refer to `/web/prisma/schema.prisma` in the repository.*
