---
title: 비긴급 업데이트를 위한 Transition 사용
impact: MEDIUM
impactDescription: UI 응답성 유지
tags: rerender, transitions, startTransition, performance
---

## 비긴급 업데이트를 위한 Transition 사용

빈번하게 발생하지만 긴급하지 않은 상태 업데이트는 Transition으로 표시하여 UI의 응답성을 유지하세요.

**잘못된 예 (스크롤 시마다 UI를 차단함):**

```tsx
function ScrollTracker() {
  const [scrollY, setScrollY] = useState(0);
  useEffect(() => {
    const handler = () => setScrollY(window.scrollY);
    window.addEventListener('scroll', handler, { passive: true });
    return () => window.removeEventListener('scroll', handler);
  }, []);
}
```

**올바른 예 (비차단 업데이트):**

```tsx
import { startTransition } from 'react';

function ScrollTracker() {
  const [scrollY, setScrollY] = useState(0);
  useEffect(() => {
    const handler = () => {
      startTransition(() => setScrollY(window.scrollY));
    };
    window.addEventListener('scroll', handler, { passive: true });
    return () => window.removeEventListener('scroll', handler);
  }, []);
}
```
