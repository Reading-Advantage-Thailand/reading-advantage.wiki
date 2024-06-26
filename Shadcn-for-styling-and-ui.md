# Styling and UI Guide: shadcn and Custom Components
# คู่มือการจัดรูปแบบและ UI: shadcn และคอมโพเนนต์ที่กำหนดเอง

## Introduction to shadcn/ui
## บทนำสู่ shadcn/ui

shadcn/ui is not a component library in the traditional sense, but rather a collection of re-usable components that you can copy and paste into your projects. It's built on top of Radix UI and Tailwind CSS, providing a set of accessible, customizable, and beautiful components.

shadcn/ui ไม่ใช่ไลบรารีคอมโพเนนต์ในความหมายดั้งเดิม แต่เป็นชุดของคอมโพเนนต์ที่นำมาใช้ซ้ำได้ซึ่งคุณสามารถคัดลอกและวางลงในโปรเจ็กต์ของคุณ มันถูกสร้างขึ้นบน Radix UI และ Tailwind CSS โดยให้ชุดคอมโพเนนต์ที่เข้าถึงได้ ปรับแต่งได้ และสวยงาม

Key features of shadcn/ui:
คุณสมบัติหลักของ shadcn/ui:
- Fully customizable / ปรับแต่งได้อย่างเต็มที่
- Accessible / เข้าถึงได้
- Open source / โอเพนซอร์ส
- Dark mode support / รองรับโหมดมืด
- Powered by Tailwind CSS / ขับเคลื่อนด้วย Tailwind CSS

## Finding and Installing shadcn Components
## การค้นหาและติดตั้งคอมโพเนนต์ shadcn

1. **Finding Components:**
   **การค้นหาคอมโพเนนต์:**
   - Visit the official shadcn/ui website: https://ui.shadcn.com/
   - เยี่ยมชมเว็บไซต์อย่างเป็นทางการของ shadcn/ui: https://ui.shadcn.com/
   - Browse through the components in the sidebar
   - เรียกดูคอมโพเนนต์ในแถบด้านข้าง
   - Each component page provides a preview, usage instructions, and customization options
   - แต่ละหน้าคอมโพเนนต์ให้ตัวอย่าง คำแนะนำการใช้งาน และตัวเลือกการปรับแต่ง

2. **Installing Components:**
   **การติดตั้งคอมโพเนนต์:**
   - We use the CLI method for installing components
   - เราใช้วิธี CLI สำหรับการติดตั้งคอมโพเนนต์
   - Open your terminal and navigate to your project root
   - เปิดเทอร์มินัลของคุณและนำทางไปยังรูทของโปรเจ็กต์
   - Run the following command:
   - รันคำสั่งต่อไปนี้:
     ```
     npx shadcn-ui@latest add [component-name]
     ```
   - For example, to add a button component:
   - ตัวอย่างเช่น เพื่อเพิ่มคอมโพเนนต์ปุ่ม:
     ```
     npx shadcn-ui@latest add button
     ```
   - The CLI will guide you through the installation process and add the necessary files to your project
   - CLI จะแนะนำคุณผ่านกระบวนการติดตั้งและเพิ่มไฟล์ที่จำเป็นลงในโปรเจ็กต์ของคุณ

3. **Using Installed Components:**
   **การใช้คอมโพเนนต์ที่ติดตั้งแล้ว:**
   - Import the component in your React file:
   - นำเข้าคอมโพเนนต์ในไฟล์ React ของคุณ:
     ```tsx
     import { Button } from "@/components/ui/button"
     ```
   - Use it in your JSX:
   - ใช้มันใน JSX ของคุณ:
     ```tsx
     <Button variant="outline">Click me</Button>
     ```

## Our Approach to UI Components
## แนวทางของเราในการสร้างคอมโพเนนต์ UI

1. **Reuse shadcn Components:**
   **นำคอมโพเนนต์ shadcn มาใช้ซ้ำ:**
   - Always check if a shadcn component can meet your needs before creating a custom one
   - ตรวจสอบเสมอว่าคอมโพเนนต์ shadcn สามารถตอบสนองความต้องการของคุณได้หรือไม่ก่อนที่จะสร้างคอมโพเนนต์ที่กำหนดเอง
   - Utilize shadcn's customization options to match our design requirements
   - ใช้ตัวเลือกการปรับแต่งของ shadcn เพื่อให้ตรงกับข้อกำหนดการออกแบบของเรา

2. **Creating Bespoke Components:**
   **การสร้างคอมโพเนนต์เฉพาะ:**
   - When shadcn doesn't provide what we need, create a custom, reusable component
   - เมื่อ shadcn ไม่มีสิ่งที่เราต้องการ ให้สร้างคอมโพเนนต์ที่กำหนดเองและนำกลับมาใช้ซ้ำได้
   - Example: Our ArticleCard component for previewing articles
   - ตัวอย่าง: คอมโพเนนต์ ArticleCard ของเราสำหรับแสดงตัวอย่างบทความ

3. **Component Structure:**
   **โครงสร้างคอมโพเนนต์:**
   - Place custom components in the `components` directory
   - วางคอมโพเนนต์ที่กำหนดเองในไดเรกทอรี `components`
   - Use a modular structure: one file per component
   - ใช้โครงสร้างแบบโมดูลาร์: หนึ่งไฟล์ต่อหนึ่งคอมโพเนนต์
   - Include any component-specific styles in the same file
   - รวมสไตล์เฉพาะของคอมโพเนนต์ไว้ในไฟล์เดียวกัน

4. **Naming Conventions:**
   **แนวทางการตั้งชื่อ:**
   - Use PascalCase for component names (e.g., `ArticleCard.tsx`)
   - ใช้ PascalCase สำหรับชื่อคอมโพเนนต์ (เช่น `ArticleCard.tsx`)
   - Prefix component files with `ui-` if they're generic UI components (e.g., `ui-Button.tsx`)
   - ใส่คำนำหน้าไฟล์คอมโพเนนต์ด้วย `ui-` ถ้าเป็นคอมโพเนนต์ UI ทั่วไป (เช่น `ui-Button.tsx`)

5. **Styling Custom Components:**
   **การจัดรูปแบบคอมโพเนนต์ที่กำหนดเอง:**
   - Use Tailwind CSS for styling
   - ใช้ Tailwind CSS สำหรับการจัดรูปแบบ
   - Leverage Tailwind's utility classes for rapid development
   - ใช้ประโยชน์จากคลาส utility ของ Tailwind สำหรับการพัฒนาอย่างรวดเร็ว
   - For complex styles, consider using Tailwind's `@apply` directive in a separate CSS file
   - สำหรับสไตล์ที่ซับซ้อน พิจารณาใช้ directive `@apply` ของ Tailwind ในไฟล์ CSS แยกต่างหาก

6. **Component Props:**
   **Props ของคอมโพเนนต์:**
   - Define clear prop interfaces for your components
   - กำหนด interface ของ prop ที่ชัดเจนสำหรับคอมโพเนนต์ของคุณ
   - Use TypeScript to ensure type safety
   - ใช้ TypeScript เพื่อให้มั่นใจในความปลอดภัยของประเภทข้อมูล
   - Provide default props where appropriate
   - ให้ค่า props เริ่มต้นตามความเหมาะสม

Example of a custom component:
ตัวอย่างของคอมโพเนนต์ที่กำหนดเอง:

```tsx
// components/ArticleCard.tsx
import React from 'react';
import Image from 'next/image';
import { Card, CardContent } from "@/components/ui/card"
import { Typography } from "@/components/ui/typography"

interface ArticleCardProps {
  title: string;
  excerpt: string;
  imageUrl: string;
  date: string;
}

export const ArticleCard: React.FC<ArticleCardProps> = ({ title, excerpt, imageUrl, date }) => {
  return (
    <Card className="max-w-sm overflow-hidden shadow-lg">
      <Image className="w-full" src={imageUrl} alt={title} width={300} height={200} />
      <CardContent className="px-6 py-4">
        <Typography variant="h3" className="font-bold text-xl mb-2">{title}</Typography>
        <Typography variant="p" className="text-gray-700 text-base">
          {excerpt}
        </Typography>
      </CardContent>
      <div className="px-6 pt-4 pb-2">
        <span className="inline-block bg-gray-200 rounded-full px-3 py-1 text-sm font-semibold text-gray-700 mr-2 mb-2">
          {date}
        </span>
      </div>
    </Card>
  );
};
```

## Best Practices
## แนวทางปฏิบัติที่ดีที่สุด

1. **Consistency:** Maintain a consistent look and feel across the application by reusing components and styles.
   **ความสอดคล้อง:** รักษารูปลักษณ์และความรู้สึกที่สอดคล้องกันทั่วทั้งแอปพลิเคชันโดยการนำคอมโพเนนต์และสไตล์มาใช้ซ้ำ

2. **Accessibility:** Ensure all components are accessible, following WCAG guidelines.
   **การเข้าถึง:** ตรวจสอบให้แน่ใจว่าคอมโพเนนต์ทั้งหมดสามารถเข้าถึงได้ โดยปฏิบัติตามแนวทาง WCAG

3. **Responsiveness:** Design components to be responsive and work well on various screen sizes.
   **การตอบสนอง:** ออกแบบคอมโพเนนต์ให้ตอบสนองและทำงานได้ดีบนขนาดหน้าจอที่หลากหลาย

4. **Performance:** Be mindful of component rendering performance, especially for lists and frequently updated elements.
   **ประสิทธิภาพ:** คำนึงถึงประสิทธิภาพการเรนเดอร์ของคอมโพเนนต์ โดยเฉพาะสำหรับรายการและองค์ประกอบที่อัปเดตบ่อย

5. **Documentation:** Document custom components, including their props, usage examples, and any important notes.
   **เอกสารประกอบ:** จัดทำเอกสารสำหรับคอมโพเนนต์ที่กำหนดเอง รวมถึง props ของพวกมัน ตัวอย่างการใช้งาน และหมายเหตุสำคัญใดๆ

Remember, the goal is to create a harmonious UI that's easy to maintain and extend. By leveraging shadcn/ui and creating thoughtful custom components, we can build a robust and efficient UI system for our Next.js application.

จำไว้ว่า เป้าหมายคือการสร้าง UI ที่กลมกลืนซึ่งง่ายต่อการบำรุงรักษาและขยาย โดยการใช้ประโยชน์จาก shadcn/ui และสร้างคอมโพเนนต์ที่กำหนดเองอย่างรอบคอบ เราสามารถสร้างระบบ UI ที่แข็งแกร่งและมีประสิทธิภาพสำหรับแอปพลิเคชัน Next.js ของเรา