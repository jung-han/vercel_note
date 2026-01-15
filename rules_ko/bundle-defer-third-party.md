---
title: 비필수 서드파티 라이브러리 지연 로딩
impact: MEDIUM
impactDescription: 하이드레이션 이후 로드
tags: bundle, third-party, analytics, defer
---

## 비필수 서드파티 라이브러리 지연 로딩

분석(Analytics), 로깅, 에러 트래킹 등은 사용자 상호작용을 방해해서는 안 됩니다. 하이드레이션(hydration)이 완료된 후에 로드하세요.

**잘못된 예 (초기 번들에 포함되어 블로킹):**

```tsx
import { Analytics } from '@vercel/analytics/react';

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

**올바른 예 (하이드레이션 이후 로드):**

```tsx
import dynamic from 'next/dynamic';

const Analytics = dynamic(() => import('@vercel/analytics/react').then((m) => m.Analytics), {
  ssr: false,
});

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```
