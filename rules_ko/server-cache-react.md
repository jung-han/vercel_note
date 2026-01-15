---
title: React.cache()를 이용한 요청 내 중복 제거
impact: MEDIUM
impactDescription: 단일 요청 내에서 중복 작업 제거
tags: server, cache, react-cache, deduplication
---

## React.cache()를 이용한 요청 내 중복 제거

서버 측 요청 중복 제거를 위해 `React.cache()`를 사용하세요. 인증 확인이나 데이터베이스 쿼리에 특히 유용합니다.

**사용법:**

```typescript
import { cache } from 'react';

export const getCurrentUser = cache(async () => {
  const session = await auth();
  if (!session?.user?.id) return null;
  return await db.user.findUnique({
    where: { id: session.user.id },
  });
});
```

단일 요청 내에서는 `getCurrentUser()`를 여러 번 호출하더라도 실제 쿼리는 단 한 번만 실행됩니다.
