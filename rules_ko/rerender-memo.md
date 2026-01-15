---
title: 메모이제이션된 컴포넌트로 추출하기
impact: MEDIUM
impactDescription: 조기 반환(Early Return) 활성화
tags: rerender, memo, useMemo, optimization
---

## 메모이제이션된 컴포넌트로 추출하기

비용이 큰 작업을 메모이제이션된 컴포넌트로 추출하여, 실제 연산이 수행되기 전에 조기 반환(early return)이 가능하도록 하세요.

**잘못된 예 (로딩 중에도 아바타 관련 연산을 수행함):**

```tsx
function Profile({ user, loading }: Props) {
  const avatar = useMemo(() => {
    const id = computeAvatarId(user);
    return <Avatar id={id} />;
  }, [user]);

  if (loading) return <Skeleton />;
  return <div>{avatar}</div>;
}
```

**올바른 예 (로딩 중에는 연산을 건너뜀):**

```tsx
const UserAvatar = memo(function UserAvatar({ user }: { user: User }) {
  const id = useMemo(() => computeAvatarId(user), [user]);
  return <Avatar id={id} />;
});

function Profile({ user, loading }: Props) {
  if (loading) return <Skeleton />;
  return (
    <div>
      <UserAvatar user={user} />
    </div>
  );
}
```

**참고:** 프로젝트에 [React Compiler](https://react.dev/learn/react-compiler)가 활성화되어 있다면, `memo()`와 `useMemo()`를 통한 수동 메모이제이션은 필요하지 않습니다. 컴파일러가 자동으로 리렌더링을 최적화합니다.
