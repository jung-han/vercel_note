---
title: 스토리지 API 호출 캐싱
impact: LOW-MEDIUM
impactDescription: 비용이 큰 I/O 작업 감소
tags: javascript, localStorage, storage, caching, performance
---

## 스토리지 API 호출 캐싱

`localStorage`, `sessionStorage`, `document.cookie`는 동기적으로 작동하며 비용이 많이 듭니다. 읽기 결과를 메모리에 캐싱하세요.

**잘못된 예 (호출마다 스토리지를 읽음):**

```typescript
function getTheme() {
  return localStorage.getItem('theme') ?? 'light';
}
// 10번 호출하면 10번의 스토리지 읽기 발생
```

**올바른 예 (Map 캐시 사용):**

```typescript
const storageCache = new Map<string, string | null>();

function getLocalStorage(key: string) {
  if (!storageCache.has(key)) {
    storageCache.set(key, localStorage.getItem(key));
  }
  return storageCache.get(key);
}

function setLocalStorage(key: string, value: string) {
  localStorage.setItem(key, value);
  storageCache.set(key, value); // 캐시 동기화
}
```

Hook이 아닌 Map을 사용하면 React 컴포넌트뿐만 아니라 유틸리티, 이벤트 핸들러 등 어디서나 작동합니다.

**쿠키 캐싱:**

```typescript
let cookieCache: Record<string, string> | null = null;

function getCookie(name: string) {
  if (!cookieCache) {
    cookieCache = Object.fromEntries(document.cookie.split('; ').map((c) => c.split('=')));
  }
  return cookieCache[name];
}
```

**중요 (외부 변경 시 무효화):**

다른 탭에서 스토리지가 변경되거나 서버에서 쿠키가 설정되는 경우 캐시를 무효화해야 합니다.

```typescript
window.addEventListener('storage', (e) => {
  if (e.key) storageCache.delete(e.key);
});

document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'visible') {
    storageCache.clear();
  }
});
```
