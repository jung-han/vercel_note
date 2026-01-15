---
title: SVG 대신 래퍼 요소를 애니메이션화하기
impact: LOW
impactDescription: 하드웨어 가속 활성화
tags: rendering, svg, css, animation, performance
---

## SVG 대신 래퍼 요소를 애니메이션화하기

많은 브라우저가 SVG 요소 자체에 대한 CSS3 애니메이션에 하드웨어 가속을 지원하지 않습니다. SVG를 `<div>`로 감싸고 래퍼 요소를 애니메이션화하세요.

**잘못된 예 (SVG 직접 애니메이션 - 하드웨어 가속 미지원):**

```tsx
function LoadingSpinner() {
  return (
    <svg className="animate-spin" width="24" height="24" viewBox="0 0 24 24">
      <circle cx="12" cy="12" r="10" stroke="currentColor" />
    </svg>
  );
}
```

**올바른 예 (래퍼 div 애니메이션 - 하드웨어 가속 지원):**

```tsx
function LoadingSpinner() {
  return (
    <div className="animate-spin">
      <svg width="24" height="24" viewBox="0 0 24 24">
        <circle cx="12" cy="12" r="10" stroke="currentColor" />
      </svg>
    </div>
  );
}
```

이 규칙은 모든 CSS 트랜스폼 및 트랜지션(`transform`, `opacity`, `translate`, `scale`, `rotate`)에 적용됩니다. 래퍼 div를 사용하면 브라우저가 GPU 가속을 활용하여 더 부드러운 애니메이션을 구현할 수 있습니다.
