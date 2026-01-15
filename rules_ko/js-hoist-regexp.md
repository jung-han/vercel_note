---
title: 정규표현식 생성 위치 최적화 (Hoist)
impact: LOW-MEDIUM
impactDescription: 불필요한 재생성 방지
tags: javascript, regexp, optimization, memoization
---

## 정규표현식 생성 위치 최적화 (Hoist)

정규표현식(RegExp)을 렌더링 함수 내부에서 생성하지 마세요. 모듈 스코프로 끌어올리거나(Hoist) `useMemo()`를 사용하여 메모이제이션하세요.

**잘못된 예 (렌더링마다 새로운 RegExp 생성):**

```tsx
function Highlighter({ text, query }: Props) {
  const regex = new RegExp(`(${query})`, 'gi')
  const parts = text.split(regex)
  return <>{parts.map((part, i) => ...)}</>
}
```

**올바른 예 (메모이제이션 또는 호이스팅):**

```tsx
const EMAIL_REGEX = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

function Highlighter({ text, query }: Props) {
  const regex = useMemo(
    () => new RegExp(`(${escapeRegex(query)})`, 'gi'),
    [query]
  )
  const parts = text.split(regex)
  return <>{parts.map((part, i) => ...)}</>
}
```

**주의: 전역 정규표현식은 가변 상태를 가짐**

전역 플래그(`/g`)를 가진 정규표현식은 `lastIndex` 상태를 유지하므로 주의가 필요합니다.

```typescript
const regex = /foo/g;
regex.test('foo'); // true, lastIndex = 3
regex.test('foo'); // false, lastIndex = 0 (처음부터 다시 시작)
```
