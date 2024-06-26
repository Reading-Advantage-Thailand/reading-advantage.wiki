### บทนำเกี่ยวกับ Vercel AI SDK

Vercel AI SDK เป็นเครื่องมือที่ทรงพลังที่ช่วยให้นักพัฒนาสามารถรวมโมเดลภาษาขนาดใหญ่ (LLMs) เข้าไปในแอปพลิเคชันของตนได้อย่างง่ายดาย SDK นี้ช่วยให้คุณสามารถมุ่งเน้นไปที่การสร้างฟีเจอร์ AI ที่มีคุณภาพสูง โดยไม่ต้องเสียเวลากับรายละเอียดทางเทคนิคที่ซับซ้อน

#### ฟังก์ชันหลักของ AI SDK

1. **generateText**: สร้างข้อความและเรียกใช้งานเครื่องมือ เหมาะสำหรับงานที่ไม่ต้องมีการโต้ตอบ เช่น การเขียนอีเมล หรือการสรุปหน้าเว็บ
2. **streamText**: สตรีมข้อความและเรียกใช้งานเครื่องมือ เหมาะสำหรับกรณีการใช้งานแบบโต้ตอบ เช่น แชทบอท และการสตรีมเนื้อหาแบบเรียลไทม์
3. **generateObject**: สร้างข้อมูลที่มีโครงสร้างตามสคีมาของ Zod เหมาะสำหรับการสกัดข้อมูล การสร้างข้อมูลสังเคราะห์ หรือการจำแนกข้อมูล
4. **streamObject**: สตรีมข้อมูลที่มีโครงสร้าง เหมาะสำหรับการสร้าง UI แบบไดนามิกในแบบเรียลไทม์ร่วมกับ React Server Components

#### ตัวอย่างการใช้งาน

**การสร้างข้อความด้วย OpenAI**

```javascript
import { generateText } from "ai";
import { openai } from "@ai-sdk/openai";

const { text } = await generateText({
  model: openai("gpt-4-turbo"),
  prompt: "ความรักคืออะไร?"
});

console.log(text);
```

**การสร้างข้อมูลที่มีโครงสร้าง**

```javascript
import { generateObject } from 'ai';
import { z } from 'zod';

const { object } = await generateObject({
  model: yourModel,
  schema: z.object({
    recipe: z.object({
      name: z.string(),
      ingredients: z.array(
        z.object({
          name: z.string(),
          amount: z.string(),
        }),
      ),
      steps: z.array(z.string()),
    }),
  }),
  prompt: 'สร้างสูตรลาซานญ่า',
});

console.log(object);
```

### การย้ายจาก OpenAI API ไปยัง Vercel AI SDK

#### 1. ติดตั้ง Vercel AI SDK

ติดตั้ง Vercel AI SDK และแพ็กเกจผู้ให้บริการที่จำเป็น

```bash
npm install @ai-sdk/core @ai-sdk/openai
```

#### 2. อัพเดตคำสั่ง Import

แทนที่คำสั่งนำเข้า OpenAI API ที่มีอยู่ด้วยการนำเข้า Vercel AI SDK

**ก่อนหน้า:**

```javascript
const { Configuration, OpenAIApi } = require("openai");
```

**หลังจาก:**

```javascript
import { generateText, generateObject } from "ai";
import { openai } from "@ai-sdk/openai";
```

#### 3. กำหนดค่า OpenAI Provider

เริ่มต้นผู้ให้บริการ OpenAI โดยใช้ Vercel AI SDK

**ก่อนหน้า:**

```javascript
const configuration = new Configuration({
  apiKey: process.env.OPENAI_API_KEY,
});
const openai = new OpenAIApi(configuration);
```

**หลังจาก:**

```javascript
const openaiProvider = openai({
  apiKey: process.env.OPENAI_API_KEY,
});
```

#### 4. แทนที่การเรียก API

แทนที่การเรียก OpenAI API โดยตรงด้วยการเรียก Vercel AI SDK

**ก่อนหน้า:**

```javascript
const response = await openai.createCompletion({
  model: "text-davinci-003",
  prompt: "Generate a list of vocabulary from the following passage...",
  max_tokens: 100,
});
const text = response.data.choices[0].text;
```

**หลังจาก:**

```javascript
const { text } = await generateText({
  model: openaiProvider("text-davinci-003"),
  prompt: "Generate a list of vocabulary from the following passage...",
  maxTokens: 100,
});
```

#### 5. การจัดการกรณีใช้งานที่ซับซ้อน

หากแอปพลิเคชันของคุณมีการโต้ตอบที่ซับซ้อน เช่น การสร้างข้อมูลที่มีโครงสร้าง ให้แทนที่การเรียกใช้งานตามด้านล่าง

**ก่อนหน้า:**

```javascript
const response = await openai.createCompletion({
  model: "text-davinci-003",
  prompt: "Generate a structured list of vocabulary...",
  max_tokens: 100,
});
const data = JSON.parse(response.data.choices[0].text);
```

**หลังจาก:**

```javascript
import { z } from 'zod';

const vocabularySchema = z.array(
  z.object({
    word: z.string(),
    definition: z.string(),
  })
);

const { object: vocabularyList } = await generateObject({
  model: openaiProvider("text-davinci-003"),
  schema: vocabularySchema,
  prompt: "Generate a structured list of vocabulary...",
  maxTokens: 100,
});
```

#### 6. อัพเดต Environment Variables

ตรวจสอบให้แน่ใจว่า environment variables ของคุณถูกตั้งค่าอย่างถูกต้อง Vercel AI SDK จะต้องการเข้าถึง API keys เดียวกัน

**.env**

```plaintext
OPENAI_API_KEY=your-openai-api-key
```

#### 7. ทดสอบและตรวจสอบ

ทดสอบแอปพลิเคชันอย่างละเอียดเพื่อให้แน่ใจว่าการเรียก SDK ใหม่ทำงานได้ตามคาด ตรวจสอบความแตกต่างในผลลัพธ์เมื่อเทียบกับการเรียก OpenAI API โดยตรง

### ตัวอย่างการแปลง

**ก่อนหน้า:**

```javascript
// Function to generate text with OpenAI
async function generateText(prompt) {
  const response = await openai.createCompletion({
    model: "text-davinci-003",
    prompt,
    max_tokens: 150,
  });
  return response.data.choices[0].text.trim();
}

// API route handler
app.post("/api/generate", async (req, res) => {
  const { prompt } = req.body;
  try {
    const generatedText = await generateText(prompt);
    res.json({ text: generatedText });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

**หลังจาก:**

```javascript
import { generateText } from "ai";
import { openai } from "@ai-sdk/openai";

// Initialize OpenAI provider
const openaiProvider = openai({
  apiKey: process.env.OPENAI_API_KEY,
});

// Function to generate text with Vercel AI SDK
async function generateTextWithSDK(prompt) {
  const { text } = await generateText({
    model: openaiProvider("text-davinci-003"),
    prompt,
    maxTokens: 150,
  });
  return text.trim();
}

// API route handler
app.post("/api/generate", async (req, res) => {
  const { prompt } = req.body;
  try {
    const generatedText = await generateTextWithSDK(prompt);
    res.json({ text: generatedText });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

โดยการปฏิบัติตามขั้นตอนเหล่านี้ ทีมพัฒนาของคุณจะสามารถเปลี่ยนจากการใช้ OpenAI API โดยตรงไปใช้ Vercel AI SDK ได้อย่างราบรื่น ซึ่งจะช่วยให้การรวม LLM เข้ากับแอปพลิเคชันของคุณเป็นเรื่องง่ายขึ้นและสามารถสลับผู้ให้บริการได้อย่างสะดวกมากขึ้น

Converting your application from direct OpenAI API calls to using the Vercel AI SDK involves several steps. Below is a detailed guide to help your developers transition smoothly.

### 1. Install the Vercel AI SDK

First, ensure you have the Vercel AI SDK and the necessary provider packages installed.

```bash
npm install @ai-sdk/core @ai-sdk/openai
```

### 2. Update Import Statements

Replace any existing OpenAI API client import statements with the Vercel AI SDK imports.

**Before:**

```javascript
const { Configuration, OpenAIApi } = require("openai");
```

**After:**

```javascript
import { generateText, generateObject } from "ai";
import { openai } from "@ai-sdk/openai";
```

### 3. Configure the OpenAI Provider

Initialize the OpenAI provider using the Vercel AI SDK.

**Before:**

```javascript
const configuration = new Configuration({
  apiKey: process.env.OPENAI_API_KEY,
});
const openai = new OpenAIApi(configuration);
```

**After:**

```javascript
const openaiProvider = openai({
  apiKey: process.env.OPENAI_API_KEY,
});
```

### 4. Replace API Calls

Replace direct OpenAI API calls with Vercel AI SDK calls.

**Before:**

```javascript
const response = await openai.createCompletion({
  model: "text-davinci-003",
  prompt: "Generate a list of vocabulary from the following passage...",
  max_tokens: 100,
});
const text = response.data.choices[0].text;
```

**After:**

```javascript
const { text } = await generateText({
  model: openaiProvider("text-davinci-003"),
  prompt: "Generate a list of vocabulary from the following passage...",
  maxTokens: 100,
});
```

### 5. Handling Complex Use Cases

If your application involves more complex interactions like structured data generation, replace those calls accordingly.

**Before:**

```javascript
const response = await openai.createCompletion({
  model: "text-davinci-003",
  prompt: "Generate a structured list of vocabulary...",
  max_tokens: 100,
});
const data = JSON.parse(response.data.choices[0].text);
```

**After:**

```javascript
import { z } from 'zod';

const vocabularySchema = z.array(
  z.object({
    word: z.string(),
    definition: z.string(),
  })
);

const { object: vocabularyList } = await generateObject({
  model: openaiProvider("text-davinci-003"),
  schema: vocabularySchema,
  prompt: "Generate a structured list of vocabulary...",
  maxTokens: 100,
});
```

### 6. Update Environment Variables

Ensure that your environment variables are configured correctly. The Vercel AI SDK will need access to the same API keys.

**.env**

```plaintext
OPENAI_API_KEY=your-openai-api-key
```

### 7. Test and Validate

Thoroughly test the application to ensure the new SDK calls are working as expected. Check for any discrepancies in the responses compared to the direct OpenAI API calls.

### Example Transformation

Here is a more detailed example to illustrate the transition:

**Before:**

```javascript
// Function to generate text with OpenAI
async function generateText(prompt) {
  const response = await openai.createCompletion({
    model: "text-davinci-003",
    prompt,
    max_tokens: 150,
  });
  return response.data.choices[0].text.trim();
}

// API route handler
app.post("/api/generate", async (req, res) => {
  const { prompt } = req.body;
  try {
    const generatedText = await generateText(prompt);
    res.json({ text: generatedText });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

**After:**

```javascript
import { generateText } from "ai";
import { openai } from "@ai-sdk/openai";

// Initialize OpenAI provider
const openaiProvider = openai({
  apiKey: process.env.OPENAI_API_KEY,
});

// Function to generate text with Vercel AI SDK
async function generateTextWithSDK(prompt) {
  const { text } = await generateText({
    model: openaiProvider("text-davinci-003"),
    prompt,
    maxTokens: 150,
  });
  return text.trim();
}

// API route handler
app.post("/api/generate", async (req, res) => {
  const { prompt } = req.body;
  try {
    const generatedText = await generateTextWithSDK(prompt);
    res.json({ text: generatedText });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

### Conclusion

By following these steps, your developers can transition from direct OpenAI API calls to using the Vercel AI SDK. This change not only standardizes interactions with various AI models but also simplifies switching between different providers, offering greater flexibility and scalability for your application.