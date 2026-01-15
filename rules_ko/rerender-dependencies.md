---
title: Effect 의존성 범위 좁히기
impact: LOW
impactDescription: Effect 재실행 최소화
tags: rerender, useEffect, dependencies, optimization
---

## Effect 의존성 범위 좁히기

객체 전체 대신 필요한 원시 값(primitive)을 의존성으로 지정하여 Effect의 불필요한 재실행을 최소화하세요.

**잘못된 예 (user 객체의 어떤 필드라도 변경되면 재실행됨):**

```tsx
useEffect(() => {
  console.log(user.id);
}, [user]);
```

**올바른 예 (id가 변경될 때만 재실행됨):**

```tsx
useEffect(() => {
  console.log(user.id);
}, [user.id]);
```

**파생된 상태의 경우 Effect 외부에서 계산하세요:**

```tsx
// 잘못된 예: width가 767, 766, 765일 때마다 계속 실행됨
useEffect(() => {
  if (width < 768) {
    enableMobileMode();
  }
}, [width]);

// 올바른 예: boolean 값이 바뀔 때만 실행됨
const isMobile = width < 768;
useEffect(() => {
  if (isMobile) {
    enableMobileMode();
  }
}, [isMobile]);
```
