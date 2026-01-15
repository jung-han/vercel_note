---
title: 불변성 유지를 위해 sort() 대신 toSorted() 사용
impact: MEDIUM-HIGH
impactDescription: React 상태의 뮤테이션(변조) 버그 방지
tags: javascript, arrays, immutability, react, state, mutation
---

## 불변성 유지를 위해 sort() 대신 toSorted() 사용

`.sort()`는 원본 배열을 직접 변경하기 때문에 React의 상태(state)나 props와 관련하여 예기치 않은 버그를 일으킬 수 있습니다. 원본을 변경하지 않고 정렬된 새 배열을 생성해주는 `.toSorted()`를 사용하세요.

**잘못된 예 (원본 배열을 직접 변경):**

```typescript
function UserList({ users }: { users: User[] }) {
  // users prop 배열이 직접 수정됨!
  const sorted = useMemo(
    () => users.sort((a, b) => a.name.localeCompare(b.name)),
    [users]
  )
  return <div>{sorted.map(renderUser)}</div>
}
```

**올바른 예 (새 배열 생성):**

```typescript
function UserList({ users }: { users: User[] }) {
  // 정렬된 새 배열을 생성하며 원본은 유지됨
  const sorted = useMemo(
    () => users.toSorted((a, b) => a.name.localeCompare(b.name)),
    [users]
  )
  return <div>{sorted.map(renderUser)}</div>
}
```

**React에서 이것이 중요한 이유:**

1. Props/State 뮤테이션은 React의 불변성 모델을 위반합니다. React는 props와 state를 읽기 전용으로 취급할 것을 기대합니다.
2. 부적절한 클로저 버그 유발 - 클로저(callback, effect) 내부에서 배열을 직접 수정하면 예기치 않은 동작으로 이어질 수 있습니다.

**브라우저 지원 (구형 브라우저 대응 방식):**

`.toSorted()`는 최신 브라우저(Chrome 110+, Safari 16+, Firefox 115+, Node.js 20+)에서 지원됩니다. 구형 환경에서는 전개 연산자를 사용하세요:

```typescript
// 구형 브라우저를 위한 대체 방식
const sorted = [...items].sort((a, b) => a.value - b.value);
```

**기타 불변 배열 메서드:**

- `.toSorted()` - 불변 정렬
- `.toReversed()` - 불변 반전
- `.toSpliced()` - 불변 수정(splice)
- `.with()` - 특정 요소의 불변 교체
