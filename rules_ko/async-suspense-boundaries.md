---
title: 전략적 Suspense 경계 설정
impact: HIGH
impactDescription: 초기 렌더링 속도 향상
tags: async, suspense, streaming, layout-shift
---

## 전략적 Suspense 경계 설정

비동기 컴포넌트에서 JSX를 반환하기 전에 데이터를 직접 await 하는 대신, Suspense 경계를 사용하여 데이터 로딩 중에도 나머지 UI를 먼저 보여주세요.

**잘못된 예 (데이터 페칭으로 인해 전체 레이아웃 차단):**

```tsx
async function Page() {
  const data = await fetchData(); // 페이지 전체를 차단함

  return (
    <div>
      <div>Sidebar</div>
      <div>Header</div>
      <div>
        <DataDisplay data={data} />
      </div>
      <div>Footer</div>
    </div>
  );
}
```

중간 섹션만 데이터가 필요함에도 불구하고 레이아웃 전체가 대기하게 됩니다.

**올바른 예 (레이아웃 즉시 표시, 데이터 스트리밍):**

```tsx
function Page() {
  return (
    <div>
      <div>Sidebar</div>
      <div>Header</div>
      <div>
        <Suspense fallback={<Skeleton />}>
          <DataDisplay />
        </Suspense>
      </div>
      <div>Footer</div>
    </div>
  );
}

async function DataDisplay() {
  const data = await fetchData(); // 이 컴포넌트만 차단함
  return <div>{data.content}</div>;
}
```

측면바, 헤더, 푸터가 즉시 렌더링됩니다. `DataDisplay`만 데이터를 기다립니다.

**대안 (컴포넌트 간 Promise 공유):**

```tsx
function Page() {
  // 호출은 즉시 시작하되 await 하지 않음
  const dataPromise = fetchData();

  return (
    <div>
      <div>Sidebar</div>
      <div>Header</div>
      <Suspense fallback={<Skeleton />}>
        <DataDisplay dataPromise={dataPromise} />
        <DataSummary dataPromise={dataPromise} />
      </Suspense>
      <div>Footer</div>
    </div>
  );
}

function DataDisplay({ dataPromise }: { dataPromise: Promise<Data> }) {
  const data = use(dataPromise); // Promise를 해제함
  return <div>{data.content}</div>;
}

function DataSummary({ dataPromise }: { dataPromise: Promise<Data> }) {
  const data = use(dataPromise); // 동일한 Promise를 재사용함
  return <div>{data.summary}</div>;
}
```

두 컴포넌트가 동일한 Promise를 공유하여 페칭이 한 번만 발생합니다. 레이아웃은 즉시 렌더링되고 두 컴포넌트는 함께 대기합니다.

**이 패턴을 사용하지 말아야 할 때:**

- 레이아웃 결정에 필수적인 데이터인 경우 (위치 등에 영향)
- 검색 엔진 최적화(SEO)가 중요한 상단(above the fold) 콘텐츠
- Suspense 오버헤드보다 쿼리 속도가 훨씬 빠른 경우
- 레이아웃 시프트(loading → content 전환 시의 UI 튐)를 피하고 싶을 때

**트레이드오프:** 초기 렌더링 속도 vs 레이아웃 시프트 발생 가능성. 사용자 경험(UX) 우선순위에 따라 선택하세요.
