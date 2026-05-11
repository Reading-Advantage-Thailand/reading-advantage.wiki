# Data Validation with Zod | การตรวจสอบข้อมูลด้วย Zod

**Zod** is our primary tool for schema declaration and validation. It is used pervasively across the stack to ensure data integrity.

## 🏗 Key Usage Areas | พื้นที่การใช้งานหลัก

### 1. API & Server Actions
All external inputs (request bodies, query params, form data) must be validated using a Zod schema before processing. This prevents SQL injection and malformed data from reaching Prisma.

### 2. AI Structured Output
We use Zod schemas in conjunction with the **Vercel AI SDK (`generateObject`)** to force AI models to return data in a specific JSON format.
- **Location**: AI schemas are typically found in `server/utils/generators/`.

### 3. Frontend Form Validation
Combined with **React Hook Form**, Zod provides real-time validation and error messaging for users.
- **Pattern**: We use `@hookform/resolvers/zod`.

---

## 🛠 Shared Schemas | สคีมาที่ใช้ร่วมกัน
Commonly used schemas are co-located in the feature directories or within specialized utility files to be shared between the client and server.

```typescript
// Example: Article Schema
import { z } from "zod";

export const articleSchema = z.object({
  title: z.string().min(3),
  passage: z.string().min(100),
  raLevel: z.number().int().min(1).max(18),
  genre: z.string(),
  subgenre: z.string().optional(),
});

// Infer TypeScript type from schema
export type ArticleInput = z.infer<typeof articleSchema>;
```

---

## ✅ Best Practices | แนวปฏิบัติที่ดีที่สุด

1. **Infer Types**: Always use `z.infer<typeof schema>` to generate TypeScript types from your schemas. This ensures your types and validation logic are never out of sync.
2. **Safe Parsing**: Prefer `.safeParse()` over `.parse()` in Server Actions to handle validation errors gracefully without crashing the process.
3. **Descriptive Errors**: Use `.min(1, { message: "Required" })` to provide user-friendly error messages that can be translated.
4. **Co-location**: Keep schemas as close as possible to the code that uses them. If a schema is used in both a Server Action and a Form component, move it to a shared `schemas/` file.

---
*Next: [[Architecture]]*
