# Testing with Jest & RTL | การทดสอบด้วย Jest และ RTL

Reading Advantage uses **Jest** and **React Testing Library (RTL)** for unit and integration testing.

## ⚙️ Configuration | การตั้งค่า
- **Runner**: Jest.
- **Environment**: `jest-environment-jsdom`.
- **Setup**: `jest.setup.ts`.
- **Mocking**: We use custom mocks for **Firebase** and **Next-Auth** to isolate our tests from external services.

---

## 📂 Test Structure | โครงสร้างการทดสอบ

Tests are located in two primary places:
1. **`__test__/`**: Contains general unit tests for utilities and logic.
2. **Co-located**: Component-specific tests (e.g., `components/ui/button.test.tsx`) are stored alongside the source code.

---

## 🛠 Running Tests | การรันเทสต์

We use standard npm scripts for testing:

```bash
# Run all tests
npm test

# Run tests in watch mode (recommended during development)
npm run test:watch
```

---

## 🧪 Testing Patterns | รูปแบบการทดสอบ

### 1. Utility Testing
Pure functions in `lib/` or `utils/` are tested with standard Jest expectations.

```typescript
// Example: Testing level calculation
test('calculates correct RA level for simple text', () => {
  const result = calculateLevel("Hello world", "A1-");
  expect(result.raLevel).toBe(1);
});
```

### 2. Component Testing (RTL)
We test components by simulating user interactions and asserting that the DOM updates correctly.
- **Priority**: Test behavior, not implementation details.
- **Accessibility**: Use `screen.getByRole` to ensure elements are accessible.

### 3. Hook Testing
Custom hooks (in `hooks/`) are tested using `renderHook` from RTL to verify state updates and effect triggers.

---

## 🚫 What We Don't Test (Yet)
- **AI Outputs**: We do not unit test the exact strings returned by OpenAI/Google, as they are non-deterministic. Instead, we test the *parsers* and *validators* (Zod) that handle those outputs.
- **Database**: Prisma interactions are generally mocked or tested in integration environments rather than local unit tests.

---
*Next: [[Architecture]]*
