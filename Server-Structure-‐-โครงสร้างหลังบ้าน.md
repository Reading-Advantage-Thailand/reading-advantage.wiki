### Overview / ภาพรวม
This project follows the MVC (Model View Controller) architecture to separate complex code into manageable sections. The server directory is organized as follows:

โปรเจกต์นี้ใช้สถาปัตยกรรม MVC (Model View Controller) เพื่อแยกโค้ดที่ซับซ้อนออกเป็นส่วนที่จัดการได้ง่าย ไดเรกทอรีเซิร์ฟเวอร์ถูกจัดระเบียบดังนี้:

    .
    ├── ...
    ├── server                  # Server directory / ไดเรกทอรีเซิร์ฟเวอร์
    │   ├── controllers         # Directory for controllers handling various operations / ไดเรกทอรีสำหรับตัวควบคุมที่จัดการการดำเนินการต่างๆ
    │   ├── generators          # Directory for generating various content, e.g., articles / ไดเรกทอรีสำหรับสร้างเนื้อหาต่างๆ เช่น บทความ
    │   ├── handlers            # Factory for creating handlers / โรงงานสำหรับสร้างตัวจัดการ
    │   ├── models              # Models for data structures / โมเดลสำหรับโครงสร้างข้อมูล
    │   ├── runners             # Factory for running tasks / โรงงานสำหรับการรันงาน
    │   ├── services            # Directory for services handling business logic / ไดเรกทอรีสำหรับบริการที่จัดการตรรกะทางธุรกิจ
    │   └── utils               # Utility functions and helpers / ฟังก์ชันยูทิลิตี้และตัวช่วย
    ├── constants.ts            # File for constant values used throughout the project / ไฟล์สำหรับค่าคงที่ที่ใช้ทั่วทั้งโปรเจกต์
    └── middlewares.ts          # File for middleware functions / ไฟล์สำหรับฟังก์ชันมิดเดิลแวร์
    ...

#### Controllers / ตัวควบคุม
The `controllers` directory contains various controller files that handle incoming requests, process them, and return appropriate responses. Controllers serve as an intermediary between the client and the services or models.

ไดเรกทอรี `controllers` ประกอบด้วยไฟล์ตัวควบคุมต่างๆ ที่จัดการคำขอขาเข้า ประมวลผล และส่งคืนการตอบสนองที่เหมาะสม ตัวควบคุมทำหน้าที่เป็นตัวกลางระหว่างไคลเอนต์และบริการหรือโมเดล

```TypeScript
// Factory / โรงงาน
export const getAllLicenses = getAlls<License>(DBCollection.LICENSES);
export const deleteLicense = deleteOne<License>(DBCollection.LICENSES);

// Specific logic / ตรรกะเฉพาะ
export const createLicenseKey = catchAsync(async (req: ExtendedNextRequest) => {
    const { total_licenses, subscription_level, school_name, admin_id } = await req.json();
    ...
    return NextResponse.json({
        message: "License key created successfully",
        license,
    });
});
```
> **file**: [license-controller.ts](web/controllers/article-controller.ts)

#### Generators / ตัวสร้าง
The `generators` directory is responsible for generating different types of content, such as articles or other dynamic data. This can include logic for creating and formatting new data entries.

ไดเรกทอรี `generators` รับผิดชอบในการสร้างเนื้อหาประเภทต่างๆ เช่น บทความหรือข้อมูลแบบไดนามิกอื่นๆ ซึ่งอาจรวมถึงตรรกะสำหรับการสร้างและจัดรูปแบบรายการข้อมูลใหม่

#### Handlers / ตัวจัดการ
The `handlers` directory includes factories for creating various handlers. Handlers are responsible for executing specific tasks or operations, typically involving interaction with services or models.

ไดเรกทอรี `handlers` รวมถึงโรงงานสำหรับสร้างตัวจัดการต่างๆ ตัวจัดการรับผิดชอบในการดำเนินงานหรือการดำเนินการเฉพาะ โดยทั่วไปเกี่ยวข้องกับการโต้ตอบกับบริการหรือโมเดล

```TypeScript
export const getOne = <T extends DocumentData>(collection: DBCollection) =>
    catchAsync(async (req: ExtendedNextRequest, { params: { id } }: { params: { id: string } }) => {
        const service = createFirestoreService<T>(collection);
        const doc = await service.getDoc(id);

        if (!doc) {
            return NextResponse.json({
                message: "Document not found",
            }, { status: 404 });
        }

        return NextResponse.json({
            data: doc,
        });
    });
```

#### Models / โมเดล
The `models` directory contains the data structures used within the application. These models represent the shape and behavior of the data stored in the database.

ไดเรกทอรี `models` ประกอบด้วยโครงสร้างข้อมูลที่ใช้ภายในแอปพลิเคชัน โมเดลเหล่านี้แสดงถึงรูปร่างและพฤติกรรมของข้อมูลที่เก็บไว้ในฐานข้อมูล

```TypeScript
export interface User extends DocumentData {
    id: string;
    email: string;
    display_name: string;
    role: Role;
    created_at: string; // ISO string
    updated_at: string; // ISO string
    level: number;
    email_verified: boolean;
    picture: string;
    xp: number;
    cefr_level: string;
    sign_in_provider?: string;
    expired_date: string;
    expired: boolean;
}
```

#### Runners / ตัวรัน
The `runners` directory contains factories for running specific tasks. These tasks can include scheduled operations, data processing, or other background jobs.

ไดเรกทอรี `runners` ประกอบด้วยโรงงานสำหรับรันงานเฉพาะ งานเหล่านี้อาจรวมถึงการดำเนินการตามกำหนดเวลา การประมวลผลข้อมูล หรืองานพื้นหลังอื่นๆ

#### Services / บริการ
The `services` directory holds the business logic of the application. Services interact with models and perform operations required by the controllers, such as database queries, data manipulation, and other core functionality.

ไดเรกทอรี `services` เก็บตรรกะทางธุรกิจของแอปพลิเคชัน บริการมีปฏิสัมพันธ์กับโมเดลและดำเนินการที่ต้องการโดยตัวควบคุม เช่น การสอบถามฐานข้อมูล การจัดการข้อมูล และฟังก์ชันหลักอื่นๆ

```TypeScript
export const userService = createFirestoreService<User>(DBCollection.USERS);

export const licenseService = {
    licenses: createFirestoreService<License>(DBCollection.LICENSES),
    records: (docId: string) => createFirestoreService<LicenseRecord>(DBCollection.LICENSES, { subCollection: DBCollection.LICENSE_RECORDS, docId }),
};

export const articleService = {
    articles: createFirestoreService<Article>(DBCollection.NEWARTICLES),
    mcqs: (docId: string) => createFirestoreService<ArticleMCQuestion>(DBCollection.NEWARTICLES, { subCollection: DBCollection.NEWARTICLES_MC, docId }),
    saqs: (docId: string) => createFirestoreService<ArticleSAQuestion>(DBCollection.NEWARTICLES, { subCollection: DBCollection.NEWARTICLES_SA, docId }),
    laqs: (docId: string) => createFirestoreService<ArticleSAQuestion>(DBCollection.NEWARTICLES, { subCollection: DBCollection.NEWARTICLES_LA, docId }),
};
```

#### Utils / ยูทิลิตี้
The `utils` directory provides utility functions and helpers that are used across different parts of the application. These can include functions for error handling, data formatting, and other common tasks.

ไดเรกทอรี `utils` ให้ฟังก์ชันยูทิลิตี้และตัวช่วยที่ใช้ในส่วนต่างๆ ของแอปพลิเคชัน ซึ่งอาจรวมถึงฟังก์ชันสำหรับการจัดการข้อผิดพลาด การจัดรูปแบบข้อมูล และงานทั่วไปอื่นๆ

#### Additional Files / ไฟล์เพิ่มเติม
- `constants.ts`: This file defines constant values used throughout the project. ไฟล์นี้กำหนดค่าคงที่ที่ใช้ทั่วทั้งโปรเจกต์
- `middlewares.ts`: This file contains middleware functions that process requests before they reach the controllers. ไฟล์นี้ประกอบด้วยฟังก์ชันมิดเดิลแวร์ที่ประมวลผลคำขอก่อนที่จะถึงตัวควบคุม