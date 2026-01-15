---
title: 필요할 때까지 Await 지연하기
impact: HIGH
impactDescription: 사용되지 않는 코드 경로의 블로킹 방지
tags: async, await, conditional, optimization
---

## 필요할 때까지 Await 지연하기

`await` 연산을 실제로 사용되는 조건문 내부로 이동시켜, 해당 데이터가 필요 없는 코드 경로가 블로킹되는 것을 방지하세요.

**잘못된 예 (두 경로 모두 블로킹):**

```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  const userData = await fetchUserData(userId);

  if (skipProcessing) {
    // 즉시 반환하지만 데이터 조회를 기다림
    return { skipped: true };
  }

  // 이 경로에서만 userData가 필요함
  return processUserData(userData);
}
```

**올바른 예 (필요할 때만 블로킹):**

```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  if (skipProcessing) {
    // 기다리지 않고 즉시 반환
    return { skipped: true };
  }

  // 필요할 때만 데이터 조회
  const userData = await fetchUserData(userId);
  return processUserData(userData);
}
```

**또 다른 예시 (얼리 리턴 최적화):**

```typescript
// 잘못된 예: 항상 권한을 먼저 조회함
async function updateResource(resourceId: string, userId: string) {
  const permissions = await fetchPermissions(userId);
  const resource = await getResource(resourceId);

  if (!resource) {
    return { error: 'Not found' };
  }

  if (!permissions.canEdit) {
    return { error: 'Forbidden' };
  }

  return await updateResourceData(resource, permissions);
}

// 올바른 예: 필요할 때만 조회함
async function updateResource(resourceId: string, userId: string) {
  const resource = await getResource(resourceId);

  if (!resource) {
    return { error: 'Not found' };
  }

  const permissions = await fetchPermissions(userId);

  if (!permissions.canEdit) {
    return { error: 'Forbidden' };
  }

  return await updateResourceData(resource, permissions);
}
```

이 최적화는 건너뛰는 경로가 자주 실행되거나 지연되는 연산이 비용이 클 때 특히 유용합니다.
