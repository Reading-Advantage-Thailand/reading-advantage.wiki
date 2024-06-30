# Server Actions: Patterns and Conventions
# Server Actions: รูปแบบและข้อตกลง

## 1. File Structure and Naming
## 1. โครงสร้างไฟล์และการตั้งชื่อ

- Place server actions in a dedicated `/actions` directory at the root of your project.
- วาง server actions ไว้ในไดเรกทอรี `/actions` ที่กำหนดไว้ที่รากของโปรเจกต์ของคุณ

- Use descriptive names for action files, e.g., `userActions.ts`, `postActions.ts`.
- ใช้ชื่อที่อธิบายได้สำหรับไฟล์ action เช่น `userActions.ts`, `postActions.ts`

- Each file should export one or more related actions.
- แต่ละไฟล์ควร export หนึ่งหรือหลาย actions ที่เกี่ยวข้องกัน

Example / ตัวอย่าง:
```
/actions
  userActions.ts
  postActions.ts
  commentActions.ts
```

## 2. Action Definition
## 2. การกำหนด Action

- Use the `actionClient` from next-safe-action to define actions.
- ใช้ `actionClient` จาก next-safe-action เพื่อกำหนด actions

- Always include a Zod schema for input validation.
- รวม Zod schema สำหรับการตรวจสอบ input เสมอ

- Use clear, descriptive names for actions.
- ใช้ชื่อที่ชัดเจนและอธิบายได้สำหรับ actions

Example / ตัวอย่าง:
```typescript
export const createUser = actionClient
  .schema(userSchema)
  .action(async ({ parsedInput }) => {
    // Implementation
    // การดำเนินการ
  });
```

## 3. Error Handling
## 3. การจัดการข้อผิดพลาด

- Use structured error responses.
- ใช้การตอบสนองข้อผิดพลาดแบบมีโครงสร้าง

- Categorize errors (e.g., validation, database, authorization).
- จัดหมวดหมู่ข้อผิดพลาด (เช่น การตรวจสอบ, ฐานข้อมูล, การอนุญาต)

- Include error codes for easier client-side handling.
- รวมรหัสข้อผิดพลาดเพื่อให้จัดการง่ายขึ้นในฝั่งไคลเอนต์

Example / ตัวอย่าง:
```typescript
if (userExists) {
  return { error: { type: "DUPLICATE_USER", message: "User already exists" } };
}
```

## 4. Authentication and Authorization
## 4. การพิสูจน์ตัวตนและการอนุญาต

- Use middleware for consistent auth checks across actions.
- ใช้ middleware สำหรับการตรวจสอบการพิสูจน์ตัวตนที่สอดคล้องกันในทุก actions

- Include user context in action implementations where necessary.
- รวมบริบทของผู้ใช้ในการดำเนินการของ action เมื่อจำเป็น

## 5. Database Operations
## 5. การดำเนินการกับฐานข้อมูล

- Use a consistent pattern for database interactions within actions.
- ใช้รูปแบบที่สอดคล้องกันสำหรับการโต้ตอบกับฐานข้อมูลภายใน actions

- Consider creating a separate layer for database operations if complexity increases.
- พิจารณาสร้างเลเยอร์แยกสำหรับการดำเนินการกับฐานข้อมูลหากความซับซ้อนเพิ่มขึ้น

## 6. Input and Output Types
## 6. ประเภทของ Input และ Output

- Define clear input and output types for each action.
- กำหนดประเภทของ input และ output ที่ชัดเจนสำหรับแต่ละ action

- Use TypeScript's infer types from Zod schemas where possible.
- ใช้การอนุมานประเภทของ TypeScript จาก Zod schemas เมื่อเป็นไปได้

Example / ตัวอย่าง:
```typescript
type CreateUserInput = z.infer<typeof userSchema>;
type CreateUserOutput = { userId: string } | { error: { type: string, message: string } };
```

## 7. Client-Side Usage
## 7. การใช้งานฝั่งไคลเอนต์

- Use `useAction` hook from next-safe-action for basic operations.
- ใช้ `useAction` hook จาก next-safe-action สำหรับการดำเนินการพื้นฐาน

- Use `useOptimisticAction` for operations requiring immediate UI updates.
- ใช้ `useOptimisticAction` สำหรับการดำเนินการที่ต้องการการอัปเดต UI ทันที

- Handle loading, success, and error states consistently.
- จัดการสถานะการโหลด, ความสำเร็จ, และข้อผิดพลาดอย่างสอดคล้อง

## 8. Testing
## 8. การทดสอบ

- Write unit tests for individual actions.
- เขียนการทดสอบหน่วยสำหรับแต่ละ action

- Include integration tests that cover the full client-server interaction.
- รวมการทดสอบการบูรณาการที่ครอบคลุมการโต้ตอบระหว่างไคลเอนต์และเซิร์ฟเวอร์อย่างเต็มรูปแบบ

## 9. Documentation
## 9. เอกสารประกอบ

- Include JSDoc comments for each action, describing its purpose, inputs, and outputs.
- รวมความคิดเห็น JSDoc สำหรับแต่ละ action, อธิบายวัตถุประสงค์, inputs, และ outputs

- Maintain a central list of all actions for easy reference.
- รักษารายการกลางของ actions ทั้งหมดเพื่อการอ้างอิงที่ง่าย

## 10. Performance Considerations
## 10. การพิจารณาด้านประสิทธิภาพ

- Use `useOptimisticAction` for operations where immediate UI feedback is crucial.
- ใช้ `useOptimisticAction` สำหรับการดำเนินการที่ต้องการการตอบสนอง UI ทันทีที่สำคัญ

- Consider caching strategies for frequently accessed data.
- พิจารณากลยุทธ์การแคชสำหรับข้อมูลที่เข้าถึงบ่อย

## 11. Migration Strategy
## 11. กลยุทธ์การย้าย

- Maintain a checklist of API routes to be migrated.
- รักษารายการตรวจสอบของเส้นทาง API ที่จะย้าย

- Document any API routes that need to coexist with server actions, and the reasons why.
- บันทึกเส้นทาง API ใดๆ ที่ต้องอยู่ร่วมกับ server actions และเหตุผลว่าทำไม

## 12. Versioning and Backwards Compatibility
## 12. การกำหนดเวอร์ชันและความเข้ากันได้กับรุ่นก่อนหน้า

- If external services depend on your API, consider versioning your actions or maintaining parallel API routes.
- หากบริการภายนอกขึ้นอยู่กับ API ของคุณ ให้พิจารณาการกำหนดเวอร์ชันของ actions หรือรักษาเส้นทาง API แบบขนาน

Remember to revisit and update these conventions as you progress through the migration. Your team may discover new patterns or best practices specific to your application's needs.

อย่าลืมทบทวนและปรับปรุงข้อตกลงเหล่านี้เมื่อคุณดำเนินการย้ายไปข้างหน้า ทีมของคุณอาจค้นพบรูปแบบใหม่หรือแนวทางปฏิบัติที่ดีที่สุดเฉพาะสำหรับความต้องการของแอปพลิเคชันของคุณ