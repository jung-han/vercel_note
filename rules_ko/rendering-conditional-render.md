---
title: 명시적인 조건부 렌더링 사용
impact: LOW
impactDescription: 0이나 NaN이 렌더링되는 것을 방지
tags: rendering, conditional, jsx, falsy-values
---

## 명시적인 조건부 렌더링 사용

조건문이 `0`, `NaN` 또는 화면에 렌더링될 수 있는 기타 거짓(falsy) 값일 경우, `&&` 연산자 대신 명시적인 삼항 연산자(`? :`)를 사용하세요.

**잘못된 예 (count가 0일 때 "0"이 렌더링됨):**

```tsx
function Badge({ count }: { count: number }) {
  return <div>{count && <span className="badge">{count}</span>}</div>;
}

// count = 0일 때 결과: <div>0</div>
// count = 5일 때 결과: <div><span class="badge">5</span></div>
```

**올바른 예 (count가 0일 때 아무것도 렌더링되지 않음):**

```tsx
function Badge({ count }: { count: number }) {
  return <div>{count > 0 ? <span className="badge">{count}</span> : null}</div>;
}

// count = 0일 때 결과: <div></div>
// count = 5일 때 결과: <div><span class="badge">5</span></div>
```
