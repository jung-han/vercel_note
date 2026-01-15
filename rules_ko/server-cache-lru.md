---
title: 요청 간 공유를 위한 LRU 캐싱
impact: HIGH
impactDescription: 서로 다른 요청 간에도 캐시 데이터 공유
tags: server, cache, lru, cross-request
---

## 요청 간 공유를 위한 LRU 캐싱

`React.cache()`는 단일 요청 내에서만 작동합니다. 여러 요청에 걸쳐 공유되어야 하는 데이터(예: 사용자가 버튼 A를 누른 후 버튼 B를 연달아 누르는 경우)는 LRU(Least Recently Used) 캐시를 사용하세요.

**구현 예시:**

```typescript
import { LRUCache } from 'lru-cache';

const cache = new LRUCache<string, any>({
  max: 1000,
  ttl: 5 * 60 * 1000, // 5분
});

export async function getUser(id: string) {
  const cached = cache.get(id);
  if (cached) return cached;

  const user = await db.user.findUnique({ where: { id } });
  cache.set(id, user);
  return user;
}

// 요청 1: DB 쿼리 실행 후 결과 캐싱
// 요청 2: 캐시 히트(hit), DB 쿼리 없이 결과 반환
```

수 초 내에 동일한 데이터를 필요로 하는 여러 엔드포인트에 순차적으로 접근하는 경우에 사용하세요.

**Vercel의 [Fluid Compute](https://vercel.com/docs/fluid-compute) 환경:** 복수의 동시 요청이 동일한 함수 인스턴스와 캐시를 공유할 수 있어 LRU 캐싱이 매우 효과적입니다. Redis와 같은 외부 스토리지 없이도 요청 간에 캐시를 유지할 수 있습니다.

**전통적인 서버리스 환경:** 각 호출이 독립적으로 실행되므로 프로세스 간 캐싱을 위해서는 Redis 사용을 고려해야 합니다.

참고: [https://github.com/isaacs/node-lru-cache](https://github.com/isaacs/node-lru-cache)
