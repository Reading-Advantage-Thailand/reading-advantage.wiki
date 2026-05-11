# API & Server Actions | API และแอ็กชันฝั่งเซิร์ฟเวอร์

Reading Advantage uses a hybrid approach: **Server Components** and **Server Actions** for standard web flows, and **API Routes** for real-time interactions and client-side operations.

## 🌐 API Routes (Next-Connect)
We use `next-connect` with `createEdgeRouter` to provide a robust, middleware-based API layer. This is found in `app/api/v1/...`.

### Pattern: Route Protection
All protected API routes must use the `protect` middleware. RBAC (Role-Based Access Control) is implemented via `restrictTo`.

```typescript
// app/api/v1/articles/[article_id]/route.ts
import { createEdgeRouter } from "next-connect";
import { protect, restrictTo } from "@/server/controllers/auth-controller";

const router = createEdgeRouter<NextRequest, RequestContext>();

router.use(protect); // Ensure user is logged in
router.get(getArticleById);
router.delete(restrictTo("ADMIN", "SYSTEM"), deleteArticle); // Admin only

export async function GET(request: NextRequest, ctx: RequestContext) {
  return router.run(request, ctx);
}
```

### Pattern: Request Context
The `protect` middleware attaches the validated user session to the request object:
```typescript
export interface ExtendedNextRequest extends NextRequest {
  session?: {
    user: User; // User object from Next-Auth
  };
}
```

---

## ⚡ Server Actions
Server Actions are used for UI-driven mutations that don't require complex client-side state management.

- **Security**: Always verify the session inside the action using `getServerSession(authOptions)` or `getCurrentUser()`.
- **Validation**: Inputs must be validated using **Zod**.
- **Revalidation**: Use `revalidatePath` or `revalidateTag` to update the cache after a mutation.

---

## 🔒 Security Mandates (ACTUAL Code Rules)

### 1. Never Trust Client IDs
Always derive the `userId` from the session on the server.
```typescript
// ✅ CORRECT:
const user = await getCurrentUser();
const userId = user.id;

// ❌ INCORRECT:
const { userId } = await request.json(); 
```

### 2. Standardized Error Handling
API controllers should use `NextResponse.json` with appropriate status codes (403 for unauthorized, 404 for missing resources, 500 for server errors).

```typescript
if (!session) {
  return NextResponse.json(
    { message: "Unauthorized - Please login to access this resource" },
    { status: 403 }
  );
}
```

---
*Next: [[Deployment-CI-CD]]*
