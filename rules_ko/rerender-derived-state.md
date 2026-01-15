---
title: 파생된 상태 구독하기
impact: MEDIUM
impactDescription: 리렌더링 빈도 감소
tags: rerender, derived-state, media-query, optimization
---

## 파생된 상태 구독하기

연속적인 값 대신 파생된 불리언(boolean) 상태를 구독하여 리렌더링 빈도를 줄이세요.

**잘못된 예 (픽셀이 바뀔 때마다 리렌더링 발생):**

```tsx
function Sidebar() {
  const width = useWindowWidth()  // 계속해서 업데이트됨
  const isMobile = width < 768
  return <nav className={isMobile ? 'mobile' : 'desktop'}>
}
```

**올바른 예 (불리언 값이 바뀔 때만 리렌더링 발생):**

```tsx
function Sidebar() {
  const isMobile = useMediaQuery('(max-width: 767px)')
  return <nav className={isMobile ? 'mobile' : 'desktop'}>
}
```
