import { z } from 'zod';

const userResponseSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.string().email(),
  isActive: z.boolean(),
});

async function fetchUser(id: number) {
  const response = await fetch(`https://api.example.com/users/${id}`);
  const data = await response.json();
  
  try {
    const validatedUser = userResponseSchema.parse(data);
    return validatedUser;
  } catch (error) {
    if (error instanceof z.ZodError) {
      console.error('API response validation failed:', error.errors);
      throw new Error('Invalid API response');
    }
    throw error;
  }
}

// Usage in an API route or server component
// การใช้งานในเส้นทาง API หรือคอมโพเนนต์เซิร์ฟเวอร์
export async function GET(request: NextRequest) {
  try {
    const user = await fetchUser(1);
    return NextResponse.json(user);
  } catch (error) {
    return NextResponse.json({ error: 'Failed to fetch user' }, { status: 500 });
  }
}