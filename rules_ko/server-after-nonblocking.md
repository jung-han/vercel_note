---
title: 비차단 작업을 위한 after() 사용
impact: MEDIUM
impactDescription: 응답 속도 향상
tags: server, async, logging, analytics, side-effects
---

## 비차단 작업을 위한 after() 사용

응답을 보낸 후에 실행되어야 하는 작업은 Next.js의 `after()`를 사용하여 예약하세요. 이를 통해 로깅, 분석 등의 부수 효과가 응답 전송을 지연시키는 것을 방지할 수 있습니다.

**잘못된 예 (응답 전송을 지연시킴):**

```tsx
import { logUserAction } from '@/app/utils';

export async function POST(request: Request) {
  // 데이터 변경 수행
  await updateDatabase(request);

  // 로깅 작업이 완료될 때까지 응답 전송이 차단됨
  const userAgent = request.headers.get('user-agent') || 'unknown';
  await logUserAction({ userAgent });

  return new Response(JSON.stringify({ status: 'success' }), {
    status: 200,
    headers: { 'Content-Type': 'application/json' },
  });
}
```

**올바른 예 (비차단 처리):**

```tsx
import { after } from 'next/server';
import { headers, cookies } from 'next/headers';
import { logUserAction } from '@/app/utils';

export async function POST(request: Request) {
  // 데이터 변경 수행
  await updateDatabase(request);

  // 응답 전송 후에 로깅 수행
  after(async () => {
    const userAgent = (await headers()).get('user-agent') || 'unknown';
    const sessionCookie = (await cookies()).get('session-id')?.value || 'anonymous';

    logUserAction({ sessionCookie, userAgent });
  });

  return new Response(JSON.stringify({ status: 'success' }), {
    status: 200,
    headers: { 'Content-Type': 'application/json' },
  });
}
```

응답은 즉시 전송되며, 로깅 작업은 백그라운드에서 처리됩니다.

**주요 활용 사례:**

- 분석 데이터 트래킹
- 감사 로그(Audit logging) 기록
- 알림 전송
- 캐시 무효화
- 정리 작업 (Cleanup tasks)

**중요 참고 사항:**

- `after()`는 응답이 실패하거나 리다이렉트되더라도 실행됩니다.
- Server Actions, Route Handlers, Server Components에서 모두 작동합니다.

참고: [https://nextjs.org/docs/app/api-reference/functions/after](https://nextjs.org/docs/app/api-reference/functions/after)
