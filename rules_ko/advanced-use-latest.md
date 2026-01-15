---
title: 안정적인 콜백 Ref를 위한 useLatest
impact: LOW
impactDescription: Effect 재실행 방지
tags: advanced, hooks, useLatest, refs, optimization
---

## 안정적인 콜백 Ref를 위한 useLatest

의존성 배열에 추가하지 않고도 콜백에서 최신 값을 참조하세요. 클로저 문제를 피하면서 Effect의 불필요한 재실행을 방지합니다.

**구현:**

```typescript
function useLatest<T>(value: T) {
  const ref = useRef(value);
  useEffect(() => {
    ref.current = value;
  }, [value]);
  return ref;
}
```

**잘못된 예 (콜백이 바뀔 때마다 Effect 재실행):**

```tsx
function SearchInput({ onSearch }: { onSearch: (q: string) => void }) {
  const [query, setQuery] = useState('');

  useEffect(() => {
    const timeout = setTimeout(() => onSearch(query), 300);
    return () => clearTimeout(timeout);
  }, [query, onSearch]);
}
```

**올바른 예 (안정적인 Effect, 최신 콜백 참조):**

```tsx
function SearchInput({ onSearch }: { onSearch: (q: string) => void }) {
  const [query, setQuery] = useState('');
  const onSearchRef = useLatest(onSearch);

  useEffect(() => {
    const timeout = setTimeout(() => onSearchRef.current(query), 300);
    return () => clearTimeout(timeout);
  }, [query]);
}
```
