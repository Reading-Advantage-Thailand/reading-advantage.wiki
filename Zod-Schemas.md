# Introduction to Zod in Our Next.js 14 App
# การแนะนำ Zod ในแอป Next.js 14 ของเรา

Welcome to our Next.js 14 project! As we build our application using TypeScript and the App Router, we've chosen Zod as our schema declaration and validation library. Zod provides a powerful, type-safe way to define and validate data shapes throughout our application. By leveraging Zod, we can ensure data integrity, improve developer experience, and catch potential errors early in the development process. In this project, you'll see Zod used for validating API inputs, form data, and configuration objects. Its seamless integration with TypeScript means we get excellent autocompletion and type inference, making our development process more efficient and our code more robust. As you work on different parts of the application, familiarize yourself with Zod's syntax and features – it will be a crucial tool in our development toolkit.

ยินดีต้อนรับสู่โปรเจกต์ Next.js 14 ของเรา! ในขณะที่เราสร้างแอปพลิเคชันของเราโดยใช้ TypeScript และ App Router เราได้เลือก Zod เป็นไลบรารีสำหรับการประกาศและตรวจสอบความถูกต้องของสคีมา Zod มอบวิธีที่ทรงพลังและปลอดภัยด้านประเภทในการกำหนดและตรวจสอบรูปแบบข้อมูลตลอดทั้งแอปพลิเคชันของเรา ด้วยการใช้ประโยชน์จาก Zod เราสามารถรับรองความสมบูรณ์ของข้อมูล ปรับปรุงประสบการณ์ของนักพัฒนา และตรวจจับข้อผิดพลาดที่อาจเกิดขึ้นในช่วงต้นของกระบวนการพัฒนา ในโปรเจกต์นี้ คุณจะเห็น Zod ถูกใช้สำหรับการตรวจสอบอินพุต API ข้อมูลฟอร์ม และออบเจ็กต์การกำหนดค่า การผสานรวมอย่างราบรื่นกับ TypeScript หมายความว่าเราได้รับการเติมคำอัตโนมัติและการอนุมานประเภทที่ยอดเยี่ยม ทำให้กระบวนการพัฒนาของเรามีประสิทธิภาพมากขึ้นและโค้ดของเรามีความแข็งแกร่งมากขึ้น ขณะที่คุณทำงานในส่วนต่างๆ ของแอปพลิเคชัน โปรดทำความคุ้นเคยกับไวยากรณ์และคุณสมบัติของ Zod – มันจะเป็นเครื่องมือสำคัญในชุดเครื่องมือการพัฒนาของเรา

## Examples of Zod Usage in API Development
## ตัวอย่างการใช้ Zod ในการพัฒนา API

### 1. Defining Request Body Schema
### 1. การกำหนดสคีมาของ Request Body

When creating API routes, we use Zod to define and validate the expected request body structure. Here's an example:

เมื่อสร้างเส้นทาง API เราใช้ Zod เพื่อกำหนดและตรวจสอบโครงสร้างของ request body ที่คาดหวัง นี่คือตัวอย่าง:

```typescript
import { z } from 'zod';
import { NextResponse } from 'next/server';

// Define the schema for the request body
// กำหนดสคีมาสำหรับ request body
const createUserSchema = z.object({
  username: z.string().min(3).max(20),
  email: z.string().email(),
  age: z.number().int().positive().optional(),
});

// In your API route handler (e.g., app/api/users/route.ts)
// ในตัวจัดการเส้นทาง API ของคุณ (เช่น app/api/users/route.ts)
export async function POST(request: Request) {
  try {
    const body = await request.json();
    const validatedData = createUserSchema.parse(body);
    
    // Process the validated data...
    // ประมวลผลข้อมูลที่ผ่านการตรวจสอบแล้ว...
    
    return NextResponse.json({ message: 'User created successfully' }, { status: 201 });
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json({ errors: error.errors }, { status: 400 });
    }
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

### 2. Validating Query Parameters
### 2. การตรวจสอบพารามิเตอร์ของ Query

Zod can also be used to validate query parameters in GET requests:

Zod ยังสามารถใช้เพื่อตรวจสอบพารามิเตอร์ของ query ในคำขอ GET ได้:

```typescript
import { z } from 'zod';
import { NextRequest, NextResponse } from 'next/server';

const searchParamsSchema = z.object({
  page: z.string().regex(/^\d+$/).transform(Number).optional().default('1'),
  limit: z.string().regex(/^\d+$/).transform(Number).optional().default('10'),
});

// In your API route handler (e.g., app/api/products/route.ts)
// ในตัวจัดการเส้นทาง API ของคุณ (เช่น app/api/products/route.ts)
export async function GET(request: NextRequest) {
  try {
    const { searchParams } = new URL(request.url);
    const validatedParams = searchParamsSchema.parse(Object.fromEntries(searchParams));
    
    // Use validatedParams.page and validatedParams.limit for pagination
    // ใช้ validatedParams.page และ validatedParams.limit สำหรับการแบ่งหน้า
    
    return NextResponse.json({ /* your response data */ });
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json({ errors: error.errors }, { status: 400 });
    }
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

### 3. Validating API Responses
### 3. การตรวจสอบการตอบกลับของ API

We can also use Zod to validate responses from external APIs:

เราสามารถใช้ Zod เพื่อตรวจสอบการตอบกลับจาก API ภายนอกได้ด้วย:

```typescript
import { z } from 'zod';

const userResponseSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.string().email(),
  isActive: z.boolean(),
});

async function fetchUser(id: number) {
  const response = await fetch(`https://api.example.com/users/${id}`);
  const data = await response.json();
  
  try {
    const validatedUser = userResponseSchema.parse(data);
    return validatedUser;
  } catch (error) {
    if (error instanceof z.ZodError) {
      console.error('API response validation failed:', error.errors);
      throw new Error('Invalid API response');
    }
    throw error;
  }
}

// Usage in an API route or server component
// การใช้งานในเส้นทาง API หรือคอมโพเนนต์เซิร์ฟเวอร์
export async function GET(request: NextRequest) {
  try {
    const user = await fetchUser(1);
    return NextResponse.json(user);
  } catch (error) {
    return NextResponse.json({ error: 'Failed to fetch user' }, { status: 500 });
  }
}
```

These examples demonstrate how Zod can be integrated into our Next.js 14 app for API route development and calls. By using Zod, we ensure type safety, improve error handling, and provide clear contracts for our API interactions.

ตัวอย่างเหล่านี้แสดงให้เห็นว่า Zod สามารถถูกรวมเข้ากับแอป Next.js 14 ของเราสำหรับการพัฒนาเส้นทาง API และการเรียกใช้ได้อย่างไร ด้วยการใช้ Zod เรารับรองความปลอดภัยด้านประเภท ปรับปรุงการจัดการข้อผิดพลาด และให้สัญญาที่ชัดเจนสำหรับการโต้ตอบกับ API ของเรา