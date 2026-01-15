---
title: 함수형 setState 업데이트 사용하기
impact: MEDIUM
impactDescription: 오래된 클로저 방지 및 불필요한 콜백 생성 억제
tags: react, hooks, useState, useCallback, callbacks, closures
---

## 함수형 setState 업데이트 사용하기

현재 상태 값을 기반으로 상태를 업데이트할 때는 상태 변수를 직접 참조하는 대신 setState의 함수형 업데이트 형식을 사용하세요. 이는 오래된 클로저(stale closures) 문제를 방지하고, 불필요한 의존성을 제거하며, 안정적인 콜백 참조를 만들어줍니다.

**잘못된 예 (상태를 의존성으로 가져와야 함):**

```tsx
function TodoList() {
  const [items, setItems] = useState(initialItems);

  // items에 의존하므로 items가 변경될 때마다 콜백이 재생성됩니다.
  const addItems = useCallback(
    (newItems: Item[]) => {
      setItems([...items, ...newItems]);
    },
    [items]
  ); // ❌ items 의존성으로 인한 재생성

  // 의존성을 빠뜨릴 경우 오래된 클로저 위험이 있습니다.
  const removeItem = useCallback((id: string) => {
    setItems(items.filter((item) => item.id !== id));
  }, []); // ❌ items 의존성이 빠짐 - 초기 items만 참조하게 됨!

  return <ItemsEditor items={items} onAdd={addItems} onRemove={removeItem} />;
}
```

첫 번째 콜백은 `items`가 변경될 때마다 재생성되어 자식 컴포넌트의 불필요한 리렌더링을 유발할 수 있습니다. 두 번째 콜백은 오래된 클로저 버그가 있어 항상 초기 `items` 값만을 참조하게 됩니다.

**올바른 예 (안정적인 콜백, 오래된 클로저 없음):**

```tsx
function TodoList() {
  const [items, setItems] = useState(initialItems);

  // 콜백이 재생성되지 않고 안정적으로 유지됩니다.
  const addItems = useCallback((newItems: Item[]) => {
    setItems((curr) => [...curr, ...newItems]);
  }, []); // ✅ 의존성 필요 없음

  // 항상 최신 상태를 사용하므로 오래된 클로저 위험이 없습니다.
  const removeItem = useCallback((id: string) => {
    setItems((curr) => curr.filter((item) => item.id !== id));
  }, []); // ✅ 안전하고 안정적임

  return <ItemsEditor items={items} onAdd={addItems} onRemove={removeItem} />;
}
```

**이점:**

1. **안정적인 콜백 참조** - 상태가 변경되어도 콜백이 재생성되지 않습니다.
2. **오래된 클로저 방지** - 항상 최신 상태 값을 기반으로 작업합니다.
3. **적은 의존성** - 의존성 배열이 단순해지고 메모리 누수 위험이 줄어듭니다.
4. **버그 예방** - React에서 가장 흔한 클로저 관련 버그 원인을 제거합니다.

**함수형 업데이트를 사용해야 할 때:**

- 현재 상태 값에 의존하여 setState를 수행하는 모든 경우
- useCallback/useMemo 내부에서 상태가 필요할 때
- 상태를 참조하는 이벤트 핸들러
- 상태를 업데이트하는 비동기 작업

**직접 업데이트가 괜찮은 경우:**

- 상태를 정적 값으로 설정할 때: `setCount(0)`
- props나 아규먼트 값으로만 설정할 때: `setName(newName)`
- 이전 값에 의존하지 않는 상태 변경

**참고:** 프로젝트에 [React Compiler](https://react.dev/learn/react-compiler)가 활성화되어 있다면 일부 케이스는 자동으로 최적화될 수 있지만, 논리적 정확성과 클로저 버그 방지를 위해 함수형 업데이트 사용을 여전히 권장합니다.
