Sure, here is the bilingual English/Thai version of the amended documentation:

## article-controller.ts

* **getSearchArticles**: Searches for articles based on user's level, type, genre, and subgenre, returning results that may include read status. Endpoint: `GET /api/v1/articles?level=10&type=fiction&genre=Fantasy`.
  * **getSearchArticles**: ค้นหาบทความตามระดับของผู้ใช้ ประเภท แนว และแนวย่อย โดยส่งคืนผลลัพธ์ที่อาจรวมถึงสถานะการอ่าน Endpoint: `GET /api/v1/articles?level=10&type=fiction&genre=Fantasy`
  
* **getArticle**: Retrieves a specific article by its ID, checks if the user has read it, and validates the article fields. If the article has not been read, it updates the user's article records. Endpoint: `GET /api/v1/articles/[id]`.
  * **getArticle**: ดึงบทความเฉพาะตามรหัส ตรวจสอบว่าผู้ใช้อ่านแล้วหรือไม่ และตรวจสอบความถูกต้องของฟิลด์ในบทความ หากยังไม่ได้อ่านจะอัปเดตบันทึกบทความของผู้ใช้ Endpoint: `GET /api/v1/articles/[id]`

## question-controller.ts

* **getMCQuestions**: Retrieves multiple-choice questions for a given article and updates the user's progress. If the user has answered less than five questions, random questions are selected until five are reached. Endpoint: `GET /api/v1/articles/[article_id]/mc-questions`.
  * **getMCQuestions**: ดึงคำถามแบบปรนัยสำหรับบทความที่กำหนดและอัปเดตความก้าวหน้าของผู้ใช้ หากผู้ใช้ตอบคำถามน้อยกว่าห้าข้อ จะสุ่มเลือกคำถามจนกว่าจะครบห้า Endpoint: `GET /api/v1/articles/[article_id]/mc-questions`
  
* **getSAQuestion**: Retrieves a short-answer question for a given article and checks if the user has already answered it. If not, a random question is selected from the article's short-answer questions. Endpoint: `GET /api/v1/articles/[article_id]/sa-question`.
  * **getSAQuestion**: ดึงคำถามแบบตอบสั้นสำหรับบทความที่กำหนดและตรวจสอบว่าผู้ใช้ตอบแล้วหรือไม่ หากยังไม่ตอบ จะสุ่มเลือกคำถามจากคำถามแบบตอบสั้นของบทความ Endpoint: `GET /api/v1/articles/[article_id]/sa-question`
  
* **answerSAQuestion**: Records the user's answer to a short-answer question and updates their progress. It also sets the article's status to completed for short-answer questions. Endpoint: `POST /api/v1/articles/[article_id]/sa-questions/[question_id]/answer`.
  * **answerSAQuestion**: บันทึกคำตอบของผู้ใช้สำหรับคำถามแบบตอบสั้นและอัปเดตความก้าวหน้าของผู้ใช้ นอกจากนี้ยังตั้งค่าสถานะบทความเป็นเสร็จสมบูรณ์สำหรับคำถามแบบตอบสั้น Endpoint: `POST /api/v1/articles/[article_id]/sa-questions/[question_id]/answer`
  
* **answerMCQuestion**: Records the user's answer to a multiple-choice question, updates their progress, and adjusts their XP if the answer is correct. It also updates the user's activity heatmap. Endpoint: `POST /api/v1/articles/[article_id]/mc-questions/[question_id]/answer`.
  * **answerMCQuestion**: บันทึกคำตอบของผู้ใช้สำหรับคำถามแบบปรนัย อัปเดตความก้าวหน้าของผู้ใช้ และปรับ XP หากคำตอบถูกต้อง นอกจากนี้ยังอัปเดตแผนภาพความร้อนของกิจกรรมผู้ใช้ Endpoint: `POST /api/v1/articles/[article_id]/mc-questions/[question_id]/answer`
  
* **rateArticle**: Allows the user to rate an article, updating their XP and the article record. Endpoint: `POST /api/v1/articles/[article_id]/rate`.
  * **rateArticle**: อนุญาตให้ผู้ใช้ให้คะแนนบทความ โดยจะอัปเดต XP และบันทึกบทความ Endpoint: `POST /api/v1/articles/[article_id]/rate`
  
* **retakeMCQuestion**: Allows the user to retake a multiple-choice quiz by deleting their previous answers. Endpoint: `POST /api/v1/articles/[article_id]/retake-mcq`.
  * **retakeMCQuestion**: อนุญาตให้ผู้ใช้ทำแบบทดสอบแบบปรนัยใหม่โดยการลบคำตอบก่อนหน้า Endpoint: `POST /api/v1/articles/[article_id]/retake-mcq`

## user-controller.ts

* **getUserRecords**: Retrieves the article records for a specific user, ordered by creation date, with optional pagination. If a `limit` query parameter is provided, it limits the number of records returned. Endpoint: `GET /api/v1/users/[user_id]/records`.
  * **getUserRecords**: ดึงบันทึกบทความสำหรับผู้ใช้เฉพาะ โดยเรียงตามวันที่สร้าง มีตัวเลือกการแบ่งหน้า หากมีการระบุพารามิเตอร์ query `limit` จะจำกัดจำนวนบันทึกที่ส่งคืน Endpoint: `GET /api/v1/users/[user_id]/records`
  
* **getUserHeatmap**: Retrieves the activity heatmap for a specific user. Note: Ensure that the collection exists and is correctly named in your Firestore configuration. Endpoint: `GET /api/v1/users/[user_id]/heatmap`.
  * **getUserHeatmap**: ดึงแผนภาพความร้อนของกิจกรรมสำหรับผู้ใช้เฉพาะ หมายเหตุ: ตรวจสอบให้แน่ใจว่าคอลเลกชันมีอยู่และตั้งชื่ออย่างถูกต้องในการกำหนดค่า Firestore ของคุณ Endpoint: `GET /api/v1/users/[user_id]/heatmap`