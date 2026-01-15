---
title: 반복되는 조회를 위한 인덱스 맵 구축
impact: LOW-MEDIUM
impactDescription: 100만 번의 연산을 2,000번으로 단축
tags: javascript, map, indexing, optimization, performance
---

## 반복되는 조회를 위한 인덱스 맵 구축

동일한 키로 여러 번 `.find()`를 호출해야 하는 경우 Map을 사용하세요.

**잘못된 예 (조회당 O(n) 소요):**

```typescript
function processOrders(orders: Order[], users: User[]) {
  return orders.map((order) => ({
    ...order,
    user: users.find((u) => u.id === order.userId),
  }));
}
```

**올바른 예 (조회당 O(1) 소요):**

```typescript
function processOrders(orders: Order[], users: User[]) {
  const userById = new Map(users.map((u) => [u.id, u]));

  return orders.map((order) => ({
    ...order,
    user: userById.get(order.userId),
  }));
}
```

맵을 한 번 구축(O(n))하면, 이후의 모든 조회는 O(1)이 됩니다.
예: 1,000개 주문 × 1,000명 사용자 조회 시 100만 번의 연산이 약 2,000번의 연산으로 줄어듭니다.
