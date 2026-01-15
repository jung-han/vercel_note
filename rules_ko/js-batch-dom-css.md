---
title: DOM CSS 변경 사항 일괄 처리
impact: MEDIUM
impactDescription: 리플로우/리페인트 횟수 감소
tags: javascript, dom, css, performance, reflow
---

## DOM CSS 변경 사항 일괄 처리

스타일 속성을 하나씩 변경하지 마세요. 여러 CSS 변경 사항을 클래스나 `cssText`를 사용하여 그룹화하면 브라우저 리플로우(reflow)를 최소화할 수 있습니다.

**잘못된 예 (여러 번의 리플로우 발생):**

```typescript
function updateElementStyles(element: HTMLElement) {
  // 각 행마다 리플로우가 트리거될 수 있음
  element.style.width = '100px';
  element.style.height = '200px';
  element.style.backgroundColor = 'blue';
  element.style.border = '1px solid black';
}
```

**올바른 예 (클래스 추가 - 단일 리플로우):**

```typescript
// CSS 파일
.highlighted-box {
  width: 100px;
  height: 200px;
  background-color: blue;
  border: 1px solid black;
}

// JavaScript
function updateElementStyles(element: HTMLElement) {
  element.classList.add('highlighted-box')
}
```

**올바른 예 (cssText 변경 - 단일 리플로우):**

```typescript
function updateElementStyles(element: HTMLElement) {
  element.style.cssText = `
    width: 100px;
    height: 200px;
    background-color: blue;
    border: 1px solid black;
  `;
}
```

**React 예시:**

```tsx
// 잘못된 예: 스타일을 하나씩 변경
function Box({ isHighlighted }: { isHighlighted: boolean }) {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (ref.current && isHighlighted) {
      ref.current.style.width = '100px';
      ref.current.style.height = '200px';
      ref.current.style.backgroundColor = 'blue';
    }
  }, [isHighlighted]);

  return <div ref={ref}>Content</div>;
}

// 올바른 예: 클래스 토글
function Box({ isHighlighted }: { isHighlighted: boolean }) {
  return <div className={isHighlighted ? 'highlighted-box' : ''}>Content</div>;
}
```

가능하면 인라인 스타일보다 CSS 클래스를 선호하세요. 클래스는 브라우저에 의해 캐싱되며 관심사 분리 측면에서도 더 좋습니다.
