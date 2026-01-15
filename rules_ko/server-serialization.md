---
title: RSC 경계에서의 직렬화 최소화
impact: HIGH
impactDescription: 데이터 전송량 감소
tags: server, rsc, serialization, props
---

## RSC 경계에서의 직렬화 최소화

React 서버/클라이언트 경계에서는 모든 객체 프로퍼티가 문자열로 직렬화(serialization)되어 HTML 응답 및 후속 RSC 요청에 포함됩니다. 이 직렬화된 데이터 크기는 페이지 무게와 로딩 시간에 직접적인 영향을 미치므로 **데이터 크기가 매우 중요합니다.** 클라이언트에서 실제로 사용하는 필드만 전달하세요.

**잘못된 예 (필요 없는 50개의 필드를 모두 직렬화함):**

```tsx
async function Page() {
  const user = await fetchUser(); // 50개의 필드 포함
  return <Profile user={user} />;
}

('use client');
function Profile({ user }: { user: User }) {
  return <div>{user.name}</div>; // 실제로는 1개의 필드만 사용함
}
```

**올바른 예 (필요한 1개의 필드만 직렬화함):**

```tsx
async function Page() {
  const user = await fetchUser();
  return <Profile name={user.name} />;
}

('use client');
function Profile({ name }: { name: string }) {
  return <div>{name}</div>;
}
```
