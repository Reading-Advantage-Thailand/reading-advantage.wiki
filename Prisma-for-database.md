# Prisma Guide for Next.js 14
# คู่มือ Prisma สำหรับ Next.js 14

## Introduction to Prisma
## การแนะนำ Prisma

Prisma is a next-generation Object-Relational Mapping (ORM) tool that simplifies database operations in Node.js and TypeScript applications. It consists of three main components:

Prisma เป็นเครื่องมือ Object-Relational Mapping (ORM) รุ่นถัดไปที่ช่วยทำให้การดำเนินการกับฐานข้อมูลในแอปพลิเคชัน Node.js และ TypeScript ง่ายขึ้น มันประกอบด้วยสามส่วนหลัก:

1. **Prisma Client**: An auto-generated, type-safe query builder for Node.js & TypeScript.
   **Prisma Client**: เครื่องมือสร้างคิวรีที่สร้างขึ้นโดยอัตโนมัติและปลอดภัยด้านประเภทสำหรับ Node.js และ TypeScript

2. **Prisma Migrate**: A declarative data modeling and migration tool.
   **Prisma Migrate**: เครื่องมือสำหรับการสร้างแบบจำลองข้อมูลและการย้ายข้อมูลแบบประกาศ

3. **Prisma Studio**: A GUI for viewing and editing data in your database.
   **Prisma Studio**: GUI สำหรับดูและแก้ไขข้อมูลในฐานข้อมูลของคุณ

### What is Prisma used for in Next.js 14?
### Prisma ใช้สำหรับอะไรใน Next.js 14?

In a Next.js 14 application, Prisma serves several crucial purposes:

ในแอปพลิเคชัน Next.js 14 Prisma ทำหน้าที่สำคัญหลายประการ:

1. **Database Access**: Prisma provides a type-safe way to interact with your database, making it easier to perform CRUD (Create, Read, Update, Delete) operations.
   **การเข้าถึงฐานข้อมูล**: Prisma ให้วิธีที่ปลอดภัยด้านประเภทในการโต้ตอบกับฐานข้อมูลของคุณ ทำให้การดำเนินการ CRUD (สร้าง อ่าน อัปเดต ลบ) ง่ายขึ้น

2. **Data Modeling**: With Prisma's schema definition language, you can define your data models in a clear, readable format.
   **การสร้างแบบจำลองข้อมูล**: ด้วยภาษาการกำหนดสคีมาของ Prisma คุณสามารถกำหนดแบบจำลองข้อมูลของคุณในรูปแบบที่ชัดเจนและอ่านง่าย

3. **Type Safety**: Prisma generates TypeScript types based on your schema, providing excellent IDE support and catching errors at compile-time.
   **ความปลอดภัยด้านประเภท**: Prisma สร้างประเภท TypeScript ตามสคีมาของคุณ ให้การสนับสนุน IDE ที่ยอดเยี่ยมและจับข้อผิดพลาดในขณะคอมไพล์

4. **API Routes**: In Next.js API routes, Prisma can be used to interact with the database, making it easy to create RESTful or GraphQL APIs.
   **เส้นทาง API**: ในเส้นทาง API ของ Next.js Prisma สามารถใช้เพื่อโต้ตอบกับฐานข้อมูล ทำให้ง่ายต่อการสร้าง API แบบ RESTful หรือ GraphQL

5. **Server-Side Rendering (SSR)**: Prisma can be used in server components to fetch data for server-side rendered pages.
   **การเรนเดอร์ฝั่งเซิร์ฟเวอร์ (SSR)**: Prisma สามารถใช้ในคอมโพเนนต์เซิร์ฟเวอร์เพื่อดึงข้อมูลสำหรับหน้าที่เรนเดอร์ฝั่งเซิร์ฟเวอร์

6. **Database Migrations**: Prisma Migrate allows you to version control your database schema and manage changes over time.
   **การย้ายฐานข้อมูล**: Prisma Migrate ช่วยให้คุณควบคุมเวอร์ชันของสคีมาฐานข้อมูลและจัดการการเปลี่ยนแปลงตลอดเวลา

## Examples of Prisma Usage in Next.js 14
## ตัวอย่างการใช้ Prisma ใน Next.js 14

### 1. Setting up Prisma in a Next.js 14 Project
### 1. การตั้งค่า Prisma ในโปรเจกต์ Next.js 14

First, install Prisma in your Next.js project:
ขั้นแรก ติดตั้ง Prisma ในโปรเจกต์ Next.js ของคุณ:

```bash
npm install prisma @prisma/client
npx prisma init
```

Then, define your data model in `prisma/schema.prisma`:
จากนั้น กำหนดแบบจำลองข้อมูลของคุณใน `prisma/schema.prisma`:

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id    Int     @id @default(autoincrement())
  email String  @unique
  name  String?
  posts Post[]
}

model Post {
  id        Int     @id @default(autoincrement())
  title     String
  content   String?
  published Boolean @default(false)
  author    User    @relation(fields: [authorId], references: [id])
  authorId  Int
}
```

### 2. Using Prisma Client in API Routes
### 2. การใช้ Prisma Client ในเส้นทาง API

Create a new file `lib/prisma.ts` to instantiate PrismaClient:
สร้างไฟล์ใหม่ `lib/prisma.ts` เพื่อสร้างอินสแตนซ์ของ PrismaClient:

```typescript
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

export default prisma
```

Now, use Prisma in an API route (`app/api/users/route.ts`):
ตอนนี้ ใช้ Prisma ในเส้นทาง API (`app/api/users/route.ts`):

```typescript
import { NextResponse } from 'next/server'
import prisma from '@/lib/prisma'

export async function GET() {
  const users = await prisma.user.findMany({
    include: { posts: true },
  })
  return NextResponse.json(users)
}

export async function POST(request: Request) {
  const body = await request.json()
  const user = await prisma.user.create({
    data: {
      name: body.name,
      email: body.email,
    },
  })
  return NextResponse.json(user)
}
```

### 3. Using Prisma with Server-Side Rendering
### 3. การใช้ Prisma กับการเรนเดอร์ฝั่งเซิร์ฟเวอร์

In a server component (`app/users/page.tsx`):
ในคอมโพเนนต์เซิร์ฟเวอร์ (`app/users/page.tsx`):

```typescript
import prisma from '@/lib/prisma'

export default async function UsersPage() {
  const users = await prisma.user.findMany()

  return (
    <div>
      <h1>Users</h1>
      <ul>
        {users.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </div>
  )
}
```

### 4. Combining Prisma with Zod for Validation
### 4. การรวม Prisma กับ Zod สำหรับการตรวจสอบความถูกต้อง

You can combine Prisma with Zod for input validation (`app/api/posts/route.ts`):
คุณสามารถรวม Prisma กับ Zod สำหรับการตรวจสอบอินพุต (`app/api/posts/route.ts`):

```typescript
import { NextResponse } from 'next/server'
import { z } from 'zod'
import prisma from '@/lib/prisma'

const PostSchema = z.object({
  title: z.string().min(1).max(255),
  content: z.string().min(1).optional(),
  authorId: z.number().int().positive(),
})

export async function POST(request: Request) {
  try {
    const body = await request.json()
    const validatedData = PostSchema.parse(body)

    const post = await prisma.post.create({
      data: validatedData,
    })

    return NextResponse.json(post)
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json({ errors: error.errors }, { status: 400 })
    }
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 })
  }
}
```

These examples demonstrate how to set up and use Prisma in various parts of a Next.js 14 application, including API routes, server-side rendering, and in combination with Zod for input validation.

ตัวอย่างเหล่านี้แสดงวิธีการตั้งค่าและใช้ Prisma ในส่วนต่างๆ ของแอปพลิเคชัน Next.js 14 รวมถึงเส้นทาง API การเรนเดอร์ฝั่งเซิร์ฟเวอร์ และการใช้ร่วมกับ Zod สำหรับการตรวจสอบอินพุต