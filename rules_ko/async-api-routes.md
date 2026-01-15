---
title: API 라우트의 워터폴 체인 방지
impact: CRITICAL
impactDescription: 2-10배 성능 향상
tags: api-routes, server-actions, waterfalls, parallelization
---

## API 라우트의 워터폴 체인 방지

API 라우트나 서버 액션에서 독립적인 작업은 즉시 시작하세요. 나중에 await 하더라도 실행은 미리 시작되어야 합니다.

**잘못된 예 (config는 auth를 기다리고, data는 둘 다 기다림):**

```typescript
export async function GET(request: Request) {
  const session = await auth();
  const config = await fetchConfig();
  const data = await fetchData(session.user.id);
  return Response.json({ data, config });
}
```

**올바른 예 (auth와 config가 병렬로 즉시 시작됨):**

```typescript
export async function GET(request: Request) {
  const sessionPromise = auth();
  const configPromise = fetchConfig();
  const session = await sessionPromise;
  const [config, data] = await Promise.all([configPromise, fetchData(session.user.id)]);
  return Response.json({ data, config });
}
```

더 복잡한 의존성 체인이 있는 작업의 경우, `better-all`을 사용하여 병렬성을 극대화하세요 (의존성 기반 병렬화 참조).
