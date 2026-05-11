# Localization (i18n) | การทำให้รองรับหลายภาษา

Reading Advantage is a bilingual platform supporting **English** and **Thai**. We use the **`next-international`** library for type-safe translations in both Client and Server components.

## 📁 Locale Files | ไฟล์คำแปล
All translations are stored as TypeScript objects in the `locales/` directory:
- **`locales/en.ts`**: English source.
- **`locales/th.ts`**: Thai source.

These files are strongly typed. Adding a key to one requires adding it to the other to satisfy the TypeScript compiler.

---

## 🏗 Implementation Patterns | รูปแบบการใช้งาน

### 1. In Server Components / Actions
Use `getI18n()` or `getScopedI18n()` to retrieve translations on the server.
```typescript
import { getI18n } from "@/locales/server";

export default async function Page() {
  const t = await getI18n();
  return <h1>{t('welcome')}</h1>;
}
```

### 2. In Client Components
Use the `useI18n()` or `useScopedI18n()` hook.
```typescript
"use client"
import { useScopedI18n } from "@/locales/client";

export function WelcomeComponent() {
  const t = useScopedI18n('auth.login');
  return <button>{t('signIn')}</button>;
}
```

---

## 🌐 Language Switching | การสลับภาษา
Language selection is managed via the **`LocaleSwitcher`** component (`components/switchers/locale-switcher.tsx`).

1. **Detection**: The user's preferred language is initially detected from the browser headers or the `[locale]` URL parameter.
2. **Persistence**: The choice is stored in a cookie, ensuring the setting persists across sessions.
3. **Dynamic Routing**: We use the Next.js middleware to handle the `/[locale]/...` URL structure.

---

## 🛠 Best Practices | แนวปฏิบัติที่ดีที่สุด

1. **Avoid Hardcoded Strings**: Never hardcode user-facing text in components. Always add it to the locale files.
2. **Scoped Hooks**: Use `useScopedI18n` for complex components to reduce the size of the translation bundle sent to the client.
3. **Placeholders**: Use curly braces for dynamic content: `t('welcomeUser', { name: 'John' })`.

---
*Next: [[Architecture]]*
