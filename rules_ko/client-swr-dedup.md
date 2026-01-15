---
title: 자동 중복 제거를 위한 SWR 사용
impact: MEDIUM-HIGH
impactDescription: 자동 요청 중복 제거
tags: client, swr, deduplication, data-fetching
---

## 자동 중복 제거를 위한 SWR 사용

SWR은 컴포넌트 인스턴스 간의 요청 중복 제거, 캐싱 및 재검증(revalidation)을 지원합니다.

**잘못된 예 (중복 제거 없음, 각 인스턴스가 각각 페칭):**

```tsx
function UserList() {
  const [users, setUsers] = useState([]);
  useEffect(() => {
    fetch('/api/users')
      .then((r) => r.json())
      .then(setUsers);
  }, []);
}
```

**올바른 예 (여러 인스턴스가 하나의 요청을 공유):**

```tsx
import useSWR from 'swr';

function UserList() {
  const { data: users } = useSWR('/api/users', fetcher);
}
```

**변경되지 않는 데이터(Immutable data)의 경우:**

```tsx
import { useImmutableSWR } from '@/lib/swr';

function StaticContent() {
  const { data } = useImmutableSWR('/api/config', fetcher);
}
```

**데이터 변경(Mutation)의 경우:**

```tsx
import { useSWRMutation } from 'swr/mutation';

function UpdateButton() {
  const { trigger } = useSWRMutation('/api/user', updateUser);
  return <button onClick={() => trigger()}>Update</button>;
}
```

참고: [https://swr.vercel.app](https://swr.vercel.app)
