---
title: 정적 JSX 요소 추출 (Hoist)
impact: LOW
impactDescription: 불필요한 재생성 방지
tags: rendering, jsx, static, optimization
---

## 정적 JSX 요소 추출 (Hoist)

렌더링 시마다 재생성되는 것을 방지하기 위해 컴포넌트 외부로 정적 JSX를 추출하세요.

**잘못된 예 (렌더링마다 요소를 재생성):**

```tsx
function LoadingSkeleton() {
  return <div className="animate-pulse h-20 bg-gray-200" />;
}

function Container() {
  return <div>{loading && <LoadingSkeleton />}</div>;
}
```

**올바른 예 (동일한 요소 재사용):**

```tsx
const loadingSkeleton = <div className="animate-pulse h-20 bg-gray-200" />;

function Container() {
  return <div>{loading && loadingSkeleton}</div>;
}
```

이 방식은 매 렌더링마다 생성 비용이 큰 대규모 정적 SVG 노드를 처리할 때 특히 유용합니다.

**참고:** 프로젝트에 [React Compiler](https://react.dev/learn/react-compiler)가 활성화되어 있다면, 컴파일러가 자동으로 정적 JSX 요소를 호이스팅하고 리렌더링을 최적화하므로 별도의 수동 호이스팅은 필요하지 않습니다.
