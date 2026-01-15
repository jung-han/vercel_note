---
title: 배열 비교 시 길이 우선 확인
impact: MEDIUM-HIGH
impactDescription: 길이가 다를 때 불필요한 고비용 연산 방지
tags: javascript, arrays, performance, optimization, comparison
---

## 배열 비교 시 길이 우선 확인

배열을 비교할 때 고비용 연산(정렬, 깊은 비교, 직렬화 등)을 수행하기 전에 길이를 먼저 확인하세요. 길이가 다르면 배열은 같을 수 없습니다.

이 최적화는 이벤트 핸들러나 렌더링 루프와 같이 자주 실행되는 코드 경로(hot paths)에서 특히 가치가 높습니다.

**잘못된 예 (길이가 다르더라도 항상 고비용 비교 수행):**

```typescript
function hasChanges(current: string[], original: string[]) {
  // 길이가 다르더라도 항상 정렬하고 합침
  return current.sort().join() !== original.sort().join();
}
```

`current.length`가 5이고 `original.length`가 100인 경우에도 두 번의 O(n log n) 정렬이 실행됩니다. 또한 문자열을 합치고 비교하는 오버헤드도 발생합니다.

**올바른 예 (O(1) 길이 확인 우선):**

```typescript
function hasChanges(current: string[], original: string[]) {
  // 길이가 다르면 즉시 true 반환
  if (current.length !== original.length) {
    return true;
  }
  // 길이가 같을 때만 정렬/비교 수행
  const currentSorted = current.toSorted();
  const originalSorted = original.toSorted();
  for (let i = 0; i < currentSorted.length; i++) {
    if (currentSorted[i] !== originalSorted[i]) {
      return true;
    }
  }
  return false;
}
```

이 접근 방식이 더 효율적인 이유:

- 길이가 다를 때 정렬 및 합치기 오버헤드를 피함
- 합쳐진 문자열을 위한 메모리 소비를 피함 (대규모 배열에서 중요)
- 원본 배열을 변경하지 않음
- 차이점을 발견하는 즉시 조기 반환함
