---
title: 지연 상태 초기화 사용하기 (Lazy State Initialization)
impact: MEDIUM
impactDescription: 매 렌더링 시 발생하는 불필요한 연산 방지
tags: react, hooks, useState, performance, initialization
---

## 지연 상태 초기화 사용하기 (Lazy State Initialization)

계산 비용이 큰 초기값의 경우 `useState`에 함수를 전달하세요. 함수 형식을 사용하지 않으면, 초기값은 한 번만 사용됨에도 불구하고 매 렌더링마다 초기화 로직이 실행됩니다.

**잘못된 예 (매 렌더링마다 실행됨):**

```tsx
function FilteredList({ items }: { items: Item[] }) {
  // 초기화 이후에도 매 렌더링마다 buildSearchIndex()가 실행됩니다.
  const [searchIndex, setSearchIndex] = useState(buildSearchIndex(items));
  const [query, setQuery] = useState('');

  // query가 변경되어 리렌더링될 때도 buildSearchIndex가 불필요하게 다시 실행됩니다.
  return <SearchResults index={searchIndex} query={query} />;
}

function UserProfile() {
  // 매 렌더링마다 JSON.parse가 실행됩니다.
  const [settings, setSettings] = useState(JSON.parse(localStorage.getItem('settings') || '{}'));

  return <SettingsForm settings={settings} onChange={setSettings} />;
}
```

**올바른 예 (단 한 번만 실행됨):**

```tsx
function FilteredList({ items }: { items: Item[] }) {
  // buildSearchIndex()는 초기 렌더링 시에만 실행됩니다.
  const [searchIndex, setSearchIndex] = useState(() => buildSearchIndex(items));
  const [query, setQuery] = useState('');

  return <SearchResults index={searchIndex} query={query} />;
}

function UserProfile() {
  // JSON.parse는 초기 렌더링 시에만 실행됩니다.
  const [settings, setSettings] = useState(() => {
    const stored = localStorage.getItem('settings');
    return stored ? JSON.parse(stored) : {};
  });

  return <SettingsForm settings={settings} onChange={setSettings} />;
}
```

localStorage/sessionStorage에서 값을 읽어오거나, 복잡한 데이터 구조(인덱스, 맵 등)를 구축하거나, DOM을 직접 읽거나, 무거운 데이터 변환을 수행할 때 지연 초기화를 사용하세요.

단순한 원시 값(`useState(0)`), 직접적인 참조(`useState(props.value)`), 또는 비용이 적은 리터럴(`useState({})`)의 경우 함수 형식을 사용할 필요가 없습니다.
