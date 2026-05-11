# AI Implementation | การนำ AIมาใช้งาน

Reading Advantage integrates multiple AI services to provide content generation, real-time feedback, and media synthesis. We use the **Vercel AI SDK** (`ai` package) as our core orchestration layer.

## 🤖 Model Split | การแบ่งหน้าที่ของโมเดล
We use different models optimized for specific tasks:

- **Article & Story Generation**: **Google Gemini 1.5 Pro** (via Vertex AI or AI SDK). Chosen for its large context window and strong creative writing capabilities.
- **Chatbots & Insights**: **OpenAI GPT-4o-mini**. Used for the article chatbot and personalized student/teacher insights due to its speed and cost-effectiveness.
- **Image Generation**: **OpenAI DALL-E 3**. Generates cover art for all articles and story chapters.
- **Speech Synthesis**: **Google Cloud Text-to-Speech (Neural2)**. Generates high-quality audio and returns word-level timepoints for synchronization.

---

## 🏗 Key Patterns | รูปแบบหลัก

### 1. Structured Output with Zod
We use `generateObject` to ensure the AI returns data that perfectly matches our database schema.
```typescript
// server/utils/generators/article-generator.ts
const { object } = await generateObject({
  model: google("gemini-1.5-pro"),
  schema: articleSchema, // Zod schema
  prompt: "Generate an article about...",
});
```

### 2. Context-Aware Chatbots
Our chatbots do **not** use the OpenAI Assistants API. Instead, we use standard chat completions with rich system prompts that include the full article context.
- Logic found in: `server/controllers/assistant-controller.ts`.

### 3. Media Enrichment
Content generation is a multi-step pipeline:
1. **Text**: Generate article body and metadata.
2. **Audio**: Call Google TTS to generate the MP3 and timepoints.
3. **Image**: Call DALL-E 3 for the cover image.
4. **Prisma**: Save everything to PostgreSQL in a single transaction.

---

## 🛠 File Map | แผนที่ไฟล์
- **`server/controllers/generator-controller.ts`**: Main orchestrator for content creation.
- **`server/utils/generators/`**: Specialized logic for articles, stories, and questions.
- **`server/services/ai-insight-service.ts`**: Logic for generating performance-based recommendations.
- **`utils/openai.ts`**: Configuration for OpenAI models and SDK.

---
*Next: [[Architecture]]*
