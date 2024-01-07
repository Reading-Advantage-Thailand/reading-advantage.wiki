# Initial Plan (แผนเริ่มต้น)

We forked the [neural network from AMongomerie](https://github.com/AMontgomerie/CEFR-English-Level-Predictor), modified it to accept API calls, containerized, and used that plus ARI value to get our original GSE 10-90 levels. This ended up not being as accurate as we wanted.

เราทำการ Fork [โครงข่ายประสาทจาก AMongomerie](https://github.com/AMontgomerie/CEFR-English-Level-Predictor) และแก้ไขให้สามารถรับ API calls ได้ จากนั้นเราทำการ containerize และใช้มันพร้อมกับค่า ARI เพื่อคำนวณระดับ GSE 10-90 ของเราเอง แต่พบว่าความแม่นยำไม่ถึงตามที่เราต้องการ

# Plan to retool (แผนในการปรับปรุง)

I wanted to use the NN to get the base value, calculate the mean and SD (for some text-complexity measurement TBD) of the known articles in AMontgomerie's training set, and use the z-score of the result to modify the RA Level up or down from the N's result. We did some tests and some correlations.

ผมต้องการใช้โครงข่ายประสาทเพื่อหาค่าเริ่มต้น คำนวณค่าเฉลี่ยและค่า SD (สำหรับการวัดความซับซ้อนของข้อความที่ยังไม่กำหนด) จากบทความที่รู้จักในชุดการฝึกอบรมของ AMontgomerie และใช้ z-score ของผลลัพธ์เพื่อปรับระดับ RA ขึ้นหรือลงจากผลลัพธ์ N's พร้อมทั้งทำการทดสอบและวิเคราะห์ความสัมพันธ์บางส่วน

# Final Implementation (การนำแผนมาใช้จริง)

We found that the text-readability npm's textStandard function produced a value which almost perfectly correlated with the mean of the NN evaluation, so we just decided to remove the NN from the process, change our levels to the 0-18 from the textStandard function. (Why overengineer?)

เราพบว่าฟังก์ชัน textStandard ของ text-readability npm ให้ค่าที่เกือบเหมาะกับค่าเฉลี่ยของการประเมินจากโครงข่ายประสาท ดังนั้นเราตัดสินใจลบโครงข่ายประสาทออกจากระบบ และเปลี่ยนระดับของเราเป็น 0-18 จากฟังก์ชัน textStandard (ทำไมต้องทำให้ซับซ้อนเกินไป?)

![image](https://github.com/bodangren/reading-advantage/assets/17874742/9ac630db-2f80-4edb-9225-193b25f80031)
![image](https://github.com/bodangren/reading-advantage/assets/17874742/35eb10bc-f705-46de-9316-bb0da73364b6)

