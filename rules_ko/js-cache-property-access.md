---
title: 루프 내 프로퍼티 접근 캐싱
impact: LOW-MEDIUM
impactDescription: 룩업 횟수 감소
tags: javascript, loops, optimization, caching
---

## 루프 내 프로퍼티 접근 캐싱

빈번하게 실행되는 코드 경로(hot path)에서는 객체 프로퍼티 조회를 캐싱하세요.

**잘못된 예 (N번 반복당 3번의 룩업 발생):**

```typescript
for (let i = 0; i < arr.length; i++) {
  process(obj.config.settings.value);
}
```

**올바른 예 (전체에서 단 1번만 룩업):**

```typescript
const value = obj.config.settings.value;
const len = arr.length;
for (let i = 0; i < len; i++) {
  process(value);
}
```
