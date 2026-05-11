# Development Guidelines | แนวทางการพัฒนา

Consistency is key to a maintainable codebase. Please follow these patterns when contributing to Reading Advantage.

## 🛡 Data Validation (Zod)
We use **Zod** for all data boundaries: API requests, Server Action inputs, and Environment Variables.

### Pattern: Schema Co-location
Define your Zod schemas in a dedicated file (e.g., `/lib/schemas/auth.ts`) so they can be reused on both the client and server.

```typescript
// /lib/schemas/article.ts
import { z } from 'zod';

export const articleCreateSchema = z.object({
  title: z.string().min(5),
  passage: z.string().min(100),
  raLevel: z.number().min(0).max(18),
});
```

### Pattern: Safe Parsing
Always use `.safeParse()` in Server Actions to handle errors gracefully without throwing.

---

## ⚡ Data Mutations (Server Actions)
Prefer **Server Actions** over API Routes for all user-initiated data changes.

- **Security**: Always check user sessions and roles inside the action.
- **Feedback**: Return a standard response object `{ success: boolean, data?: any, error?: string }`.
- **Validation**: Use Zod to validate the `formData` or arguments.

```typescript
'use server'

export async function awardXP(amount: number) {
  const session = await getServerSession();
  if (!session) return { success: false, error: 'Unauthorized' };
  
  // Logic to update Prisma...
  return { success: true };
}
```

---

## 🧠 State Management
We use a hybrid approach to state:

1. **Server State**: Managed by Next.js (Server Components) and **SWR** (for client-side polling/caching).
2. **Local Component State**: React `useState`.
3. **Global UI State**: **Jotai**. Best for small, independent pieces of state (e.g., "Is the chatbot drawer open?").
4. **Complex Domain State**: **Zustand**. Used for the Audio Player, Flashcard session logic, and complex builders.

---

## 🎨 UI & Styling
- **Shadcn UI**: Our base component library. Do not re-invent common components (Buttons, Dialogs, Selects).
- **Vanilla CSS / Tailwind**: Use Tailwind for layout and spacing. For complex animations or unique styles, use standard CSS modules.
- **Accessibility**: Ensure all interactive elements have proper ARIA labels and keyboard navigation support.

---

## 🐞 Error Handling & Logging
- **User-Facing**: Use the `toast()` function from `sonner` to provide immediate feedback.
- **Server-Side**: Use a centralized logger (e.g., `lib/logger.ts`) to track critical failures.
- **Graceful Degradation**: If an AI service (like TTS) fails, ensure the article is still readable without audio.

---
*Next: [[API-and-Server-Actions]]*
