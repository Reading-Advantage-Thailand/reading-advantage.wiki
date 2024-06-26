# Jest Best Practices for Next.js 14 Projects
# แนวทางปฏิบัติที่ดีที่สุดของ Jest สำหรับโปรเจ็กต์ Next.js 14

### 1. Setup and Configuration (การตั้งค่าและการกำหนดค่า)
Configure Jest in Next.js and TypeScript projects by installing necessary dependencies like `@testing-library/jest-dom`, `@testing-library/react`, `@testing-library/user-event`, `jest`, `jest-environment-jsdom`, and `ts-jest`.

ตั้งค่าและกำหนดค่า Jest ในโปรเจ็กต์ Next.js และ TypeScript โดยการติดตั้ง dependencies ที่จำเป็น เช่น `@testing-library/jest-dom`, `@testing-library/react`, `@testing-library/user-event`, `jest`, `jest-environment-jsdom`, และ `ts-jest`.

Installation Example (ตัวอย่างการติดตั้ง):
```bash
npm install --save-dev @testing-library/jest-dom @testing-library/react @testing-library/user-event jest jest-environment-jsdom ts-jest
```

Basic Test File Example (ตัวอย่างไฟล์ทดสอบพื้นฐาน):
```typescript
// __tests__/Home.test.tsx
import { render, screen } from '@testing-library/react'
import Home from '@/app/page'

describe('Home', () => {
  it('renders a heading', () => {
    render(<Home />)
    const heading = screen.getByRole('heading', { name: /welcome to next\.js!/i })
    expect(heading).toBeInTheDocument()
  })
})
```

### 2. Handle Version Compatibility Issues (การจัดการปัญหาความเข้ากันได้ของเวอร์ชัน)
Check and manage incompatibility issues between versions of Next.js, Jest, and testing libraries.

ควรตรวจสอบและจัดการปัญหาความเข้ากันไม่ได้ระหว่างเวอร์ชันของ Next.js, Jest และ library ที่ใช้ในการทดสอบ.

Example (ตัวอย่าง): 
```bash
npm info @testing-library/react version
npm info next version
```

### 3. Create a Jest Configuration File (การสร้างไฟล์การกำหนดค่า Jest)
Establish a `jest.config.js` in Next.js projects to configure Jest for TypeScript and desired environments.

สร้าง `jest.config.js` ในโปรเจ็กต์ Next.js เพื่อกำหนดค่า Jest ที่เหมาะสมกับ TypeScript และสภาพแวดล้อมที่ต้องการ.

Example `jest.config.js` (ตัวอย่างไฟล์ `jest.config.js`):
```javascript
const nextJest = require('next/jest')
const createJestConfig = nextJest({ dir: './' })
const customJestConfig = {
  setupFilesAfterEnv: ['<rootDir>/.setup.js'], // Run setup files after environment is set up
  testEnvironment: 'jest-environment-jsdom', // Use jsdom environment for DOM testing
  preset: 'ts-jest' // Use TypeScript preset for Jest
}
module.exports = createJestConfig(customJestConfig)
```

### 4. Use Setup Files (การใช้ไฟล์ setup)
Utilize setup files to import necessary modules and settings for your tests.

ใช้ไฟล์ setup เพื่อนำเข้า module ที่จำเป็นและตั้งค่าสำหรับการทดสอบของคุณ.

Setup File Example (ตัวอย่างไฟล์ setup):
```javascript
// .setup.js
import '@testing-library/jest-dom/extend-expect'
import 'whatwg-fetch' // If you need to mock fetch API
```

### 5. Integrate ESLint for Testing (การผสานรวม ESLint สำหรับการทดสอบ)
Integrate ESLint testing-related plugins like `eslint-plugin-jest-dom` and `eslint-plugin-testing-library`.

ถ้าใช้ ESLint, ให้ผสานรวม plugin ที่เกี่ยวข้องกับการทดสอบ เช่น `eslint-plugin-jest-dom` และ `eslint-plugin-testing-library`.

ESLint Configuration Example (ตัวอย่างการตั้งค่าในไฟล์ `.eslintrc.json`):
```json
{
  "extends": [
    "plugin:testing-library/react",
    "plugin:jest-dom/recommended"
  ],
  "rules": {
    "testing-library/await-async-query": "error",
    "testing-library/no-await-sync-query": "error"
  }
}
```

### 6-10. Test Writing Practices (แนวทางการเขียนการทดสอบ)
Use clear and descriptive test names, employ the AAA pattern, leverage Testing Library methods, test component rendering and text content, and use regular expressions for text matching.

ใช้ชื่อทดสอบที่ชัดเจนและอธิบายได้, ใช้รูปแบบ AAA, ใช้เมธอดของ Testing Library, ทดสอบการแสดงผลของ component และเนื้อหาข้อความ, และใช้ regular expressions สำหรับการจับคู่ข้อความ.

Comprehensive Test Example (ตัวอย่างการทดสอบแบบครอบคลุม):
```typescript
import { render, screen, fireEvent, waitFor } from '@testing-library/react'
import SearchBar from '@/components/SearchBar'

describe('SearchBar component', () => {
  it('should update search term and trigger search on submit', async () => {
    // Arrange
    const mockSearch = jest.fn()
    render(<SearchBar onSearch={mockSearch} />)

    // Act
    const input = screen.getByRole('textbox', { name: /search/i })
    fireEvent.change(input, { target: { value: 'Next.js testing' } })
    
    const submitButton = screen.getByRole('button', { name: /submit/i })
    fireEvent.click(submitButton)

    // Assert
    await waitFor(() => {
      expect(mockSearch).toHaveBeenCalledWith('Next.js testing')
    })
    expect(screen.getByDisplayValue('Next.js testing')).toBeInTheDocument()
  })
})
```

### 11. Test for Specific Roles (การทดสอบสำหรับบทบาท (Roles) ที่เฉพาะเจาะจง)
Use `screen.getByRole` to test for elements with specific roles.

ใช้ `screen.getByRole` เพื่อทดสอบองค์ประกอบที่มีบทบาท (role) เฉพาะ.

Example (ตัวอย่าง):
```javascript
it('finds an element with a specific role', () => {
  render(<MyComponent />)
  expect(screen.getByRole('button', { name: 'Submit' })).toBeInTheDocument()
})
```

### 12. Consult Official Documentation and API Guides (การอ้างอิงเอกสารอย่างเป็นทางการและคู่มือ API)
Refer to Jest and React Testing Library documentation for guidance, API references, and best practices.

อ้างอิงเอกสารและคู่มือ API ของ Jest และ React Testing Library เพื่อคำแนะนำ, อ้างอิง API และแนวปฏิบัติที่ดีที่สุด.

Resources: Jest official website (https://jestjs.io) and React Testing Library (https://testing-library.com/docs/react-testing-library/intro/).

### 13. Plan for Future Testing Scenarios (การวางแผนสำหรับการทดสอบฉากที่ซับซ้อนในอนาคต)
Plan tests for complex scenarios such as event handlers, hooks, asynchronous operations, and complex component interactions.

จัดแผนการทดสอบสำหรับฉากที่ซับซ้อน เช่น event handlers, hooks, การดำเนินการแบบ asynchronous, และการโต้ตอบของ component ที่ซับซ้อน.

Example (ตัวอย่าง):
```javascript
it('fetches data successfully', async () => {
  render(<MyComponent />)
  // Assume fetchData is a function that fetches data
  await waitFor(() => expect(fetchData).toHaveBeenCalledTimes(1))
})
```

### 14. Continuous Learning and Adaptation (การเรียนรู้และปรับตัวอย่างต่อเนื่อง)
Stay updated with the latest improvements in testing libraries and frameworks, and adapt your testing strategies to incorporate new features and best practices.

ติดตามข้อมูลปรับปรุงล่าสุดใน library และ framework ที่ใช้ในการทดสอบ และปรับแผนการทดสอบให้รวมฟีเจอร์ใหม่ๆ และแนวทางปฏิบัติที่ดีที่สุด.

Approach: Follow relevant blogs, forums, and online communities related to software development.

### 15. Emphasize Progress over Perfection (การเน้นความก้าวหน้ามากกว่าความสมบูรณ์แบบ)
Focus on continuously improving your tests rather than aiming for immediate perfection. Regularly review and refine your test cases to increase coverage and effectiveness.

มุ่งเน้นที่การทำให้การทดสอบดีขึ้นเรื่อยๆ มากกว่าที่จะทำให้มันสมบูรณ์แบบในทันที ตรวจสอบและปรับปรุงการทดสอบของคุณอย่างสม่ำเสมอเพื่อเพิ่มความครอบคลุมและประสิทธิภาพ.

Example: Conduct regular test review sessions and incrementally improve test coverage.

By following these best practices, your Next.js project will have comprehensive, effective, and maintainable tests, leading to more robust and reliable software development.

ด้วยการปฏิบัติตามแนวทางที่ดีที่สุดเหล่านี้ โปรเจ็กต์ Next.js ของคุณจะมีการทดสอบที่ครอบคลุม มีประสิทธิภาพ และดูแลรักษาง่าย นำไปสู่การพัฒนาซอฟต์แวร์ที่แข็งแกร่งและน่าเชื่อถือยิ่งขึ้น