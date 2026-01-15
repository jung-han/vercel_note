---
title: 함수 조기 반환 (Early Return)
impact: LOW-MEDIUM
impactDescription: 불필요한 연산 방지
tags: javascript, functions, optimization, early-return
---

## 함수 조기 반환 (Early Return)

결과가 결정된 시점에 즉시 반환하여 불필요한 연산을 건너뛰세요.

**잘못된 예 (에러를 발견한 후에도 모든 항목을 계속 처리):**

```typescript
function validateUsers(users: User[]) {
  let hasError = false;
  let errorMessage = '';

  for (const user of users) {
    if (!user.email) {
      hasError = true;
      errorMessage = 'Email required';
    }
    if (!user.name) {
      hasError = true;
      errorMessage = 'Name required';
    }
    // 에러를 찾은 후에도 모든 사용자를 계속 확인합
  }

  return hasError ? { valid: false, error: errorMessage } : { valid: true };
}
```

**올바른 예 (첫 번째 에러 발견 시 즉시 반환):**

```typescript
function validateUsers(users: User[]) {
  for (const user of users) {
    if (!user.email) {
      return { valid: false, error: 'Email required' };
    }
    if (!user.name) {
      return { valid: false, error: 'Name required' };
    }
  }

  return { valid: true };
}
```
