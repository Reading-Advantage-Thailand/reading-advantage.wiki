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

Here is the bilingual English/Thai documentation based on the original content:

---

# **Zod & React Hook Form: A Comprehensive Guide for Beginning Developers**  

# **Zod & React Hook Form: คู่มือฉบับสมบูรณ์สำหรับนักพัฒนามือใหม่**

---

## **Introduction**  
## **บทนำ**

In the realm of web development, robust form handling and data validation are paramount to ensuring the integrity and security of your applications. Zod, a powerful TypeScript-first schema validation library, combined with React Hook Form, a streamlined form management solution, offers an elegant and efficient approach to tackle these challenges. This training document will equip you with the knowledge and skills to harness the synergy of these tools, empowering you to build reliable and user-friendly forms.  
ในการพัฒนาเว็บ ความสามารถในการจัดการฟอร์มและการตรวจสอบความถูกต้องของข้อมูลอย่างมีประสิทธิภาพเป็นสิ่งสำคัญมากเพื่อให้มั่นใจในความสมบูรณ์และความปลอดภัยของแอปพลิเคชันของคุณ Zod ซึ่งเป็นไลบรารีสำหรับตรวจสอบสคีมาที่เน้น TypeScript และ React Hook Form ซึ่งเป็นโซลูชันสำหรับการจัดการฟอร์มอย่างมีประสิทธิภาพ ช่วยให้คุณสามารถจัดการกับความท้าทายเหล่านี้ได้อย่างง่ายดาย คู่มือนี้จะช่วยให้คุณมีความรู้และทักษะในการใช้เครื่องมือเหล่านี้เพื่อสร้างฟอร์มที่เชื่อถือได้และใช้งานง่าย

---

### **I. Understanding the Fundamentals**  
### **I. ทำความเข้าใจพื้นฐาน**

**Zod: The Foundation of Data Validation**  
**Zod: รากฐานของการตรวจสอบความถูกต้องของข้อมูล**

Zod acts as the bedrock of your validation strategy by providing a declarative way to define schemas that meticulously describe the structure and constraints of your data. It seamlessly integrates with TypeScript, offering static type checking during development and robust runtime validation to safeguard your application against unexpected data.  
Zod เป็นรากฐานสำคัญสำหรับกลยุทธ์การตรวจสอบความถูกต้องของข้อมูล โดยให้วิธีการประกาศที่ชัดเจนในการกำหนดสคีมาที่บรรยายโครงสร้างและข้อจำกัดของข้อมูลของคุณอย่างละเอียด นอกจากนี้ Zod ยังผสานเข้ากับ TypeScript อย่างลงตัว โดยให้การตรวจสอบประเภทแบบสแตติกในระหว่างการพัฒนาและการตรวจสอบความถูกต้องในระหว่างการทำงาน เพื่อปกป้องแอปพลิเคชันของคุณจากข้อมูลที่ไม่คาดคิด

**React Hook Form: Streamlining Form Management**  
**React Hook Form: การจัดการฟอร์มอย่างมีประสิทธิภาพ**

React Hook Form revolutionizes the way you manage forms in React applications. It eliminates the complexities of manual state management and validation, fostering a more declarative and maintainable approach. By integrating with Zod, React Hook Form empowers you to leverage the power of schemas to validate your form data with ease.  
React Hook Form ปฏิวัติวิธีการจัดการฟอร์มในแอปพลิเคชัน React โดยขจัดความซับซ้อนในการจัดการสถานะและการตรวจสอบความถูกต้องแบบเดิม ๆ ออกไป ทำให้คุณสามารถใช้วิธีการที่ประกาศและดูแลรักษาง่ายขึ้น เมื่อรวมกับ Zod แล้ว React Hook Form จะช่วยให้คุณสามารถใช้พลังของสคีมาในการตรวจสอบความถูกต้องของข้อมูลฟอร์มได้อย่างง่ายดาย

---

### **II. Setting Up Your Development Environment**  
### **II. การตั้งค่าสภาพแวดล้อมการพัฒนา**

**Installing Zod and React Hook Form**  
**การติดตั้ง Zod และ React Hook Form**

Begin by installing the essential dependencies using your preferred package manager:  
เริ่มต้นด้วยการติดตั้งไลบรารีที่จำเป็นโดยใช้ตัวจัดการแพ็คเกจที่คุณชื่นชอบ:

```bash
npm install zod react-hook-form @hookform/resolvers
```

**Project Initialization**  
**การเริ่มต้นโครงการ**

Create a new Next.js application to serve as the foundation for your form development:  
สร้างแอปพลิเคชัน Next.js ใหม่เพื่อใช้เป็นพื้นฐานสำหรับการพัฒนาฟอร์มของคุณ:

```bash
npx create-next-app@latest
```

Choose a descriptive name for your project, such as "React Hook Form," and follow the prompts to configure your project settings.  
เลือกชื่อที่บ่งบอกถึงโครงการของคุณ เช่น "React Hook Form" และทำตามคำแนะนำเพื่อกำหนดค่าโครงการของคุณ

**Form Structure**  
**โครงสร้างฟอร์ม**

To streamline the initial form creation process, consider utilizing AI tools like ChatGPT to generate a basic React form structure. Include essential fields such as `username`, `email`, and `password`, and leverage Tailwind CSS for styling.  
เพื่อให้กระบวนการสร้างฟอร์มเริ่มต้นเป็นไปอย่างราบรื่น ลองใช้เครื่องมือ AI เช่น ChatGPT เพื่อสร้างโครงสร้างฟอร์ม React แบบพื้นฐาน โดยรวมฟิลด์ที่จำเป็น เช่น `username`, `email`, และ `password` และใช้ Tailwind CSS ในการจัดแต่งรูปแบบ

**TypeScript Integration**  
**การรวม TypeScript**

Convert the generated JavaScript form code to TypeScript to harness the benefits of static type checking and prevent potential runtime errors.  
แปลงโค้ดฟอร์ม JavaScript ที่สร้างขึ้นให้เป็น TypeScript เพื่อใช้ประโยชน์จากการตรวจสอบประเภทแบบสแตติกและป้องกันข้อผิดพลาดที่อาจเกิดขึ้นในระหว่างการทำงาน

---

### **III. Mastering Client-Side Validation with Zod**  
### **III. เชี่ยวชาญการตรวจสอบความถูกต้องฝั่งลูกค้าด้วย Zod**

**Enabling Client-Side Interactivity**  
**เปิดใช้งานการโต้ตอบฝั่งลูกค้า**

Transform server components into client components using the `use client` directive to enable real-time interactions and validations within your form.  
เปลี่ยนคอมโพเนนต์เซิร์ฟเวอร์เป็นคอมโพเนนต์ฝั่งลูกค้าโดยใช้คำสั่ง `use client` เพื่อเปิดใช้งานการโต้ตอบและการตรวจสอบความถูกต้องแบบเรียลไทม์ภายในฟอร์มของคุณ

**Defining Client Actions**  
**การกำหนดการทำงานฝั่งลูกค้า**

Create a client action function that encapsulates the logic for handling form interactions on the client-side. Pass this function to the `action` attribute of your form to trigger it upon submission or other relevant events.  
สร้างฟังก์ชันการทำงานฝั่งลูกค้าที่ครอบคลุมตรรกะในการจัดการการโต้ตอบของฟอร์มในฝั่งลูกค้า ส่งฟังก์ชันนี้ไปยังแอตทริบิวต์ `action` ของฟอร์มของคุณเพื่อให้ฟังก์ชันนี้ทำงานเมื่อส่งฟอร์มหรือเหตุการณ์ที่เกี่ยวข้องอื่น ๆ

**Implementing Validation Logic**  
**การใช้งานตรรกะการตรวจสอบความถูกต้อง**

Within the client action:  
ภายในการทำงานฝั่งลูกค้า:

1. **Data Object Construction:** Construct a new data object that represents the values entered into the form fields.  
   **การสร้างวัตถุข้อมูล:** สร้างวัตถุข้อมูลใหม่ที่แทนค่าที่ป้อนในฟิลด์ของฟอร์ม
2. **Zod Schema Definition:** Craft a Zod schema that meticulously outlines the expected structure, data types, and validation rules for your form data. For instance, you might define a schema that ensures the `username` is a string with a minimum length, the `email` adheres to a valid email format, and the `password` meets specific complexity requirements.  
   **การกำหนดสคีมา Zod:** กำหนดสคีมา Zod ที่ระบุโครงสร้าง ประเภทข้อมูล และกฎการตรวจสอบความถูกต้องของข้อมูลฟอร์มของคุณอย่างละเอียด ตัวอย่างเช่น คุณอาจกำหนดสคีมาที่ทำให้แน่ใจว่า `username` เป็นสตริงที่มีความยาวขั้นต่ำ `email` อยู่ในรูปแบบอีเมลที่ถูกต้อง และ `password` มีความซับซ้อนตามข้อกำหนดที่กำหนดไว้
3. **Data Validation:** Employ Zod's `safeParse` method to validate the constructed data object against the defined schema. This method provides a convenient way to handle validation errors without throwing exceptions.  
   **การตรวจสอบความถูกต้องของข้อมูล:** ใช้เมธอด `safeParse` ของ Zod ในการตรวจสอบความถูกต้องของวัตถุข้อมูลที่สร้างขึ้นกับสคีมาที่กำหนดไว้ เมธอดนี้ให้วิธีที่สะดวกในการจัดการกับข้อผิดพลาดในการตรวจสอบความถูกต้องโดยไม่ทำให้เกิดข้อยกเว้น
4. **Error Handling:** If validation fails, extract the error details from the `result.error.issues` property and present them to the user through informative toast notifications. These notifications should clearly indicate the specific fields that require correction and the nature of the validation errors.  
   **การจัดการข้อผิดพลาด:** หากการตรวจสอบความถูกต้องล้มเหลว ให้ดึงรายละเอียดข้อผิดพลาดจากคุณสมบัติ `result.error.issues` และแสดงให้ผู้ใช้เห็นผ่านการแจ้ง

เตือน toast ที่ให้ข้อมูล การแจ้งเตือนเหล่านี้ควรระบุฟิลด์เฉพาะที่ต้องแก้ไขและลักษณะของข้อผิดพลาดในการตรวจสอบความถูกต้องอย่างชัดเจน
5. **Server Action Invocation:** If validation succeeds, invoke the corresponding server action, passing the validated data (`result.data`) to the server for further processing, such as database storage or API interactions.  
   **การเรียกใช้การทำงานฝั่งเซิร์ฟเวอร์:** หากการตรวจสอบความถูกต้องสำเร็จ ให้เรียกใช้การทำงานฝั่งเซิร์ฟเวอร์ที่สอดคล้องกัน โดยส่งข้อมูลที่ผ่านการตรวจสอบแล้ว (`result.data`) ไปยังเซิร์ฟเวอร์เพื่อประมวลผลเพิ่มเติม เช่น การเก็บในฐานข้อมูลหรือการโต้ตอบกับ API

---

### **IV. Ensuring Data Integrity with Server-Side Validation**  
### **IV. การรักษาความสมบูรณ์ของข้อมูลด้วยการตรวจสอบความถูกต้องฝั่งเซิร์ฟเวอร์**

**Schema Centralization**  
**การรวมศูนย์สคีมา**

Establish a dedicated `lib` folder within your project to centralize and organize your Zod schemas and any associated TypeScript types. This promotes code reusability and maintainability, facilitating efficient schema management across your application.  
สร้างโฟลเดอร์ `lib` ภายในโครงการของคุณเพื่อรวมศูนย์และจัดระเบียบสคีมา Zod และประเภท TypeScript ที่เกี่ยวข้องทั้งหมด การทำเช่นนี้ช่วยให้การเขียนโค้ดสามารถนำกลับมาใช้ใหม่ได้และดูแลรักษาง่าย ส่งเสริมการจัดการสคีมาในแอปพลิเคชันของคุณอย่างมีประสิทธิภาพ

**Server-Side Validation**  
**การตรวจสอบความถูกต้องฝั่งเซิร์ฟเวอร์**

Within your server action:  
ภายในการทำงานฝั่งเซิร์ฟเวอร์ของคุณ:

1. **Data Sanitization:** Treat incoming data from the client as `unknown` to enforce strict validation and prevent potential security vulnerabilities.  
   **การล้างข้อมูล:** ปฏิบัติต่อข้อมูลที่มาจากลูกค้าเป็น `unknown` เพื่อบังคับให้มีการตรวจสอบความถูกต้องอย่างเข้มงวดและป้องกันช่องโหว่ด้านความปลอดภัยที่อาจเกิดขึ้น
2. **Schema Validation:** Apply the same Zod schema used for client-side validation to rigorously validate the incoming data on the server. This dual-layer validation approach ensures data integrity and consistency across both the client and server environments.  
   **การตรวจสอบสคีมา:** ใช้สคีมา Zod เดียวกันกับที่ใช้ในการตรวจสอบความถูกต้องฝั่งลูกค้าเพื่อทำการตรวจสอบความถูกต้องของข้อมูลที่เข้ามาในเซิร์ฟเวอร์อย่างเข้มงวด วิธีการตรวจสอบความถูกต้องแบบสองชั้นนี้ช่วยให้มั่นใจในความสมบูรณ์และความสม่ำเสมอของข้อมูลทั้งในฝั่งลูกค้าและเซิร์ฟเวอร์
3. **Error Handling:** If server-side validation fails, construct and return an error object to the client, encapsulating the relevant error details. This allows you to provide meaningful feedback to the user and guide them towards correcting the invalid input.  
   **การจัดการข้อผิดพลาด:** หากการตรวจสอบความถูกต้องฝั่งเซิร์ฟเวอร์ล้มเหลว ให้สร้างและส่งคืนวัตถุข้อผิดพลาดไปยังลูกค้า โดยครอบคลุมรายละเอียดข้อผิดพลาดที่เกี่ยวข้อง วิธีนี้ช่วยให้คุณสามารถให้ข้อเสนอแนะแก่ผู้ใช้และแนะนำพวกเขาในการแก้ไขข้อมูลที่ไม่ถูกต้อง

**Client-Side Error Display:**  
**การแสดงข้อผิดพลาดฝั่งลูกค้า:**

In your client action, check for any errors returned from the server. If errors are present, utilize toast notifications to display them to the user in a clear and user-friendly manner.  
ในฟังก์ชันการทำงานฝั่งลูกค้าของคุณ ให้ตรวจสอบว่ามีข้อผิดพลาดใด ๆ ที่ส่งคืนจากเซิร์ฟเวอร์หรือไม่ หากมีข้อผิดพลาด ให้ใช้การแจ้งเตือน toast เพื่อแสดงข้อผิดพลาดให้ผู้ใช้เห็นในลักษณะที่ชัดเจนและเป็นมิตรกับผู้ใช้

---

### **V. Integrating Zod with React Hook Form**  
### **V. การรวม Zod เข้ากับ React Hook Form**

**Installation**  
**การติดตั้ง**

Install the necessary dependencies for React Hook Form and its Zod resolver:  
ติดตั้งไลบรารีที่จำเป็นสำหรับ React Hook Form และ Zod resolver:

```bash
npm i react-hook-form @hookform/resolvers
```

**Form Component Enhancement**  
**การปรับปรุงคอมโพเนนต์ฟอร์ม**

Within your form component:  
ภายในคอมโพเนนต์ฟอร์มของคุณ:

1. **Import and Setup:** Import the `useForm` hook and the `SubmitHandler` type from `react-hook-form`. Additionally, import the `zodResolver` from `@hookform/resolvers/zod`.  
   **การนำเข้าและการตั้งค่า:** นำเข้า `useForm` hook และประเภท `SubmitHandler` จาก `react-hook-form` นอกจากนี้ให้นำเข้า `zodResolver` จาก `@hookform/resolvers/zod`
2. **`useForm` Hook:** Utilize the `useForm` hook, providing the Zod schema you defined earlier to the `resolver` option. This seamlessly integrates Zod's validation capabilities into React Hook Form.  
   **`useForm` Hook:** ใช้ `useForm` hook โดยให้สคีมา Zod ที่คุณกำหนดไว้ก่อนหน้านี้กับตัวเลือก `resolver` วิธีนี้จะผสานความสามารถในการตรวจสอบความถูกต้องของ Zod เข้ากับ React Hook Form อย่างลงตัว
3. **Destructuring:** Destructure essential properties like `register`, `handleSubmit`, and `formState` from the `useForm` return value. These properties will be instrumental in managing form state, handling submission, and accessing validation errors.  
   **การสลายโครงสร้าง:** สลายโครงสร้างคุณสมบัติที่จำเป็น เช่น `register`, `handleSubmit` และ `formState` จากค่าที่คืนมาของ `useForm` คุณสมบัติเหล่านี้จะมีบทบาทสำคัญในการจัดการสถานะฟอร์ม การจัดการการส่งฟอร์ม และการเข้าถึงข้อผิดพลาดในการตรวจสอบความถูกต้อง
4. **Input Registration:** Employ the `register` function to connect your form inputs to the corresponding fields in the Zod schema. This establishes a link between your form elements and the validation rules defined in the schema.  
   **การลงทะเบียนอินพุต:** ใช้ฟังก์ชัน `register` เพื่อเชื่อมโยงอินพุตฟอร์มของคุณกับฟิลด์ที่สอดคล้องกันในสคีมา Zod วิธีนี้จะสร้างการเชื่อมต่อระหว่างองค์ประกอบฟอร์มของคุณและกฎการตรวจสอบความถูกต้องที่กำหนดไว้ในสคีมา
5. **Submission Handling:** Pass the `handleSubmit` function to your form's `onSubmit` handler. This function will be invoked when the form is submitted, triggering the validation process and, if successful, executing your custom submission logic.  
   **การจัดการการส่งฟอร์ม:** ส่งฟังก์ชัน `handleSubmit` ไปยังตัวจัดการ `onSubmit` ของฟอร์มของคุณ ฟังก์ชันนี้จะถูกเรียกใช้เมื่อฟอร์มถูกส่ง ซึ่งจะเริ่มกระบวนการตรวจสอบความถูกต้อง และหากสำเร็จ จะดำเนินการตรรกะการส่งแบบกำหนดเองของคุณ
6. **`onSubmit` Function:** Define an `onSubmit` function that adheres to the `SubmitHandler` type. This function will receive the validated form data as its argument, allowing you to perform actions like sending the data to an API or updating your application's state.  
   **ฟังก์ชัน `onSubmit`:** กำหนดฟังก์ชัน `onSubmit` ที่ปฏิบัติตามประเภท `SubmitHandler` ฟังก์ชันนี้จะได้รับข้อมูลฟอร์มที่ผ่านการตรวจสอบความถูกต้องเป็นอาร์กิวเมนต์ ซึ่งช่วยให้คุณสามารถดำเนินการต่างๆ เช่น ส่งข้อมูลไปยัง API หรืออัปเดตสถานะของแอปพลิเคชันของคุณได้
7. **Error Access:** Access validation errors using the `formState.errors` object. This object provides detailed information about any validation failures, enabling you to display informative error messages to the user.  
   **การเข้าถึงข้อผิดพลาด:** เข้าถึงข้อผิดพลาดในการตรวจสอบความถูกต้องโดยใช้วัตถุ `formState.errors` วัตถุนี้ให้ข้อมูลรายละเอียดเกี่ยวกับความล้มเหลวในการตรวจสอบความถูกต้อง ทำให้คุณสามารถแสดงข้อความข้อผิดพลาดที่ให้ข้อมูลแก่ผู้ใช้ได้
8. **Form Validation Status:** Optionally, utilize the `formState.isValid` property to check if the entire form is currently valid. This can be useful for enabling or disabling the submit button based on the validation status.  
   **สถานะการตรวจสอบความถูกต้องของฟอร์ม:** ใช้คุณ

สมบัติ `formState.isValid` เพื่อตรวจสอบว่าฟอร์มทั้งหมดถูกต้องในขณะนี้หรือไม่ ซึ่งอาจมีประโยชน์ในการเปิดหรือปิดการใช้งานปุ่มส่งตามสถานะการตรวจสอบความถูกต้อง
9. **Manual Validation Trigger:** Implement the `trigger` function to manually trigger validation for specific fields or the entire form. This allows you to provide immediate feedback to the user as they interact with the form.  
   **การเรียกใช้การตรวจสอบความถูกต้องด้วยตนเอง:** ใช้ฟังก์ชัน `trigger` เพื่อเรียกใช้การตรวจสอบความถูกต้องด้วยตนเองสำหรับฟิลด์เฉพาะหรือฟอร์มทั้งหมด วิธีนี้ช่วยให้คุณสามารถให้ข้อเสนอแนะแก่ผู้ใช้ได้ทันทีในขณะที่พวกเขาโต้ตอบกับฟอร์ม

---

### **VI. Advanced Zod Techniques and Best Practices**  
### **VI. เทคนิคขั้นสูงและแนวปฏิบัติที่ดีที่สุดของ Zod**

**Schema Refinement & Transformation:**  
**การปรับแต่งและการเปลี่ยนแปลงสคีมา:**

Zod offers a rich set of methods to refine and transform your data during validation. Explore techniques like:  
Zod มีชุดเมธอดที่หลากหลายสำหรับการปรับแต่งและการเปลี่ยนแปลงข้อมูลของคุณในระหว่างการตรวจสอบความถูกต้อง ลองสำรวจเทคนิคต่างๆ เช่น:

* **`min()`, `max()`, `email()`, `url()`:** Apply common validation rules to strings, numbers, and other data types.  
   **`min()`, `max()`, `email()`, `url()`:** ใช้กฎการตรวจสอบความถูกต้องทั่วไปกับสตริง ตัวเลข และประเภทข้อมูลอื่น ๆ
* **`default()`:** Set default values for optional fields, ensuring a consistent data structure.  
   **`default()`:** ตั้งค่ามาตรฐานสำหรับฟิลด์ที่เลือกได้ เพื่อให้มั่นใจในโครงสร้างข้อมูลที่สม่ำเสมอ
* **`literal()`:** Enforce specific values for certain fields, enhancing data integrity.  
   **`literal()`:** บังคับให้ใช้ค่าที่เฉพาะเจาะจงสำหรับฟิลด์บางฟิลด์ เพื่อเสริมสร้างความสมบูรณ์ของข้อมูล
* **`z.enum()` or `z.nativeEnum()`:** Define enums to restrict values to a predefined set of options.  
   **`z.enum()` หรือ `z.nativeEnum()`:** กำหนด enums เพื่อจำกัดค่าตามชุดตัวเลือกที่กำหนดไว้ล่วงหน้า
* **`refine()`:** Implement custom validation logic for more complex scenarios, tailoring validation to your specific requirements.  
   **`refine()`:** ใช้ตรรกะการตรวจสอบความถูกต้องแบบกำหนดเองสำหรับสถานการณ์ที่ซับซ้อนมากขึ้น โดยปรับการตรวจสอบให้เหมาะกับความต้องการเฉพาะของคุณ

**Complex Data Structures:**  
**โครงสร้างข้อมูลที่ซับซ้อน:**

Zod provides robust support for handling complex data structures. Learn how to:  
Zod มีการสนับสนุนที่แข็งแกร่งสำหรับการจัดการโครงสร้างข้อมูลที่ซับซ้อน เรียนรู้วิธีการ:

* **`z.object()`:** Define schemas for objects, specifying the types and validations for each property.  
   **`z.object()`:** กำหนดสคีมาสำหรับออบเจ็กต์ โดยระบุประเภทและการตรวจสอบความถูกต้องสำหรับแต่ละพร็อพเพอร์ตี้
* **`shape`, `partial`, `pick`, `omit`, `extend`, `merge`:** Manipulate and combine object schemas to create flexible and reusable validation structures.  
   **`shape`, `partial`, `pick`, `omit`, `extend`, `merge`:** จัดการและรวมสคีมาออบเจ็กต์เพื่อสร้างโครงสร้างการตรวจสอบที่ยืดหยุ่นและนำกลับมาใช้ใหม่ได้
* **`z.array()`, `nonempty`, `min`, `max`, `length`:** Validate arrays, ensuring they meet specific criteria such as minimum and maximum lengths.  
   **`z.array()`, `nonempty`, `min`, `max`, `length`:** ตรวจสอบความถูกต้องของอาร์เรย์เพื่อให้มั่นใจว่าตรงตามเกณฑ์เฉพาะ เช่น ความยาวขั้นต่ำและสูงสุด
* **`z.tuple()`:** Define tuples, which are fixed-length arrays with specific types for each element, ideal for representing structured data like coordinates.  
   **`z.tuple()`:** กำหนดทูเพิลซึ่งเป็นอาร์เรย์ที่มีความยาวคงที่พร้อมประเภทเฉพาะสำหรับแต่ละองค์ประกอบ เหมาะอย่างยิ่งสำหรับการแสดงข้อมูลเชิงโครงสร้าง เช่น พิกัด
* **`z.union()`:** Create union types that allow a field to accept values from multiple different types, providing flexibility in data handling.  
   **`z.union()`:** สร้างประเภท union ที่อนุญาตให้ฟิลด์รับค่าจากหลายประเภทที่แตกต่างกัน ทำให้การจัดการข้อมูลมีความยืดหยุ่น
* **`z.discriminatedUnion()`:** Define discriminated unions, which are unions with a common discriminator field, enabling efficient type narrowing and validation.  
   **`z.discriminatedUnion()`:** กำหนด discriminated unions ซึ่งเป็น unions ที่มีฟิลด์ตัวแยกประเภททั่วไป ช่วยให้การจำกัดประเภทและการตรวจสอบความถูกต้องมีประสิทธิภาพ
* **`z.record()`:** Define records, which are objects with flexible keys but consistent value types, suitable for scenarios where key names are dynamic.  
   **`z.record()`:** กำหนด records ซึ่งเป็นออบเจ็กต์ที่มีคีย์ที่ยืดหยุ่นแต่มีประเภทค่าที่สอดคล้องกัน เหมาะสำหรับสถานการณ์ที่ชื่อคีย์มีความยืดหยุ่น
* **`z.map()`:** Define maps, which are collections of key-value pairs with specific types for both keys and values.  
   **`z.map()`:** กำหนด maps ซึ่งเป็นชุดของคู่คีย์และค่าโดยมีประเภทที่เฉพาะเจาะจงสำหรับทั้งคีย์และค่า
* **`z.set()`:** Define sets, which are collections of unique values, ensuring data uniqueness.  
   **`z.set()`:** กำหนด sets ซึ่งเป็นชุดของค่าที่ไม่ซ้ำกัน เพื่อให้มั่นใจในความไม่ซ้ำกันของข้อมูล
* **`z.promise()`:** Validate promises and their resolved values, ensuring asynchronous operations return data that adheres to your schema.  
   **`z.promise()`:** ตรวจสอบความถูกต้องของ promises และค่าที่แก้ไขแล้ว เพื่อให้แน่ใจว่าการดำเนินการแบบอะซิงโครนัสจะส่งคืนข้อมูลที่สอดคล้องกับสคีมาของคุณ

---

### **VII. Enhancing User Experience with Error Handling**  
### **VII. การปรับปรุงประสบการณ์ของผู้ใช้ด้วยการจัดการข้อผิดพลาด**

**Custom Error Messages:**  
**ข้อความข้อผิดพลาดที่กำหนดเอง:**

Craft informative and user-friendly error messages directly within your Zod schema definitions. This empowers you to provide clear guidance to users on how to correct invalid input.  
สร้างข้อความข้อผิดพลาดที่ให้ข้อมูลและเป็นมิตรกับผู้ใช้โดยตรงภายในการกำหนดสคีมา Zod ของคุณ วิธีนี้ช่วยให้คุณสามารถให้คำแนะนำที่ชัดเจนแก่ผู้ใช้เกี่ยวกับวิธีแก้ไขการป้อนข้อมูลที่ไม่ถูกต้อง

**`zod-error` Library:**  
**ไลบรารี `zod-error`:**

For even more streamlined and user-centric error handling, leverage the `zod-error` library. Install it using:  
สำหรับการจัดการข้อผิดพลาดที่เป็นระเบียบและเน้นผู้ใช้มากยิ่งขึ้น ใช้ไลบรารี `zod-error` ติดตั้งโดยใช้คำสั่ง:

```bash
npm i zod-error
```

Import the `fromZodError` function and utilize it to convert Zod's detailed error objects into simpler, more readable representations that can be easily presented to users.  
นำเข้า `fromZodError` ฟังก์ชันและใช้เพื่อแปลงวัตถุข้อผิดพลาดรายละเอียดของ Zod ให้เป็นรูปแบบที่ง่ายขึ้นและอ่านง่ายขึ้น ซึ่งสามารถนำเสนอให้ผู้ใช้ได้อย่างง่ายดาย

---

### **VIII. Optimizing Performance and User Experience**  
### **VIII. การเพิ่มประสิทธิภาพและประสบการณ์ของผู้ใช้**

**Toast Notifications:**  
**การแจ้งเตือน Toast:**

Integrate the `Toaster` component from the `react-hot-toast` library into your application's layout file. This enables you to display concise and visually appealing toast notifications to provide feedback to users, including validation errors, success messages, and other relevant information.  
ผสานรวมคอมโพเนนต์ `Toaster` จากไลบรารี `react-hot-toast` เข้ากับไฟล์เลย์เอาต์ของแอปพลิเคชันของคุณ วิธีนี้ช่วยให้คุณสามารถแสดงการแจ้งเตือน toast ที่

กระชับและน่าสนใจเพื่อให้ข้อเสนอแนะแก่ผู้ใช้ รวมถึงข้อผิดพลาดในการตรวจสอบความถูกต้อง ข้อความความสำเร็จ และข้อมูลที่เกี่ยวข้องอื่นๆ

**Error Handling and Resilience:**  
**การจัดการข้อผิดพลาดและความยืดหยุ่น:**

Embrace robust error handling practices by wrapping database operations and other critical server-side logic within `try...catch` blocks. This ensures that potential errors are gracefully handled, preventing application crashes and providing a seamless user experience.  
ยอมรับแนวทางปฏิบัติในการจัดการข้อผิดพลาดที่แข็งแกร่งโดยการใช้บล็อก `try...catch` กับการดำเนินการฐานข้อมูลและตรรกะที่สำคัญของฝั่งเซิร์ฟเวอร์ วิธีนี้จะช่วยให้ข้อผิดพลาดที่อาจเกิดขึ้นได้รับการจัดการอย่างดี ป้องกันไม่ให้แอปพลิเคชันล่ม และมอบประสบการณ์การใช้งานที่ราบรื่นให้กับผู้ใช้

**Performance Monitoring:**  
**การตรวจสอบประสิทธิภาพ:**

Utilize React DevTools to gain insights into your application's performance by monitoring and analyzing component re-renders. Identify potential bottlenecks and areas for optimization, particularly in relation to form handling and validation.  
ใช้ React DevTools เพื่อรับข้อมูลเชิงลึกเกี่ยวกับประสิทธิภาพของแอปพลิเคชันของคุณโดยการตรวจสอบและวิเคราะห์การเรนเดอร์ใหม่ของคอมโพเนนต์ ระบุคอขวดที่อาจเกิดขึ้นและพื้นที่ที่ต้องการการเพิ่มประสิทธิภาพ โดยเฉพาะในส่วนของการจัดการฟอร์มและการตรวจสอบความถูกต้อง

**React Hook Form Efficiency:**  
**ประสิทธิภาพของ React Hook Form:**

Showcase the performance benefits of React Hook Form by demonstrating how it minimizes unnecessary re-renders compared to manual state management techniques like `useState`. This efficiency translates to a smoother and more responsive user experience, especially in complex forms with numerous fields and validations.  
แสดงประโยชน์ด้านประสิทธิภาพของ React Hook Form โดยสาธิตวิธีการลดการเรนเดอร์ที่ไม่จำเป็นเมื่อเปรียบเทียบกับเทคนิคการจัดการสถานะแบบเดิม ๆ เช่น `useState` ประสิทธิภาพนี้แปลว่าเป็นประสบการณ์การใช้งานที่ราบรื่นและตอบสนองมากขึ้น โดยเฉพาะในฟอร์มที่ซับซ้อนซึ่งมีหลายฟิลด์และการตรวจสอบความถูกต้องหลายจุด

---

**Conclusion**  
**สรุป**

Zod and React Hook Form, when combined, offer a powerful and streamlined approach to form handling and data validation in TypeScript-based React applications. By mastering the concepts and techniques outlined in this training document, you'll be well-equipped to build robust, user-friendly, and performant forms that enhance the overall experience for your users. Remember to explore the official Zod documentation for further insights and advanced features, and continue to practice and experiment with these tools to solidify your understanding and expertise.  
เมื่อรวมกันแล้ว Zod และ React Hook Form จะให้วิธีการจัดการฟอร์มและการตรวจสอบความถูกต้องของข้อมูลในแอปพลิเคชัน React ที่ใช้ TypeScript อย่างมีประสิทธิภาพและเป็นระเบียบ เมื่อคุณเข้าใจแนวคิดและเทคนิคที่อธิบายไว้ในเอกสารการฝึกอบรมนี้ คุณจะมีความพร้อมในการสร้างฟอร์มที่แข็งแกร่ง ใช้งานง่าย และมีประสิทธิภาพ ซึ่งจะช่วยเพิ่มประสบการณ์โดยรวมของผู้ใช้ของคุณ อย่าลืมสำรวจเอกสาร Zod อย่างเป็นทางการเพื่อรับข้อมูลเชิงลึกและคุณสมบัติขั้นสูงเพิ่มเติม และฝึกฝนและทดลองใช้เครื่องมือเหล่านี้ต่อไปเพื่อเสริมความเข้าใจและความเชี่ยวชาญของคุณ

**Key Takeaways**  
**ข้อสรุปสำคัญ**

- Zod provides both compile-time type checking and runtime validation, ensuring data integrity.  
  Zod ให้การตรวจสอบประเภทแบบ compile-time และการตรวจสอบความถูกต้องในระหว่างการทำงาน เพื่อให้มั่นใจในความสมบูรณ์ของข้อมูล
- Schemas define the structure and validation rules for your data.  
  สคีมากำหนดโครงสร้างและกฎการตรวจสอบความถูกต้องสำหรับข้อมูลของคุณ
- TypeScript types can be inferred directly from Zod schemas.  
  ประเภท TypeScript สามารถอนุมานได้โดยตรงจากสคีมา Zod
- Zod integrates seamlessly with React Hook Form using the `zodResolver`.  
  Zod ผสานเข้ากับ React Hook Form ได้อย่างลงตัวโดยใช้ `zodResolver`
- The `trigger` function enables proactive validation and error display.  
  ฟังก์ชัน `trigger` ช่วยให้การตรวจสอบความถูกต้องและการแสดงข้อผิดพลาดเป็นไปอย่างกระตือรือร้น
- Custom error messages and the `zod-error` library enhance user experience.  
  ข้อความข้อผิดพลาดที่กำหนดเองและไลบรารี `zod-error` ช่วยปรับปรุงประสบการณ์ของผู้ใช้
- Toast notifications provide informative feedback to users.  
  การแจ้งเตือน toast ให้ข้อเสนอแนะแก่ผู้ใช้อย่างชัดเจน
- `try...catch` blocks ensure robust error handling.  
  บล็อก `try...catch` ช่วยให้การจัดการข้อผิดพลาดมีความแข็งแกร่ง
- React Hook Form optimizes performance by minimizing re-renders.  
  React Hook Form เพิ่มประสิทธิภาพโดยการลดการเรนเดอร์ซ้ำ
- Continuous learning and practice are essential for mastering these tools and building exceptional forms.  
  การเรียนรู้และฝึกฝนอย่างต่อเนื่องเป็นสิ่งสำคัญในการเข้าใจเครื่องมือเหล่านี้และสร้างฟอร์มที่ยอดเยี่ยม

---