---
title: 독립적 작업을 위한 Promise.all()
impact: CRITICAL
impactDescription: 2-10배 성능 향상
tags: async, parallelization, promises, waterfalls
---

## 독립적 작업을 위한 Promise.all()

비동기 작업 간에 상호 의존성이 없는 경우, `Promise.all()`을 사용하여 병렬로 실행하세요.

**잘못된 예 (순차 실행, 3번의 네트워크 왕복 발생):**

```typescript
const user = await fetchUser();
const posts = await fetchPosts();
const comments = await fetchComments();
```

**올바른 예 (병렬 실행, 1번의 네트워크 왕복으로 처리):**

```typescript
const [user, posts, comments] = await Promise.all([fetchUser(), fetchPosts(), fetchComments()]);
```
