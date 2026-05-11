# Reading Advantage Levels | ระดับของ Reading Advantage

Our leveling system is designed to provide students with content that is "just right"—challenging enough to promote growth but clear enough to prevent frustration.

## 📏 The 18-Level Scale
We use a 0-18 scale that maps directly to the **Common European Framework of Reference for Languages (CEFR)**.

| RA Level | CEFR Mapping | Complexity Description |
| :--- | :--- | :--- |
| **1 - 3** | **A1-**, **A1**, **A1+** | Beginner / Breakthrough |
| **4 - 6** | **A2-**, **A2**, **A2+** | Elementary / Waystage |
| **7 - 9** | **B1-**, **B1**, **B1+** | Intermediate / Threshold |
| **10 - 12** | **B2-**, **B2**, **B2+** | Upper Intermediate / Vantage |
| **13 - 15** | **C1-**, **C1**, **C1+** | Advanced / Effective Operational Proficiency |
| **16 - 18** | **C2-**, **C2**, **C2+** | Mastery |

---

## 🤖 The Leveling Algorithm
The level of an article is not assigned by a human; it is calculated using the `calculateLevel` function in `@/lib/calculateLevel.ts`.

### Step 1: Automated Complexity Scan
We use the `text-readability-ts` library to perform a `textStandard` scan. This looks at:
- Sentence length.
- Syllable counts per word.
- Frequency of common vs. academic vocabulary.
- Syntactic complexity.

### Step 2: Human-Adjusted Refinement
Because AI can sometimes misjudge nuance, we allow an optional "CEFR input" during generation. The algorithm then adjusts the automated score:
- If the automated score is much higher than the target, we nudge it down.
- If it is lower, we nudge it up.
- **Goal**: To ensure the final `raLevel` matches the pedagogical intent.

```typescript
// From calculateLevel.ts
const textStandard = Math.max(1, Math.min(readability.textStandard(text, true), 18));
const inputLevelNum = levels.indexOf(cefrLevelInput) + 1;

// Refinement logic
if (inputLevelNum > textStandard) {
  adjustedLevel = inputLevelNum - 1;
} else if (inputLevelNum < textStandard) {
  adjustedLevel = inputLevelNum + 1;
}
```

---

## 📈 XP Progression
As students read content at their level, they earn XP. Reaching certain XP milestones triggers a **Level Advancement**, allowing them to unlock more complex stories and articles.

- **Current Level XP values** are defined in `@/components/models/user-activity-log-model.ts`.

---
*Next: [[XP-System]]*
