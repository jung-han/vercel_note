---
title: O(1) 조회를 위한 Set/Map 사용
impact: LOW-MEDIUM
impactDescription: O(n)에서 O(1)로 단축
tags: javascript, set, map, data-structures, performance
---

## O(1) 조회를 위한 Set/Map 사용

반복적인 포함 여부 확인이 필요한 경우 배열을 Set 또는 Map으로 변환하여 사용하세요.

**잘못된 예 (확인 시마다 O(n) 소요):**

```typescript
const allowedIds = ['a', 'b', 'c', ...]
items.filter(item => allowedIds.includes(item.id))
```

**올바른 예 (확인 시마다 O(1) 소요):**

```typescript
const allowedIds = new Set(['a', 'b', 'c', ...])
items.filter(item => allowedIds.has(item.id))
```
