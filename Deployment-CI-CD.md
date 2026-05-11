# Deployment & CI/CD | การปรับใช้และกระบวนการ CI/CD

Reading Advantage is deployed as a containerized application on **Google Cloud Run**, managed by **Google Cloud Build**.

## 🚀 Infrastructure | โครงสร้างพื้นฐาน
- **Platform**: Google Cloud Run (Fully managed, serverless).
- **Region**: `asia-southeast1` (Singapore).
- **Instance Config**: 1-2 vCPU, 2GB RAM.
- **Scaling**: Autoscaling from 0 to 10+ instances based on traffic.

---

## 🏗 CI/CD Pipeline | กระบวนการ CI/CD

The pipeline is triggered automatically on every push or merge to the `main` branch.

### 1. Build Phase (Cloud Build)
- **Environment**: Pulls build arguments (API keys, secrets) from GCP Secret Manager.
- **Prisma**: Runs `prisma generate` to ensure the client is ready.
- **Next.js**: Runs `next build`.
- **Optimization**: Uses **Standalone Output Mode** to reduce the final Docker image size by up to 80%.

### 2. Containerization (Docker)
We use a multi-stage Docker build:
- **Build Stage**: Installs all deps and builds the app.
- **Runner Stage**: Only copies the `.next/standalone` folder and required static assets.
- **Image Registry**: Pushes to Google Container Registry (GCR).

### 3. Deploy Phase (Cloud Run)
- Deploys the new image to Cloud Run.
- **Zero Downtime**: Uses traffic splitting to ensure the new version is healthy before switching 100% of users.

---

## 🛠 Deployment Best Practices

### 🖼 Image Optimization
We use the `sharp` library for efficient image resizing. This is critical for performance on mobile devices.
```bash
npm install sharp
```

### 📦 Standalone Mode
Ensure `output: 'standalone'` is set in `next.config.ts`. This bundles only the necessary node_modules into the output.

### 💾 Caching
- **Static Assets**: Cached at the edge via Cloud CDN.
- **Data Cache**: Next.js Data Cache is stored in-memory (per instance). For high-scale, we plan to move to a Redis-backed cache handler.

---

## 🐞 Troubleshooting Deployments
1. **Logs**: Check **GCP Cloud Logging** for runtime errors.
2. **Build Failures**: Check **Cloud Build** console. Common issues include missing environment variables or Prisma schema mismatches.
3. **Database Migrations**: We run `prisma migrate deploy` as part of the startup script or a pre-deploy job.

---
*Last Updated: May 2026*