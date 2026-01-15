---
title: 컴포넌트 합성을 통한 병렬 데이터 페칭
impact: CRITICAL
impactDescription: 서버 측 워터폴(Waterfall) 현상 제거
tags: server, rsc, parallel-fetching, composition
---

## 컴포넌트 합성을 통한 병렬 데이터 페칭

React 서버 컴포넌트(RSC)는 트리 내부에서 순차적으로 실행됩니다. 데이터 페칭을 병렬화할 수 있도록 컴포넌트 합성을 활용해 구조를 재편성하세요.

**잘못된 예 (Sidebar가 Page의 페칭이 끝날 때까지 대기함):**

```tsx
export default async function Page() {
  const header = await fetchHeader();
  return (
    <div>
      <div>{header}</div>
      <Sidebar />
    </div>
  );
}

async function Sidebar() {
  const items = await fetchSidebarItems();
  return <nav>{items.map(renderItem)}</nav>;
}
```

**올바른 예 (두 컴포넌트가 동시에 페칭 시작):**

```tsx
async function Header() {
  const data = await fetchHeader();
  return <div>{data}</div>;
}

async function Sidebar() {
  const items = await fetchSidebarItems();
  return <nav>{items.map(renderItem)}</nav>;
}

export default function Page() {
  return (
    <div>
      <Header />
      <Sidebar />
    </div>
  );
}
```

**children prop을 활용한 대안:**

```tsx
async function Layout({ children }: { children: ReactNode }) {
  const header = await fetchHeader();
  return (
    <div>
      <div>{header}</div>
      {children}
    </div>
  );
}

async function Sidebar() {
  const items = await fetchSidebarItems();
  return <nav>{items.map(renderItem)}</nav>;
}

export default function Page() {
  return (
    <Layout>
      <Sidebar />
    </Layout>
  );
}
```
