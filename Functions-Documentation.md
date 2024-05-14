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

```