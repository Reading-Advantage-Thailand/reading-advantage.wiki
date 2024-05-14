# Utility Functions Documentation

## `cn`

Combines multiple CSS class names and resolves Tailwind CSS conflicts.

### Usage

```typescript
import { cn } from "@/utils";

const buttonClass = cn("btn", "btn-primary", { "btn-large": isLarge });
```

## `formatDate`

Converts an ISO 8601 date string into a human-readable "time ago" format.

### Usage

```typescript
import { formatDate } from "@/utils";

const timeAgo = formatDate("2024-05-11T14:42:23.400Z"); // "2 hours ago"
```

## `formatTimestamp`

Converts a Firestore timestamp into a human-readable "time ago" format.

### Usage

```typescript
import { formatTimestamp } from "@/utils";

const timestamp = { _seconds: 1652364000, _nanoseconds: 0 };
const timeAgo = formatTimestamp(timestamp); // "2 hours ago"
```

## `camelToSentenceCase`

Converts a camelCase string into a sentence case string.

### Usage

```typescript
import { camelToSentenceCase } from "@/utils";

const sentence = camelToSentenceCase("thisIsAnExample"); // "This is an example"
```

## `splitTextIntoSentences`

Splits the given content into sentences, handling newline characters and abbreviations.

### Usage

```typescript
import { splitTextIntoSentences } from "@/utils";

const content = "Hello world. This is a test.";
const sentences = splitTextIntoSentences(content); // ["Hello world.", "This is a test."]
```

## `levelCalculation`

Determines the CEFR and RA levels based on experience points (XP).

### Usage

```typescript
import { levelCalculation } from "@/utils";

const levelInfo = levelCalculation(15000); // { cefrLevel: "A0+", raLevel: 2 }
```

## `getPreviousData`

Fetches a user's previous CEFR level and XP from a server.

### Usage

```typescript
import { getPreviousData } from "@/utils";

(async () => {
  const userId = "user123";
  const previousData = await getPreviousData(userId);
  console.log(previousData); // { cefrLevel: "A1", previousXp: 18000 }
})();
```

## `updateScore`

Updates a user's XP and recalculates their CEFR and RA levels, optionally updating the session.

### Usage

```typescript
import { updateScore } from "@/utils";

(async () => {
  const userId = "user123";
  const newXP = 2000;
  const response = await updateScore(newXP, userId);
  console.log(response); // { message: "success" }
})();

```

# Utility Functions Documentation

This documentation provides an overview of various utility functions used in a Next.js 13 application. These functions range from CSS class merging to date formatting, text manipulation, and user data management.

## cn Function

```typescript
import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

### Description
Combines multiple CSS class names using `clsx` and merges them with `twMerge` to resolve Tailwind CSS conflicts.

### Usage
Useful for dynamically setting class names in a React component.

---

## formatDate Function

```typescript
export function formatDate(updatedAt: string): string {
  const date = new Date(updatedAt);
  const now = new Date();
  const diff = now.getTime() - date.getTime();
  const seconds = Math.floor(diff / 1000);
  const minutes = Math.floor(seconds / 60);
  const hours = Math.floor(minutes / 60);
  const days = Math.floor(hours / 24);
  const months = Math.floor(days / 30);
  const years = Math.floor(months / 12);

  if (years > 0) {
    return years === 1 ? "1 year ago" : `${years} years ago`;
  } else if (months > 0) {
    return months === 1 ? "1 month ago" : `${months} months ago`;
  } else if (days > 0) {
    return days === 1 ? "1 day ago" : `${days} days ago`;
  } else if (hours > 0) {
    return hours === 1 ? "1 hour ago" : `${hours} hours ago`;
  } else if (minutes > 0) {
    return minutes === 1 ? "1 minute ago" : `${minutes} minutes ago`;
  } else {
    return seconds === 1 ? "1 second ago" : `${seconds} seconds ago`;
  }
}
```

### Description
Converts an ISO 8601 date string into a human-readable "time ago" format.

### Usage
Displaying relative time for timestamps, such as "2 hours ago."

---

## formatTimestamp Function

```typescript
export function formatTimestamp(updatedAt: { _seconds: number; _nanoseconds: number }): string {
  const currentDate = new Date();
  const updatedDate = new Date(updatedAt._seconds * 1000);

  const timeDifferenceInSeconds = Math.floor(
    (currentDate.getTime() - updatedDate.getTime()) / 1000
  );

  if (timeDifferenceInSeconds < 60) {
    return `${timeDifferenceInSeconds} seconds ago`;
  } else if (timeDifferenceInSeconds < 3600) {
    const minutes = Math.floor(timeDifferenceInSeconds / 60);
    return `${minutes} ${minutes === 1 ? "minute" : "minutes"} ago`;
  } else if (timeDifferenceInSeconds < 86400) {
    const hours = Math.floor(timeDifferenceInSeconds / 3600);
    return `${hours} ${hours === 1 ? "hour" : "hours"} ago`;
  } else {
    const days = Math.floor(timeDifferenceInSeconds / 86400);
    return `${days} ${days === 1 ? "day" : "days"} ago`;
  }
}
```

### Description
Converts a Firestore timestamp into a human-readable "time ago" format.

### Usage
Similar to `formatDate`, but specifically for Firestore timestamps.

---

## camelToSentenceCase Function

```typescript
export function camelToSentenceCase(str: string) {
  return str
    .replace(/([A-Z])/g, " $1")
    .replace(/^./, (str) => str.toUpperCase());
}
```

### Description
Converts camelCase strings into sentence case.

### Usage
Formatting camelCase variable names into more readable text.

---

## splitTextIntoSentences Function

```typescript
import Tokenizer from "sentence-tokenizer";

export function splitTextIntoSentences(content: string): string[] {
  const regex = /(\n\n|\n|\\n\\n|\\n)/g;
  if (content.match(regex)) {
    const replaced = content.replace(regex, '');
    const sentences = replaced.split(/(?<!\b(?:Mr|Mrs|Dr|Ms|St|Ave|Rd|Blvd|Ph|D|Jr|Sr|Co|Inc|Ltd|Corp|Jan|Feb|Mar|Apr|Jun|Jul|Aug|Sep|Oct|Nov|Dec)\.)(?<!\b(?:Mr|Mrs|Dr|Ms|St|Ave|Rd|Blvd|Ph|D|Jr|Sr|Co|Inc|Ltd|Corp|Jan|Feb|Mar|Apr|Jun|Jul|Aug|Sep|Oct|Nov|Dec))\./).filter((sentence) => sentence.length > 0);
    return sentences;
  } else {
    const tokenizer = new Tokenizer();
    tokenizer.setEntry(content);
    const sentences = tokenizer.getSentences();
    return sentences;
  }
}
```

### Description
Splits text content into sentences, handling newline characters and abbreviations.

### Usage
Breaking down large text blocks into manageable sentences for further processing or display.

---

## levelCalculation Function

```typescript
export function levelCalculation(xp: number) {
  const levels = [
    { min: 0, max: 4999, cefrLevel: "A0-", raLevel: 0 },
    { min: 5000, max: 10999, cefrLevel: "A0", raLevel: 1 },
    { min: 11000, max: 17999, cefrLevel: "A0+", raLevel: 2 },
    { min: 18000, max: 25999, cefrLevel: "A1", raLevel: 3 },
    { min: 26000, max: 34999, cefrLevel: "A1+", raLevel: 4 },
    { min: 35000, max: 44999, cefrLevel: "A2-", raLevel: 5 },
    { min: 45000, max: 55999, cefrLevel: "A2", raLevel: 6 },
    { min: 56000, max: 67999, cefrLevel: "A2+", raLevel: 7 },
    { min: 68000, max: 80999, cefrLevel: "B1-", raLevel: 8 },
    { min: 81000, max: 94999, cefrLevel: "B1", raLevel: 9 },
    { min: 95000, max: 109999, cefrLevel: "B1+", raLevel: 10 },
    { min: 110000, max: 125999, cefrLevel: "B2-", raLevel: 11 },
    { min: 126000, max: 142999, cefrLevel: "B2", raLevel: 12 },
    { min: 143000, max: 160999, cefrLevel: "B2+", raLevel: 13 },
    { min: 161000, max: 179999, cefrLevel: "C1-", raLevel: 14 },
    { min: 180000, max: 199999, cefrLevel: "C1", raLevel: 15 },
    { min: 200000, max: 220999, cefrLevel: "C1+", raLevel: 16 },
    { min: 221000, max: 242999, cefrLevel: "C2-", raLevel: 17 },
    { min: 243000, max: 243000, cefrLevel: "C2", raLevel: 18 },
  ];

  for (let level of levels) {
    if (xp >= level.min && xp <= level.max) {
      return { cefrLevel: level.cefrLevel, raLevel: level.raLevel };
    }
  }

  return { cefrLevel: "", raLevel: "" };
}
```

### Description
Determines the CEFR and RA levels based on experience points (XP).

### Usage
Leveling system for educational or gamified applications.

---

## getPreviousData Function

```typescript
import axios from "axios";

export async function getPreviousData(userId: string) {
  try {
    const response = await axios.get(`/api/users/${userId}`);
    if (response.status === 400) {
      throw new Error("User not found");
    }
    const data = response.data;
    const cefrLevel = data.data.cefrLevel;
    const previousXp = data.data.xp;
    return { cefrLevel, previousXp };
  } catch (error) {
    console.log("Error:", error);
  }
}
```

### Description
Fetches a user's previous CEFR level and XP from a server.

### Usage
Retrieve user data for updates or calculations.

---

## updateScore Function

```typescript
export async function updateScore(xp: number, userId: string, updateSession?: Function) {
  try {
    const previousData = await getPreviousData(userId);
    const cefrLevel = previousData?.cefrLevel;
    let previousXp = previousData?.previousXp;
    let newScore = 0;

    if (cefrLevel === "") {
      previousXp = 0;
      newScore = previousXp + xp;
    } else {
      newScore = previous

Xp + xp;
    }

    const response = await fetch(`/api/users/${userId}`, {
      method: "PATCH",
      body: JSON.stringify({
        xp: newScore,
        level: levelCalculation(newScore).raLevel,
        cefrLevel: levelCalculation(newScore).cefrLevel,
      }),
    });

    const data = await response.json();
    (await updateSession)
      ? {
          user: {
            xp: previousXp + newScore,
            level: levelCalculation(xp).raLevel,
            cefrLevel: levelCalculation(xp).cefrLevel,
          },
        }
      : null;

    return new Response(
      JSON.stringify({
        message: "success",
      }),
      { status: 201 }
    );
  } catch (error) {
    return new Response(
      JSON.stringify({
        message: error,
      }),
      { status: 501 }
    );
  }
}
```

### Description
Updates a user's XP and recalculates their CEFR and RA levels, optionally updating the session.

### Usage
Managing and updating user scores and levels in a system.
