# XP System & Progress Tracking | ระบบ XP และการติดตามความก้าวหน้า

Reading Advantage uses gamification to keep students engaged and provide a measurable sense of accomplishment.

## 💎 XP Award Values (ACTUAL)
XP values are defined in `@/components/models/user-activity-log-model.ts`. These represent the "Time and Effort" required for each activity.

| Activity Type | XP Awarded |
| :--- | :--- |
| **Lesson Flashcard** | 20 XP |
| **Lesson Sentence Flashcards** | 15 XP |
| **Vocabulary Flashcards** | 15 XP |
| **Sentence Flashcards** | 15 XP |
| **Article Rating** | 10 XP |
| **Chapter Rating** | 10 XP |
| **LA Question (Writing)** | 5 XP |
| **Sentence Matching** | 5 XP |
| **Vocabulary Matching** | 5 XP |
| **Sentence Ordering** | 5 XP |
| **SA Question** | 3 XP |
| **MC Question** | 2 XP |
| **Sentence Cloze Test** | 2 XP |

---

## 📝 Activity Logging Process

When a student completes an activity, the application sends a request to the **Activity API**.

### Endpoint: `POST /api/v1/activitylog`
The payload typically includes:
- `articleId` or `storyId`.
- `activityType` (from the `ActivityType` enum).
- `activityStatus` ("completed" or "in_progress").
- `xpEarned` (derived from the `UserXpEarned` enum).
- `details`: Metadata about the content (title, level, genre).

### Server-Side Processing
1.  **Verification**: The server verifies the user's session.
2.  **XP Calculation**: The `xp` field on the `User` model is incremented.
3.  **Level Check**: If the new XP total crosses a threshold, the user's `level` is updated.
4.  **Log Entry**: A record is created in the `XPLog` table for historical tracking and heatmaps.

---

## 📊 Visual Feedback
Students see their progress in real-time via the **Progress Bar** in the header (`components/progress-bar-xp.tsx`).
- **Toast Notifications**: Every time XP is awarded, a "toast" notification appears to reinforce the positive behavior.
- **Heatmaps**: Teachers can view student activity heatmaps derived from these logs.

---
*Next: [[RA-Levels]]*