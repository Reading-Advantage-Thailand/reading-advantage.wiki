Here is the revised list of changes for deploying Next.js to containerized servers, written in both English and Thai:

- **Install the sharp dependency**:
  - Add the `sharp` dependency to your app’s production dependencies for efficient image optimization.
  - Alternatively, configure a custom loader in Next.js for third-party image optimization services.
  - **ติดตั้ง sharp dependency**:
    - เพิ่ม `sharp` dependency ใน dependencies ของโปรดักชั่นของแอปสำหรับการปรับแต่งภาพที่มีประสิทธิภาพ
    - หรือกำหนดค่า custom loader ใน Next.js สำหรับบริการปรับแต่งภาพของบุคคลที่สาม

- **Configure custom cacheHandler**:
  - Use a durable cache like Redis by configuring a `custom cacheHandler` in `next.config.js`.
  - **กำหนดค่า custom cacheHandler**:
    - ใช้แคชที่ทนทานเช่น Redis โดยการกำหนดค่า `custom cacheHandler` ใน `next.config.js`

- **Add a CDN**:
  - Use a CDN like AWS CloudFront, Cloudflare, or Fastly to improve static content loading speed and reduce server load.
  - Ensure the CDN supports the `stale-while-revalidate` cache-control header if using ISR.
  - **เพิ่ม CDN**:
    - ใช้ CDN เช่น AWS CloudFront, Cloudflare, หรือ Fastly เพื่อปรับปรุงความเร็วในการโหลดเนื้อหาแบบสแตติกและลดภาระงานของเซิร์ฟเวอร์
    - ตรวจสอบให้แน่ใจว่า CDN รองรับ `stale-while-revalidate` header สำหรับการควบคุมแคชหากใช้ ISR

- **Fix stale-while-revalidate header**:
  - Configure `experimental.swrDelta: 31536000` in `next.config.js` to fix SWR headers.
  - **แก้ไข stale-while-revalidate header**:
    - กำหนดค่า `experimental.swrDelta: 31536000` ใน `next.config.js` เพื่อแก้ไข SWR headers

- **Draft or Preview mode**:
  - Configure your CDN to forward requests to the server when the `__prerender_bypass=SECRETVALUE` cookie is set.
  - **โหมด Draft หรือ Preview**:
    - กำหนดค่า CDN ของคุณให้ส่งต่อคำขอไปยังเซิร์ฟเวอร์เมื่อมีการตั้งค่า `__prerender_bypass=SECRETVALUE` cookie

- **Minimum 2 instances**:
  - Ensure you have at least 2 instances running behind a load balancer for redundancy.
  - **อย่างน้อย 2 instances**:
    - ตรวจสอบให้แน่ใจว่าคุณมีอย่างน้อย 2 instances ทำงานอยู่เบื้องหลัง load balancer เพื่อการสำรองข้อมูล

- **Configure CPU & Memory**:
  - For production, configure 1-2 CPUs and 2-4 GB of memory per instance as a starting point.
  - **กำหนดค่า CPU และหน่วยความจำ**:
    - สำหรับโปรดักชั่น กำหนดค่า CPU 1-2 ตัว และหน่วยความจำ 2-4 GB ต่อ instance เป็นจุดเริ่มต้น

- **Reduce deployment size**:
  - Utilize Next.js standalone output mode to generate a standalone output folder that contains only required files.
  - **ลดขนาดการใช้งาน**:
    - ใช้โหมด standalone output ของ Next.js เพื่อสร้างโฟลเดอร์ output ที่มีเพียงไฟล์ที่จำเป็น

- **Standalone output mode**:
  - Standalone output mode works very well, though it took some trial and error to get it working. The docs aren't great, so it's best to find examples of actual Dockerfiles using it.
  - Here's what we copy over:
  ```
  COPY --from=build /app/.next/standalone ./
  COPY --from=build /app/public ./public
  COPY --from=build /app/.next/static ./.next/static
  COPY --from=build /app/prisma ./prisma
  COPY --from=build /app/bin ./bin
  COPY --from=build /app/dist ./dist
  ```
  - **โหมด Standalone output**:
    - โหมด Standalone output ทำงานได้ดีมาก แม้ว่าจะต้องใช้การลองผิดลองถูกเพื่อให้มันทำงานได้ดี เอกสารไม่ค่อยดีนัก ดังนั้นจึงดีที่สุดที่จะหาตัวอย่าง Dockerfile ที่ใช้งานจริง
    - นี่คือสิ่งที่เราคัดลอก:
    ```
    COPY --from=build /app/.next/standalone ./
    COPY --from=build /app/public ./public
    COPY --from=build /app/.next/static ./.next/static
    COPY --from=build /app/prisma ./prisma
    COPY --from=build /app/bin ./bin
    COPY --from=build /app/dist ./dist
    ```

# CI/CD Process for Next.js 14 Project on Google Cloud Platform
# กระบวนการ CI/CD สำหรับโปรเจค Next.js 14 บน Google Cloud Platform

This document outlines the Continuous Integration and Continuous Deployment (CI/CD) process for our Next.js 14 project. The process is automatically triggered whenever a merge is made into the `main` branch.

เอกสารนี้อธิบายกระบวนการ Continuous Integration และ Continuous Deployment (CI/CD) สำหรับโปรเจค Next.js 14 ของเรา กระบวนการนี้จะทำงานโดยอัตโนมัติเมื่อมีการ merge เข้าสู่ branch `main`

## Overview / ภาพรวม

1. The project uses Google Cloud Build for CI/CD.
2. The process builds a Docker container and deploys it to Google Cloud Run.
3. Environment variables are securely passed during the build process.

1. โปรเจคนี้ใช้ Google Cloud Build สำหรับ CI/CD
2. กระบวนการนี้จะสร้าง Docker container และ deploy ไปยัง Google Cloud Run
3. ตัวแปรสภาพแวดล้อม (Environment variables) จะถูกส่งผ่านอย่างปลอดภัยระหว่างกระบวนการ build

## Key Files / ไฟล์สำคัญ

1. `cloudbuild.yaml`: Defines the CI/CD pipeline steps.
2. `Dockerfile`: Specifies how to build the Docker image for the application.

1. `cloudbuild.yaml`: กำหนดขั้นตอนของ CI/CD pipeline
2. `Dockerfile`: ระบุวิธีการสร้าง Docker image สำหรับแอปพลิเคชัน

## CI/CD Process Steps / ขั้นตอนกระบวนการ CI/CD

### 1. Building the Container Image / การสร้าง Container Image

- Uses the official Docker image from Google Cloud Builders.
- Builds the image using the `Dockerfile` in the `./web` directory.
- Passes numerous environment variables as build arguments.
- Tags the image with `gcr.io/$PROJECT_ID/reading-advantage-web`.

- ใช้ Docker image อย่างเป็นทางการจาก Google Cloud Builders
- สร้าง image โดยใช้ `Dockerfile` ในไดเรกทอรี `./web`
- ส่งตัวแปรสภาพแวดล้อมจำนวนมากเป็น build arguments
- ติด tag ให้ image ด้วย `gcr.io/$PROJECT_ID/reading-advantage-web`

### 2. Pushing the Container Image / การ Push Container Image

- Pushes the built image to Google Container Registry (GCR).

- Push image ที่สร้างแล้วไปยัง Google Container Registry (GCR)

### 3. Deploying to Cloud Run / การ Deploy ไปยัง Cloud Run

- Deploys the container to Google Cloud Run.
- Deployment settings:
  - Service name: `reading-advantage-web`
  - Region: `asia-southeast1`
  - Platform: Managed
  - Allows unauthenticated access
  - Sets a timeout of 60 minutes

- Deploy container ไปยัง Google Cloud Run
- การตั้งค่า Deployment:
  - ชื่อบริการ: `reading-advantage-web`
  - ภูมิภาค: `asia-southeast1`
  - แพลตฟอร์ม: Managed
  - อนุญาตการเข้าถึงโดยไม่ต้องยืนยันตัวตน
  - ตั้งค่า timeout เป็น 60 นาที

## Environment Variables / ตัวแปรสภาพแวดล้อม

The process securely handles various environment variables, including:
- Google OAuth credentials
- NextAuth configuration
- Firebase configuration
- OpenAI API key
- Google Text-to-Speech API key

These variables are passed as build arguments in `cloudbuild.yaml` and then set as environment variables in the `Dockerfile`.

กระบวนการจัดการตัวแปรสภาพแวดล้อมต่างๆ อย่างปลอดภัย รวมถึง:
- ข้อมูลรับรอง Google OAuth
- การกำหนดค่า NextAuth
- การกำหนดค่า Firebase
- OpenAI API key
- Google Text-to-Speech API key

ตัวแปรเหล่านี้ถูกส่งผ่านเป็น build arguments ใน `cloudbuild.yaml` และจากนั้นถูกตั้งค่าเป็นตัวแปรสภาพแวดล้อมใน `Dockerfile`

## Dockerfile Details / รายละเอียด Dockerfile

- Base image: `node:alpine`
- Copies project files into the container
- Installs dependencies
- Builds the Next.js application
- Sets the start command to run the built application

- Base image: `node:alpine`
- คัดลอกไฟล์โปรเจคเข้าสู่ container
- ติดตั้ง dependencies
- Build แอปพลิเคชัน Next.js
- ตั้งค่าคำสั่งเริ่มต้นเพื่อรันแอปพลิเคชันที่ build แล้ว

## Best Practices and Security / แนวปฏิบัติที่ดีที่สุดและความปลอดภัย

1. Environment variables are passed securely as build arguments.
2. The service account key and other sensitive information are handled as secret environment variables.
3. The build process uses official Google Cloud Builder images for Docker operations.

1. ตัวแปรสภาพแวดล้อมถูกส่งผ่านอย่างปลอดภัยเป็น build arguments
2. คีย์บัญชีบริการและข้อมูลที่ละเอียดอ่อนอื่นๆ ถูกจัดการเป็นตัวแปรสภาพแวดล้อมแบบลับ
3. กระบวนการ build ใช้ images อย่างเป็นทางการของ Google Cloud Builder สำหรับการดำเนินการ Docker

## Triggering the CI/CD Process / การเริ่มกระบวนการ CI/CD

The process is automatically triggered when:
- A pull request is merged into the `main` branch
- Changes are pushed directly to the `main` branch

กระบวนการจะเริ่มทำงานโดยอัตโนมัติเมื่อ:
- มีการ merge pull request เข้าสู่ branch `main`
- มีการ push การเปลี่ยนแปลงโดยตรงไปยัง branch `main`

## Monitoring and Logging / การตรวจสอบและการบันทึกข้อมูล

- The build process uses Cloud Logging for observability.
- Developers can monitor the deployment process in the Google Cloud Console.

- กระบวนการ build ใช้ Cloud Logging สำหรับการสังเกตการณ์
- นักพัฒนาสามารถตรวจสอบกระบวนการ deployment ได้ใน Google Cloud Console

## Troubleshooting / การแก้ไขปัญหา

If the deployment fails:
1. Check the Cloud Build logs for error messages.
2. Ensure all required environment variables are correctly set in the Google Cloud project.
3. Verify that the service account has the necessary permissions.

For more detailed information on Google Cloud Build and Cloud Run, refer to the official Google Cloud documentation.

หากการ deployment ล้มเหลว:
1. ตรวจสอบ logs ของ Cloud Build เพื่อดูข้อความแสดงข้อผิดพลาด
2. ตรวจสอบให้แน่ใจว่าตัวแปรสภาพแวดล้อมที่จำเป็นทั้งหมดถูกตั้งค่าอย่างถูกต้องในโปรเจค Google Cloud
3. ตรวจสอบว่าบัญชีบริการมีสิทธิ์ที่จำเป็นครบถ้วน

สำหรับข้อมูลเพิ่มเติมเกี่ยวกับ Google Cloud Build และ Cloud Run โปรดดูเอกสารอย่างเป็นทางการของ Google Cloud