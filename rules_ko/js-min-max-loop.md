---
title: 정렬 대신 루프를 사용하여 최솟값/최댓값 찾기
impact: LOW
impactDescription: O(n log n) 대신 O(n) 소요
tags: javascript, arrays, performance, sorting, algorithms
---

## 정렬 대신 루프를 사용하여 최솟값/최댓값 찾기

가장 작거나 큰 요소를 찾으려면 배열을 한 번만 순회하면 됩니다. 정렬은 불필요하게 리소스를 낭비하며 더 느립니다.

**잘못된 예 (O(n log n) - 최신 항목을 찾기 위해 정렬):**

```typescript
interface Project {
  id: string;
  name: string;
  updatedAt: number;
}

function getLatestProject(projects: Project[]) {
  const sorted = [...projects].sort((a, b) => b.updatedAt - a.updatedAt);
  return sorted[0];
}
```

최댓값 하나를 찾기 위해 배열 전체를 정렬합니다.

**잘못된 예 (O(n log n) - 가장 오래된 항목과 최신 항목을 위해 정렬):**

```typescript
function getOldestAndNewest(projects: Project[]) {
  const sorted = [...projects].sort((a, b) => a.updatedAt - b.updatedAt);
  return { oldest: sorted[0], newest: sorted[sorted.length - 1] };
}
```

최솟값/최댓값만 필요한데도 여전히 불필요한 정렬을 수행합니다.

**올바른 예 (O(n) - 단일 루프):**

```typescript
function getLatestProject(projects: Project[]) {
  if (projects.length === 0) return null;

  let latest = projects[0];

  for (let i = 1; i < projects.length; i++) {
    if (projects[i].updatedAt > latest.updatedAt) {
      latest = projects[i];
    }
  }

  return latest;
}

function getOldestAndNewest(projects: Project[]) {
  if (projects.length === 0) return { oldest: null, newest: null };

  let oldest = projects[0];
  let newest = projects[0];

  for (let i = 1; i < projects.length; i++) {
    if (projects[i].updatedAt < oldest.updatedAt) oldest = projects[i];
    if (projects[i].updatedAt > newest.updatedAt) newest = projects[i];
  }

  return { oldest, newest };
}
```

배열을 한 번만 순회하며, 복사나 정렬 과정이 없습니다.

**대안 (작은 배열의 경우 Math.min/Math.max 사용):**

```typescript
const numbers = [5, 2, 8, 1, 9];
const min = Math.min(...numbers);
const max = Math.max(...numbers);
```

작은 배열에서는 잘 작동하지만, 전개 연산자(spread operator)의 제한으로 인해 매우 큰 배열에서는 성능이 저하될 수 있습니다. 안정성을 위해 루프 방식을 권장합니다.
