![image](https://github.com/bodangren/reading-advantage/assets/17874742/9b713e3a-0595-45af-9853-72593d4fadf5)

Certainly, below is a detailed description of the First-Run Level Test for the platform's wiki page, complete with bilingual English/Thai instructions suitable for developers:

---

## First-Run Level Test (ทดสอบระดับครั้งแรก)

### Overview (ภาพรวม)
The First-Run Level Test is designed to assess the initial language proficiency of new users. The test is structured to gauge the Common European Framework of Reference for Languages (CEFR) level and assign the user a starting point in our learning path. (ทดสอบระดับครั้งแรกถูกออกแบบมาเพื่อประเมินระดับความสามารถภาษาเริ่มต้นของผู้ใช้ใหม่ โดยโครงสร้างของทดสอบจะวัดระดับตามกรอบอ้างอิงภาษายุโรป (CEFR) และกำหนดจุดเริ่มต้นในเส้นทางการเรียนของเรา)

### Test Structure (โครงสร้างการทดสอบ)
- The test is segmented into sections based on CEFR levels (A0 to C2).
- Each section presents three questions simultaneously from the JSON data bank.
- Users progress through the sections in ascending order of difficulty.
- The test ends when the user scores 1/3 or lower in any section.

(การทดสอบถูกแบ่งออกเป็นส่วนตามระดับ CEFR (A0 ถึง C2)
- แต่ละส่วนจะแสดงคำถามสามข้อพร้อมกันจากฐานข้อมูล JSON
- ผู้ใช้จะเลื่อนผ่านส่วนต่างๆ ตามลำดับความยากที่เพิ่มขึ้น
- การทดสอบจะจบเมื่อผู้ใช้ได้คะแนน 1/3 หรือต่ำกว่าในส่วนใดส่วนหนึ่ง)

### User Interface (อินเตอร์เฟซผู้ใช้)
- Questions should be displayed in a group of three on the screen.
- A 'Next' button (ปุ่ม "ถัดไป") allows users to submit answers and proceed.
- Use Tailwind for responsive and accessible design.
- DaisyUI components should be used for creating a consistent and modern UI.

(คำถามควรแสดงเป็นกลุ่มสามข้อบนหน้าจอ
- คำตอบสามารถเลือกได้ผ่านปุ่มวิทยุ
- ใช้ Tailwind สำหรับการออกแบบที่ตอบสนองและเข้าถึงได้
- ควรใช้ส่วนประกอบของ DaisyUI เพื่อสร้าง UI ที่สอดคล้องและทันสมัย)

### Test Flow (การไหลของการทดสอบ)
1. Load and display three random questions from the JSON data for level A0.
2. Record user responses and validate them upon submission.
3. Determine progression based on the number of correct answers:
   - If 2/3 or 3/3 correct, proceed to the next level.
   - If 1/3 or less, conclude the test.
4. Calculate and assign XP for each correct response.
5. Update the user’s profile with the starting level determined by the total XP.

(1. โหลด

และแสดงคำถามสุ่มสามข้อจากข้อมูล JSON สำหรับระดับ A0
2. บันทึกคำตอบของผู้ใช้และตรวจสอบความถูกต้องเมื่อส่ง
3. กำหนดความก้าวหน้าตามจำนวนคำตอบที่ถูกต้อง:
   - ถ้าถูก 2/3 หรือ 3/3 ดำเนินการต่อไปยังระดับถัดไป
   - ถ้าถูก 1/3 หรือน้อยกว่า สรุปการทดสอบ
4. คำนวณและกำหนด XP สำหรับคำตอบที่ถูกต้องแต่ละข้อ
5. อัพเดทโปรไฟล์ผู้ใช้ด้วยระดับเริ่มต้นที่กำหนดโดยรวม XP)

### Accessibility (การเข้าถึง)
- Ensure keyboard navigation and screen reader labels are in place.
- Test responsiveness across various devices and screen sizes.

(ตรวจสอบให้แน่ใจว่าการนำทางด้วยแป้นพิมพ์และป้ายกำกับสำหรับอุปกรณ์อ่านหน้าจออยู่ในสถานที่
- ทดสอบความสามารถในการตอบสนองข้ามอุปกรณ์และขนาดหน้าจอที่แตกต่างกัน)

### Development Considerations (ข้อคิดเห็นการพัฒนา)
- Code should be modular, with components for each question and set of options.
- Employ Next.js API routes for data handling and server-side logic.
- Implement Jest for testing each component and API endpoint.

(โค้ดควรเป็นแบบ modular พร้อมส่วนประกอบสำหรับคำถามและชุดตัวเลือกแต่ละข้อ
- ใช้เส้นทาง API ของ Next.js สำหรับการจัดการข้อมูลและตรรกะด้านเซิร์ฟเวอร์
- ใช้ Jest สำหรับการทดสอบแต่ละส่วนประกอบและจุดสิ้นสุดของ API)

### Technical Stack (เทคโนโลยีที่ใช้)
- **Frontend:** Next.js
- **Styling:** Tailwind CSS with DaisyUI
- **State Management:** Next.js/React (Context API/useState)
- **Testing:** Jest

Ensure that the implementation is consistent with our coding standards and best practices. Provide comprehensive comments and documentation in both English and Thai for maintainability and future development. (ตรวจสอบให้แน่ใจว่าการดำเนินการสอดคล้องกับมาตรฐานการเขียนโค้ดและแนวปฏิบัติที่ดีที่สุดของเรา ให้ความเห็นและเอกสารอย่างครอบคลุมทั้งภาษาอังกฤษและไทยเพื่อการบำรุงรักษาและการพัฒนาในอนาคต)

