---
title: UI 표시/숨김 시 Activity 컴포넌트 사용
impact: MEDIUM
impactDescription: 상태 및 DOM 상태 보존
tags: rendering, activity, visibility, state-preservation
---

## UI 표시/숨김 시 Activity 컴포넌트 사용

가시성을 자주 토글해야 하는 무거운 컴포넌트의 경우, React의 `<Activity>`를 사용하여 상태와 DOM을 보존하세요.

**사용법:**

```tsx
import { Activity } from 'react';

function Dropdown({ isOpen }: Props) {
  return (
    <Activity mode={isOpen ? 'visible' : 'hidden'}>
      <ExpensiveMenu />
    </Activity>
  );
}
```

불필요한 리렌더링과 상태 손실을 방지합니다.
