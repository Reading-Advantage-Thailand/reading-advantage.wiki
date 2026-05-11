# Controllers & Services | ตัวจัดการและบริการ

Reading Advantage separates request handling from business logic using a **Controller/Service** pattern within the `server/` directory.

## 🕹 Controllers (`server/controllers/`)
Controllers are responsible for handling incoming HTTP requests (via `next-connect`) and returning responses.

- **Validation**: They use Zod to validate request bodies and query parameters.
- **Security**: They apply role-based access checks (RBAC) using the `restrictTo` middleware.
- **Data Flow**: They call service methods and map the results to JSON responses.

### Example: `article-controller.ts`
Handles searching, retrieving, and deleting articles. It coordinates with the AI generation logic when a new article is requested.

---

## 🏗 Services (`server/services/`)
Services contain the core business logic that is independent of the HTTP layer.

- **Complexity**: Used for tasks that involve multiple database operations or external API calls.
- **Reusability**: Service methods can be called by both API controllers and Server Actions.

### Key Services:
- **`ai-insight-service.ts`**: Analyzes user performance data to generate personalized recommendations for students and teachers.
- **`goals-service.ts`**: Manages the logic for tracking and awarding learning goals (XP targets, reading streaks).
- **`srs-quick-actions-service.ts`**: Handles bulk operations for the Spaced Repetition System.

---

## 🤖 Utility Generators (`server/utils/generators/`)
This is a specialized sub-directory for logic related to **AI Content Creation**.

- **Responsibility**: Contains the specific prompts and Zod schemas used to generate Articles, Stories, and Questions.
- **Independence**: These utilities focus purely on the "Generation" phase, which is then called by the `generator-controller.ts`.

---

## 🛠 Design Principles | หลักการออกแบบ

1. **Fat Services, Thin Controllers**: Controllers should only handle request/response logic. All "heavy lifting" should happen in a service.
2. **Type Safety**: Use the Prisma-generated types (`@prisma/client`) to ensure consistency between the database and the code.
3. **Transaction Safety**: For operations that modify multiple tables (e.g., logging activity and awarding XP), use `prisma.$transaction`.

---
*Next: [[Architecture]]*
