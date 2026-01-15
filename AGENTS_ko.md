# React 모범 사례 (React Best Practices)

**버전 0.1.0**  
Vercel Engineering  
2026년 1월

> **참고:**  
> 이 문서는 주로 Vercel에서 React 및 Next.js 코드베이스를 유지 관리, 생성 또는 리팩토링할 때 에이전트와 LLM이 따르도록 고안되었습니다. 사람에게도 유용할 수 있지만, 여기에 제시된 가이드는 AI 지원 워크플로우에 의한 자동화와 일관성에 최적화되어 있습니다.

---

## 초록 (Abstract)

AI 에이전트와 LLM을 위해 설계된 React 및 Next.js 애플리케이션용 종합 성능 최적화 가이드입니다. Waterfall 제거 및 번들 크기 축소와 같은 치명적인(critical) 단계부터 점진적인(incremental) 개선 단계인 고급 패턴에 이르기까지 8개 카테고리에 걸쳐 40개 이상의 규칙을 포함하고 있습니다. 각 규칙에는 상세한 설명, 잘못된 구현과 올바른 구현을 비교하는 실제 사례, 자동 리팩토링 및 코드 생성을 안내하는 구체적인 영향도 지표가 포함되어 있습니다.

---

## 목차 (Table of Contents)

1. [Waterfall 제거 (#1-eliminating-waterfalls)](#1-waterfall-제거) — **CRITICAL**
   - 1.1 [필요할 때까지 Await 지연시키기](#11-필요할-때까지-await-지연시키기)
   - 1.2 [의존성 기반 병렬화](#12-의존성-기반-병렬화)
   - 1.3 [API 라우트의 Waterfall 체인 방지](#13-api-라우트의-waterfall-체인-방지)
   - 1.4 [독립적인 작업을 위한 Promise.all()](#14-독립적인-작업을-위한-promiseall)
   - 1.5 [전략적 Suspense 경계 설정](#15-전략적-suspense-경계-설정)
2. [번들 크기 최적화 (#2-bundle-size-optimization)](#2-번들-크기-최적화) — **CRITICAL**
   - 2.1 [배럴 파일(Barrel File) 임포트 피하기](#21-배럴-파일barrel-file-임포트-피하기)
   - 2.2 [조건부 모듈 로딩](#22-조건부-모듈-로딩)
   - 2.3 [비핵심 제3자 라이브러리 지연 로딩](#23-비핵심-제3자-라이브러리-지연-로딩)
   - 2.4 [무거운 컴포넌트를 위한 동적 임포트(Dynamic Imports)](#24-무거운-컴포넌트를-위한-동적-임포트dynamic-imports)
   - 2.5 [사용자 의도에 기반한 프리로드(Preload)](#25-사용자-의도에-기반한-프리로드preload)
3. [서버 측 성능 (#3-server-side-performance)](#3-서버-측-성능) — **HIGH**
   - 3.1 [요청 간 LRU 캐싱](#31-요청-간-lru-캐싱)
   - 3.2 [RSC 경계에서의 직렬화 최소화](#32-rsc-경계에서의-직렬화-최소화)
   - 3.3 [컴포넌트 합성을 통한 병렬 데이터 페칭](#33-컴포넌트-합성을-통한-병렬-데이터-페칭)
   - 3.4 [React.cache()를 이용한 요청 내 중복 제거](#34-reactcache를-이용한-요청-내-중복-제거)
   - 3.5 [비차단 작업을 위한 after() 사용](#35-비차단-작업을-위한-after-사용)
4. [클라이언트 측 데이터 페칭 (#4-client-side-data-fetching)](#4-클라이언트-측-데이터-페칭) — **MEDIUM-HIGH**
   - 4.1 [글로벌 이벤트 리스너 중복 제거](#41-글로벌-이벤트-리스너-중복-제거)
   - 4.2 [자동 중복 제거를 위해 SWR 사용](#42-자동-중복-제거를-위해-swr-사용)
5. [리렌더링 최적화 (#5-re-render-optimization)](#5-리렌더링-최적화) — **MEDIUM**
   - 5.1 [상태 읽기를 사용 시점까지 지연시키기](#51-상태-읽기를-사용-시점까지-지연시키기)
   - 5.2 [메모이제이션된 컴포넌트로 추출](#52-메모이제이션된-컴포넌트로-추출)
   - 5.3 [Effect 의존성 범위 좁히기](#53-effect-의존성-범위-좁히기)
   - 5.4 [파생된 상태 구독](#54-파생된-상태-구독)
   - 5.5 [함수형 setState 업데이트 사용](#55-함수형-setstate-업데이트-사용)
   - 5.6 [지연 상태 초기화 사용](#56-지연-상태-초기화-사용)
   - 5.7 [비긴급 업데이트를 위한 Transition 사용](#57-비긴급-업데이트를-위한-transition-사용)
6. [렌더링 성능 (#6-rendering-performance)](#6-렌더링-성능) — **MEDIUM**
   - 6.1 [SVG 요소 대신 SVG 래퍼 애니메이션 처리](#61-svg-요소-대신-svg-래퍼-애니메이션-처리)
   - 6.2 [긴 목록을 위한 CSS content-visibility](#62-긴-목록을-위한-css-content-visibility)
   - 6.3 [정적 JSX 요소 호이스팅](#63-정적-jsx-요소-호이스팅)
   - 6.4 [SVG 정밀도 최적화](#64-svg-정밀도-최적화)
   - 6.5 [깜빡임 없는 하이드레이션 불일치 방지](#65-깜빡임-없는-하이드레이션-불일치-방지)
   - 6.6 [표시/숨김을 위해 Activity 컴포넌트 사용](#66-표시숨김을-위해-activity-컴포넌트-사용)
   - 6.7 [명시적 조건부 렌더링 사용](#67-명시적-조건부-렌더링-사용)
7. [JavaScript 성능 (#7-javascript-performance)](#7-javascript-성능) — **LOW-MEDIUM**
   - 7.1 [DOM CSS 변경 사항 일괄 처리](#71-dom-css-변경-사항-일괄-처리)
   - 7.2 [반복 조회를 위한 인덱스 맵 구축](#72-반복-조회를-위한-인덱스-맵-구축)
   - 7.3 [루프 내 프로퍼티 접근 캐싱](#73-루프-내-프로퍼티-접근-캐싱)
   - 7.4 [반복되는 함수 호출 캐싱](#74-반복되는-함수-호출-캐싱)
   - 7.5 [Storage API 호출 캐싱](#75-storage-api-호출-캐싱)
   - 7.6 [여러 배열 반복 통합](#76-여러-배열-반복-통합)
   - 7.7 [배열 비교 시 조기 길이 확인](#77-배열-비교-시-조기-길이-확인)
   - 7.8 [함수에서 조기 반환](#78-함수에서-조기-반환)
   - 7.9 [RegExp 생성 호이스팅](#79-regexp-생성-호이스팅)
   - 7.10 [정렬 대신 루프를 사용하여 최소/최대값 도출](#710-정렬-대신-루프를-사용하여-최소최대값-도출)
   - 7.11 [O(1) 조회를 위해 Set/Map 사용](#711-o1-조회를-위해-setmap-사용)
   - 7.12 [불변성을 위해 sort() 대신 toSorted() 사용](#712-불변성을-위해-sort-대신-tosorted-사용)
8. [고급 패턴 (#8-advanced-patterns)](#8-고급-패턴) — **LOW**
   - 8.1 [이벤트 핸들러를 Ref에 저장](#81-이벤트-핸들러를-ref에-저장)
   - 8.2 [안정적인 콜백 Ref를 위해 useLatest 사용](#82-안정적인-콜백-ref를-위해-uselatest-사용)

---

## 1. Waterfall 제거

**영향도: CRITICAL**

Waterfall은 성능의 최대 적입니다. 순차적인 각 await는 전체 네트워크 지연 시간을 추가합니다. 이를 제거하는 것이 가장 큰 성능 이득을 가져옵니다.

### 1.1 필요할 때까지 Await 지연시키기

**영향도: HIGH (사용되지 않는 코드 경로의 차단 방지)**

`await` 작업을 실제로 사용되는 분기 내부로 옮겨서, 해당 작업이 필요 없는 코드 경로가 차단되는 것을 방지하세요.

**잘못된 예: 양쪽 분기를 모두 차단함**

```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  const userData = await fetchUserData(userId);

  if (skipProcessing) {
    // 즉시 반환하지만 여전히 userData를 기다렸음
    return { skipped: true };
  }

  // 이 분기만 userData를 사용함
  return processUserData(userData);
}
```

**올바른 예: 필요할 때만 차단함**

```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  if (skipProcessing) {
    // 기다리지 않고 즉시 반환함
    return { skipped: true };
  }

  // 필요할 때만 페칭함
  const userData = await fetchUserData(userId);
  return processUserData(userData);
}
```

**또 다른 예: 조기 반환 최적화**

```typescript
// 잘못된 예: 항상 권한을 페칭함
async function updateResource(resourceId: string, userId: string) {
  const permissions = await fetchPermissions(userId);
  const resource = await getResource(resourceId);

  if (!resource) {
    return { error: 'Not found' };
  }

  if (!permissions.canEdit) {
    return { error: 'Forbidden' };
  }

  return await updateResourceData(resource, permissions);
}

// 올바른 예: 필요할 때만 페칭함
async function updateResource(resourceId: string, userId: string) {
  const resource = await getResource(resourceId);

  if (!resource) {
    return { error: 'Not found' };
  }

  const permissions = await fetchPermissions(userId);

  if (!permissions.canEdit) {
    return { error: 'Forbidden' };
  }

  return await updateResourceData(resource, permissions);
}
```

이 최적화는 건너뛰는 분기가 자주 실행되거나 지연된 작업의 비용이 클 때 특히 유용합니다.

### 1.2 의존성 기반 병렬화

**영향도: CRITICAL (2-10배 향상)**

부분적으로 의존성이 있는 작업의 경우 병렬성을 극대화하기 위해 `better-all`을 사용하세요. 이는 각 작업을 가능한 가장 빠른 시점에 자동으로 시작합니다.

**잘못된 예: profile이 config를 불필요하게 기다림**

```typescript
const [user, config] = await Promise.all([fetchUser(), fetchConfig()]);
const profile = await fetchProfile(user.id);
```

**올바른 예: config와 profile이 병렬로 실행됨**

```typescript
import { all } from 'better-all';

const { user, config, profile } = await all({
  async user() {
    return fetchUser();
  },
  async config() {
    return fetchConfig();
  },
  async profile() {
    return fetchProfile((await this.$.user).id);
  },
});
```

참조: [https://github.com/shuding/better-all](https://github.com/shuding/better-all)

### 1.3 API 라우트의 Waterfall 체인 방지

**영향도: CRITICAL (2-10배 향상)**

API 라우트와 Server Actions에서는 독립적인 작업을 즉시 시작하세요. 비록 아직 await하지 않더라도 말이죠.

**잘못된 예: config는 auth를 기다리고, data는 둘 다 기다림**

```typescript
export async function GET(request: Request) {
  const session = await auth();
  const config = await fetchConfig();
  const data = await fetchData(session.user.id);
  return Response.json({ data, config });
}
```

**올바른 예: auth와 config가 즉시 시작됨**

```typescript
export async function GET(request: Request) {
  const sessionPromise = auth();
  const configPromise = fetchConfig();
  const session = await sessionPromise;
  const [config, data] = await Promise.all([configPromise, fetchData(session.user.id)]);
  return Response.json({ data, config });
}
```

더 복잡한 의존성 체인이 있는 작업의 경우, 병렬성을 자동으로 극대화하기 위해 `better-all`을 사용하세요 (의존성 기반 병렬화 참조).

### 1.4 독립적인 작업을 위한 Promise.all()

**영향도: CRITICAL (2-10배 향상)**

비동기 작업 사이에 상호 의존성이 없는 경우, `Promise.all()`을 사용하여 동시에 실행하세요.

**잘못된 예: 순차적 실행, 3회의 라운드 트립(round trip)**

```typescript
const user = await fetchUser();
const posts = await fetchPosts();
const comments = await fetchComments();
```

**올바른 예: 병렬 실행, 1회의 라운드 트립**

```typescript
const [user, posts, comments] = await Promise.all([fetchUser(), fetchPosts(), fetchComments()]);
```

### 1.5 전략적 Suspense 경계 설정

**영향도: HIGH (더 빠른 초기 페인트)**

비동기 컴포넌트에서 JSX를 반환하기 전에 데이터를 기다리는 대신, Suspense 경계를 사용하여 데이터가 로드되는 동안 래퍼 UI를 더 빨리 보여주세요.

**잘못된 예: 데이터 페칭으로 인해 래퍼가 차단됨**

```tsx
async function Page() {
  const data = await fetchData(); // 전체 페이지 차단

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

중간 섹션만 데이터를 필요로 함에도 불구하고 전체 레이아웃이 데이터를 기다립니다.

**올바른 예: 래퍼가 즉시 표시되고 데이터가 스트리밍됨**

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

Sidebar, Header, Footer는 즉시 렌더링됩니다. DataDisplay만 데이터를 기다립니다.

**대안: 여러 컴포넌트 간에 promise 공유**

```tsx
function Page() {
  // 페칭을 즉시 시작하지만 await하지 않음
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
  const data = use(dataPromise); // promise를 풉니다(unwrap)
  return <div>{data.content}</div>;
}

function DataSummary({ dataPromise }: { dataPromise: Promise<Data> }) {
  const data = use(dataPromise); // 동일한 promise를 재사용합니다
  return <div>{data.summary}</div>;
}
```

두 컴포넌트가 동일한 promise를 공유하므로 한 번의 페칭만 발생합니다. 레이아웃은 즉시 렌더링되면서 두 컴포넌트는 함께 기다립니다.

**이 패턴을 사용하지 말아야 할 때:**

- 레이아웃 결정에 필요한 핵심 데이터 (위치에 영향을 미치는 경우)
- SEO에 중요한 HTML 상단(above the fold) 콘텐츠
- Suspense 오버헤드보다 실행 속도가 더 빠른 작고 가벼운 쿼리
- 레이아웃 시프트(로딩 → 콘텐츠 점프)를 피하고 싶을 때

**트레이드오프:** 더 빠른 초기 페인트 vs 잠재적인 레이아웃 시프트. UX 우선순위에 따라 선택하세요.

---

## 2. 번들 크기 최적화

**영향도: CRITICAL**

초기 번들 크기를 줄이면 TTI(Time to Interactive)와 LCP(Largest Contentful Paint)가 향상됩니다.

### 2.1 배럴 파일(Barrel File) 임포트 피하기

**영향도: CRITICAL (200-800ms 임포트 비용, 빌드 속도 저하)**

수천 개의 사용되지 않는 모듈이 로드되는 것을 방지하기 위해 배럴 파일 대신 소스 파일에서 직접 임포트하세요. **배럴 파일**은 여러 모듈을 다시 내보내는(re-export) 엔트리 포인트입니다 (예: `export * from './module'`을 수행하는 `index.js`).

인기 있는 아이콘 및 컴포넌트 라이브러리는 엔트리 파일에 **최대 10,000개의 re-export**를 가질 수 있습니다. 많은 React 패키지의 경우 **임포트하는 데만 200-800ms가 소요**되며, 이는 개발 속도와 프로덕션의 콜드 스타트 모두에 영향을 미칩니다.

**Tree-shaking이 도움이 되지 않는 이유:** 라이브러리가 외부(external)로 표시되어 번들링되지 않는 경우, 번들러는 이를 최적화할 수 없습니다. Tree-shaking을 활성화하기 위해 번들링하는 경우, 전체 모듈 그래프를 분석하느라 빌드 속도가 현저히 느려집니다.

**잘못된 예: 라이브러리 전체를 임포트함**

```tsx
import { Check, X, Menu } from 'lucide-react';
// 1,583개의 모듈을 로드하며, 개발 모드에서 ~2.8초 추가 소요
// 런타임 비용: 모든 콜드 스타트 시 200-800ms

import { Button, TextField } from '@mui/material';
// 2,225개의 모듈을 로드하며, 개발 모드에서 ~4.2초 추가 소요
```

**올바른 예: 필요한 것만 임포트함**

```tsx
import Check from 'lucide-react/dist/esm/icons/check';
import X from 'lucide-react/dist/esm/icons/x';
import Menu from 'lucide-react/dist/esm/icons/menu';
// 3개의 모듈만 로드함 (~2KB vs ~1MB)

import Button from '@mui/material/Button';
import TextField from '@mui/material/TextField';
// 사용하는 것만 로드함
```

**대안: Next.js 13.5+**

```js
// next.config.js - optimizePackageImports 사용
module.exports = {
  experimental: {
    optimizePackageImports: ['lucide-react', '@mui/material'],
  },
};

// 그러면 인체공학적인 배럴 임포트를 유지할 수 있습니다:
import { Check, X, Menu } from 'lucide-react';
// 빌드 시점에 자동으로 직접 임포트로 변환됩니다.
```

직접 임포트는 15-70% 더 빠른 개발 서버 부팅, 28% 더 빠른 빌드, 40% 더 빠른 콜드 스타트, 그리고 현저히 빠른 HMR을 제공합니다.

일반적으로 영향을 받는 라이브러리: `lucide-react`, `@mui/material`, `@mui/icons-material`, `@tabler/icons-react`, `react-icons`, `@headlessui/react`, `@radix-ui/react-*`, `lodash`, `ramda`, `date-fns`, `rxjs`, `react-use`.

참조: [https://vercel.com/blog/how-we-optimized-package-imports-in-next-js](https://vercel.com/blog/how-we-optimized-package-imports-in-next-js)

### 2.2 조건부 모듈 로딩

**영향도: HIGH (필요할 때만 큰 데이터를 로딩)**

기능이 활성화될 때만 큰 데이터나 모듈을 로드하세요.

**예시: 애니메이션 프레임 지연 로딩**

```tsx
function AnimationPlayer({ enabled }: { enabled: boolean }) {
  const [frames, setFrames] = useState<Frame[] | null>(null);

  useEffect(() => {
    if (enabled && !frames && typeof window !== 'undefined') {
      import('./animation-frames.js')
        .then((mod) => setFrames(mod.frames))
        .catch(() => setEnabled(false));
    }
  }, [enabled, frames]);

  if (!frames) return <Skeleton />;
  return <Canvas frames={frames} />;
}
```

`typeof window !== 'undefined'` 체크는 이 모듈이 SSR용 번들에 포함되는 것을 방지하여, 서버 번들 크기와 빌드 속도를 최적화합니다.

### 2.3 비핵심 제3자 라이브러리 지연 로딩

**영향도: MEDIUM (하이드레이션 이후 로드)**

분석, 로깅 및 에러 트래킹 도구가 사용자 상호작용을 방해해서는 안 됩니다. 하이드레이션 이후에 로드하세요.

**잘못된 예: 초기 번들을 차단함**

```tsx
import { Analytics } from '@vercel/analytics/react';

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

**올바른 예: 하이드레이션 이후 로드**

```tsx
import dynamic from 'next/dynamic';

const Analytics = dynamic(() => import('@vercel/analytics/react').then((m) => m.Analytics), {
  ssr: false,
});

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

### 2.4 무거운 컴포넌트를 위한 동적 임포트(Dynamic Imports)

**영향도: CRITICAL (TTI와 LCP에 직접적인 영향)**

초기 렌더링에 필요하지 않은 큰 컴포넌트를 지연 로딩하기 위해 `next/dynamic`을 사용하세요.

**잘못된 예: Monaco가 메인 청크에 포함됨 (~300KB)**

```tsx
import { MonacoEditor } from './monaco-editor';

function CodePanel({ code }: { code: string }) {
  return <MonacoEditor value={code} />;
}
```

**올바른 예: Monaco를 필요할 때 로드**

```tsx
import dynamic from 'next/dynamic';

const MonacoEditor = dynamic(() => import('./monaco-editor').then((m) => m.MonacoEditor), {
  ssr: false,
});

function CodePanel({ code }: { code: string }) {
  return <MonacoEditor value={code} />;
}
```

### 2.5 사용자 의도에 기반한 프리로드(Preload)

**영향도: MEDIUM (체감 지연 시간 감소)**

체감 지연 시간을 줄이기 위해 무거운 번들이 필요하기 전에 미리 로드하세요.

**예시: 호버/포커스 시 프리로드**

```tsx
function EditorButton({ onClick }: { onClick: () => void }) {
  const preload = () => {
    if (typeof window !== 'undefined') {
      void import('./monaco-editor');
    }
  };

  return (
    <button onMouseEnter={preload} onFocus={preload} onClick={onClick}>
      Open Editor
    </button>
  );
}
```

**예시: 기능 플래그(Feature Flag)가 활성화되었을 때 프리로드**

```tsx
function FlagsProvider({ children, flags }: Props) {
  useEffect(() => {
    if (flags.editorEnabled && typeof window !== 'undefined') {
      void import('./monaco-editor').then((mod) => mod.init());
    }
  }, [flags.editorEnabled]);

  return <FlagsContext.Provider value={flags}>{children}</FlagsContext.Provider>;
}
```

`typeof window !== 'undefined'` 체크는 프리로드된 모듈이 SSR용 번들에 포함되는 것을 방지하여, 서버 번들 크기와 빌드 속도를 최적화합니다.

---

## 3. 서버 측 성능

**영향도: HIGH**

서버 측 렌더링과 데이터 페칭을 최적화하면 서버 측 Waterfall을 제거하고 응답 시간을 줄일 수 있습니다.

### 3.1 요청 간 LRU 캐싱

**영향도: HIGH (여러 요청에 걸쳐 캐싱)**

`React.cache()`는 단일 요청 내에서만 작동합니다. 여러 요청에 걸쳐 공유되는 데이터(예: 사용자가 버튼 A를 누른 후 버튼 B를 누르는 경우)에 대해서는 LRU 캐시를 사용하세요.

**구현:**

```typescript
import { LRUCache } from 'lru-cache';

const cache = new LRUCache<string, any>({
  max: 1000,
  ttl: 5 * 60 * 1000, // 5분
});

export async function getUser(id: string) {
  const cached = cache.get(id);
  if (cached) return cached;

  const user = await db.user.findUnique({ where: { id } });
  cache.set(id, user);
  return user;
}

// 요청 1: DB 쿼리 실행, 결과 캐싱됨
// 요청 2: 캐시 히트(hit), DB 쿼리 실행하지 않음
```

수초 내에 동일한 데이터를 필요로 하는 여러 엔드포인트를 순차적인 사용자 작업이 호출할 때 사용하세요.

**Vercel의 [Fluid Compute](https://vercel.com/docs/fluid-compute) 사용 시:** 여러 동시 요청이 동일한 함수 인스턴스와 캐시를 공유할 수 있으므로 LRU 캐싱이 특히 효과적입니다. 이는 Redis와 같은 외부 저장소 없이도 캐시가 요청 간에 유지됨을 의미합니다.

**전통적인 서버리스 환경:** 각 호출이 격리되어 실행되므로, 프로세스 간 캐싱을 위해 Redis 사용을 고려하세요.

참조: [https://github.com/isaacs/node-lru-cache](https://github.com/isaacs/node-lru-cache)

### 3.2 RSC 경계에서의 직렬화 최소화

**영향도: HIGH (데이터 전송 크기 감소)**

React 서버/클라이언트 경계는 모든 객체 프로퍼티를 문자열로 직렬화하여 HTML 응답 및 후속 RSC 요청에 포함합니다. 이 직렬화된 데이터는 페이지 무게와 로딩 시간에 직접적인 영향을 미치므로 **크기가 매우 중요합니다**. 클라이언트에서 실제로 사용하는 필드만 전달하세요.

**잘못된 예: 50개 필드 전체를 직렬화함**

```tsx
async function Page() {
  const user = await fetchUser(); // 50개 필드
  return <Profile user={user} />;
}

('use client');
function Profile({ user }: { user: User }) {
  return <div>{user.name}</div>; // 1개 필드만 사용
}
```

**올바른 예: 1개 필드만 직렬화함**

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

### 3.3 컴포넌트 합성을 통한 병렬 데이터 페칭

**영향도: CRITICAL (서버 측 Waterfall 제거)**

React 서버 컴포넌트는 트리 내에서 순차적으로 실행됩니다. 데이터 페칭을 병렬화하기 위해 컴포넌트 합성 구조로 재편성하세요.

**잘못된 예: Sidebar가 Page의 페칭이 완료될 때까지 기다림**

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

**올바른 예: 둘 다 동시에 페칭함**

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

**children prop을 사용한 대안:**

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

### 3.4 React.cache()를 이용한 요청 내 중복 제거

**영향도: MEDIUM (요청 내 중복 제거)**

서버 측 요청 중복 제거를 위해 `React.cache()`를 사용하세요. 인증 및 데이터베이스 쿼리에 가장 큰 도움이 됩니다.

**사용 방법:**

```typescript
import { cache } from 'react';

export const getCurrentUser = cache(async () => {
  const session = await auth();
  if (!session?.user?.id) return null;
  return await db.user.findUnique({
    where: { id: session.user.id },
  });
});
```

단일 요청 내에서는 `getCurrentUser()`를 여러 번 호출하더라도 쿼리는 한 번만 실행됩니다.

### 3.5 비차단 작업을 위한 after() 사용

**영향도: MEDIUM (더 빠른 응답 시간)**

응답을 보낸 후에 실행되어야 하는 작업을 예약하기 위해 Next.js의 `after()`를 사용하세요. 이를 통해 로깅, 분석 및 기타 부수 효과가 응답을 차단하는 것을 방지할 수 있습니다.

**잘못된 예: 응답을 차단함**

```tsx
import { logUserAction } from '@/app/utils';

export async function POST(request: Request) {
  // 뮤테이션 실행
  await updateDatabase(request);

  // 로깅이 응답을 차단함
  const userAgent = request.headers.get('user-agent') || 'unknown';
  await logUserAction({ userAgent });

  return new Response(JSON.stringify({ status: 'success' }), {
    status: 200,
    headers: { 'Content-Type': 'application/json' },
  });
}
```

**올바른 예: 비차단 실행**

```tsx
import { after } from 'next/server';
import { headers, cookies } from 'next/headers';
import { logUserAction } from '@/app/utils';

export async function POST(request: Request) {
  // 뮤테이션 실행
  await updateDatabase(request);

  // 응답 전송 후 로깅 실행
  after(async () => {
    const userAgent = (await headers()).get('user-agent') || 'unknown';
    const sessionCookie = (await cookies()).get('session-id')?.value || 'anonymous';

    logUserAction({ sessionCookie, userAgent });
  });

  return new Response(JSON.stringify({ status: 'success' }), {
    status: 200,
    headers: { 'Content-Type': 'application/json' },
  });
}
```

응답은 즉시 전송되고 로깅은 백그라운드에서 발생합니다.

**일반적인 사례:**

- 분석 트래킹
- 감사 로그(Audit logging) 작성
- 알림 전송
- 캐시 무효화
- 정리 작업 (Cleanup tasks)

**중요 사항:**

- `after()`는 응답이 실패하거나 리다이렉트되더라도 실행됩니다.
- Server Actions, Route Handlers, Server Components에서 작동합니다.

참조: [https://nextjs.org/docs/app/api-reference/functions/after](https://nextjs.org/docs/app/api-reference/functions/after)

---

## 4. 클라이언트 측 데이터 페칭

**영향도: MEDIUM-HIGH**

자동 중복 제거 및 효율적인 데이터 페칭 패턴은 불필요한 네트워크 요청을 줄입니다.

### 4.1 글로벌 이벤트 리스너 중복 제거

**영향도: LOW (N개의 컴포넌트에 대해 단일 리스너 유지)**

여러 컴포넌트 인스턴스 간에 글로벌 이벤트 리스너를 공유하기 위해 `useSWRSubscription()`을 사용하세요.

**잘못된 예: N개의 인스턴스 = N개의 리스너**

```tsx
function useKeyboardShortcut(key: string, callback: () => void) {
  useEffect(() => {
    const handler = (e: KeyboardEvent) => {
      if (e.metaKey && e.key === key) {
        callback();
      }
    };
    window.addEventListener('keydown', handler);
    return () => window.removeEventListener('keydown', handler);
  }, [key, callback]);
}
```

`useKeyboardShortcut` 훅을 여러 번 사용할 때마다 각 인스턴스는 새로운 리스너를 등록합니다.

**올바른 예: N개의 인스턴스 = 1개의 리스너**

```tsx
import useSWRSubscription from 'swr/subscription';

// 키별로 콜백을 추적하기 위한 모듈 레벨 Map
const keyCallbacks = new Map<string, Set<() => void>>();

function useKeyboardShortcut(key: string, callback: () => void) {
  // Map에 이 콜백을 등록함
  useEffect(() => {
    if (!keyCallbacks.has(key)) {
      keyCallbacks.set(key, new Set());
    }
    keyCallbacks.get(key)!.add(callback);

    return () => {
      const set = keyCallbacks.get(key);
      if (set) {
        set.delete(callback);
        if (set.size === 0) {
          keyCallbacks.delete(key);
        }
      }
    };
  }, [key, callback]);

  useSWRSubscription('global-keydown', () => {
    const handler = (e: KeyboardEvent) => {
      if (e.metaKey && keyCallbacks.has(e.key)) {
        keyCallbacks.get(e.key)!.forEach((cb) => cb());
      }
    };
    window.addEventListener('keydown', handler);
    return () => window.removeEventListener('keydown', handler);
  });
}

function Profile() {
  // 여러 단축키가 동일한 리스너를 공유함
  useKeyboardShortcut('p', () => {
    /* ... */
  });
  useKeyboardShortcut('k', () => {
    /* ... */
  });
  // ...
}
```

### 4.2 자동 중복 제거를 위해 SWR 사용

**영향도: MEDIUM-HIGH (자동 중복 제거)**

SWR은 컴포넌트 인스턴스 간의 요청 중복 제거, 캐싱 및 재검증(revalidation)을 지원합니다.

**잘못된 예: 중복 제거 없음, 각 인스턴스가 각각 페칭함**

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

**올바른 예: 여러 인스턴스가 하나의 요청을 공유함**

```tsx
import useSWR from 'swr';

function UserList() {
  const { data: users } = useSWR('/api/users', fetcher);
}
```

**불변 데이터의 경우:**

```tsx
import { useImmutableSWR } from '@/lib/swr';

function StaticContent() {
  const { data } = useImmutableSWR('/api/config', fetcher);
}
```

**뮤테이션의 경우:**

```tsx
import { useSWRMutation } from 'swr/mutation';

function UpdateButton() {
  const { trigger } = useSWRMutation('/api/user', updateUser);
  return <button onClick={() => trigger()}>Update</button>;
}
```

참조: [https://swr.vercel.app](https://swr.vercel.app)

---

## 5. 리렌더링 최적화

**영향도: MEDIUM**

불필요한 리렌더링을 줄여서 낭비되는 연산을 최소화하고 UI 반응성을 향상시킵니다.

### 5.1 상태 읽기를 사용 시점까지 지연시키기

**영향도: MEDIUM (불필요한 구독 방지)**

콜백 내부에서만 사용한다면 동적 상태(searchParams, localStorage)를 구독하지 마세요.

**잘못된 예: 모든 searchParams 변경 사항을 구독함**

```tsx
function ShareButton({ chatId }: { chatId: string }) {
  const searchParams = useSearchParams();

  const handleShare = () => {
    const ref = searchParams.get('ref');
    shareChat(chatId, { ref });
  };

  return <button onClick={handleShare}>Share</button>;
}
```

**올바른 예: 필요할 때만 읽으며 구독하지 않음**

```tsx
function ShareButton({ chatId }: { chatId: string }) {
  const handleShare = () => {
    const params = new URLSearchParams(window.location.search);
    const ref = params.get('ref');
    shareChat(chatId, { ref });
  };

  return <button onClick={handleShare}>Share</button>;
}
```

### 5.2 메모이제이션된 컴포넌트로 추출

**영향도: MEDIUM (조기 반환 가능)**

비용이 많이 드는 작업은 메모이제이션된 컴포넌트로 추출하여, 연산 전 조기 반환이 가능하도록 하세요.

**잘못된 예: 로딩 중에도 아바타를 연산함**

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

**올바른 예: 로딩 중에는 연산을 건너뜀**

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

**참고:** 프로젝트에 [React Compiler](https://react.dev/learn/react-compiler)가 활성화되어 있다면 `memo()`와 `useMemo()`를 사용한 수동 메모이제이션은 필요하지 않습니다. 컴파일러가 자동으로 리렌더링을 최적화합니다.

### 5.3 Effect 의존성 범위 좁히기

**영향도: LOW (Effect 재실행 최소화)**

Effect의 재실행을 최소화하기 위해 객체 대신 원시 값(primitive) 의존성을 지정하세요.

**잘못된 예: 사용자의 어떤 필드만 바뀌어도 재실행됨**

```tsx
useEffect(() => {
  console.log(user.id);
}, [user]);
```

**올바른 예: id가 바뀔 때만 재실행됨**

```tsx
useEffect(() => {
  console.log(user.id);
}, [user.id]);
```

**파생 상태의 경우 Effect 외부에서 연산:**

```tsx
// 잘못된 예: width가 767, 766, 765일 때마다 실행됨
useEffect(() => {
  if (width < 768) {
    enableMobileMode();
  }
}, [width]);

// 올바른 예: 불리언 값이 전환될 때만 실행됨
const isMobile = width < 768;
useEffect(() => {
  if (isMobile) {
    enableMobileMode();
  }
}, [isMobile]);
```

### 5.4 파생된 상태 구독

**영향도: MEDIUM (리렌더링 빈도 감소)**

리렌더링 빈도를 줄이기 위해 연속적인 값 대신 파생된 불리언 상태를 구독하세요.

**잘못된 예: 픽셀이 바뀔 때마다 리렌더링됨**

```tsx
function Sidebar() {
  const width = useWindowWidth()  // 계속해서 업데이트됨
  const isMobile = width < 768
  return <nav className={isMobile ? 'mobile' : 'desktop'}>
}
```

**올바른 예: 불리언 값이 바뀔 때만 리렌더링됨**

```tsx
function Sidebar() {
  const isMobile = useMediaQuery('(max-width: 767px)')
  return <nav className={isMobile ? 'mobile' : 'desktop'}>
}
```

### 5.5 함수형 setState 업데이트 사용

**영향도: MEDIUM (클로저 문제 및 불필요한 콜백 재생성 방지)**

현재 상태 값을 기반으로 상태를 업데이트할 때, 상태 변수를 직접 참조하는 대신 setState의 함수형 업데이트 형태를 사용하세요. 이는 오래된 클로저(stale closure) 문제를 방지하고, 불필요한 의존성을 제거하며, 안정적인 콜백 참조를 생성합니다.

**잘못된 예: 의존성으로 상태를 필요로 함**

```tsx
function TodoList() {
  const [items, setItems] = useState(initialItems);

  // 콜백이 items에 의존하므로, items가 바뀔 때마다 재생성됨
  const addItems = useCallback(
    (newItems: Item[]) => {
      setItems([...items, ...newItems]);
    },
    [items]
  ); // ❌ items 의존성이 재생성을 유발함

  // 의존성을 잊어버리면 오래된 클로저 위험이 있음
  const removeItem = useCallback((id: string) => {
    setItems(items.filter((item) => item.id !== id));
  }, []); // ❌ items 의존성 누락 - 예전 items를 사용하게 됨!

  return <ItemsEditor items={items} onAdd={addItems} onRemove={removeItem} />;
}
```

첫 번째 콜백은 `items`가 바뀔 때마다 다시 생성되어 자식 컴포넌트의 불필요한 리렌더링을 유발할 수 있습니다. 두 번째 콜백은 오래된 클로저 버그가 있어 항상 초기 `items` 값만 참조하게 됩니다.

**올바른 예: 안정적인 콜백, 오래된 클로저 없음**

```tsx
function TodoList() {
  const [items, setItems] = useState(initialItems);

  // 안정적인 콜백, 절대로 다시 생성되지 않음
  const addItems = useCallback((newItems: Item[]) => {
    setItems((curr) => [...curr, ...newItems]);
  }, []); // ✅ 의존성 필요 없음

  // 항상 최신 상태를 사용하며, 오래된 클로저 위험 없음
  const removeItem = useCallback((id: string) => {
    setItems((curr) => curr.filter((item) => item.id !== id));
  }, []); // ✅ 안전하고 안정적임

  return <ItemsEditor items={items} onAdd={addItems} onRemove={removeItem} />;
}
```

**이점:**

1. **안정적인 콜백 참조** - 상태가 변경되어도 콜백이 다시 생성될 필요가 없습니다.
2. **오래된 클로저 없음** - 항상 최신 상태 값을 기반으로 동작합니다.
3. **더 적은 의존성** - 의존성 배열을 단순화하고 메모리 누수를 줄입니다.
4. **버그 방지** - React 클로저 관련 가장 흔한 버그 원인을 제거합니다.

**함수형 업데이트를 사용해야 할 때:**

- 현재 상태 값에 의존하는 모든 setState
- useCallback/useMemo 내부에서 상태가 필요할 때
- 상태를 참조하는 이벤트 핸들러
- 상태를 업데이트하는 비동기 작업

**직접 업데이트해도 괜찮을 때:**

- 정적인 값으로 상태를 설정할 때: `setCount(0)`
- props나 인자값으로만 상태를 설정할 때: `setName(newName)`
- 상태가 이전 값에 의존하지 않을 때

**참고:** 프로젝트에 [React Compiler](https://react.dev/learn/react-compiler)가 활성화되어 있다면 일부 사례를 자동으로 최적화할 수 있지만, 정확성을 기하고 오래된 클로저 버그를 방지하기 위해 여전히 함수형 업데이트를 사용하는 것이 권장됩니다.

### 5.6 지연 상태 초기화 사용

**영향도: MEDIUM (매 렌더링 시 발생하는 중복 연산)**

비용이 많이 드는 초기값의 경우 `useState`에 함수를 전달하세요. 함수 형태를 사용하지 않으면, 실제로는 한 번만 사용될 초기화 코드가 매 렌더링 때마다 실행됩니다.

**잘못된 예: 매 렌더링 시 실행됨**

```tsx
function FilteredList({ items }: { items: Item[] }) {
  // 초기화 이후에도 매번 렌더링될 때마다 buildSearchIndex()가 실행됨
  const [searchIndex, setSearchIndex] = useState(buildSearchIndex(items));
  const [query, setQuery] = useState('');

  // query가 바뀔 때마다 buildSearchIndex가 불필요하게 다시 실행됨
  return <SearchResults index={searchIndex} query={query} />;
}

function UserProfile() {
  // JSON.parse가 매 렌더링 시 실행됨
  const [settings, setSettings] = useState(JSON.parse(localStorage.getItem('settings') || '{}'));

  return <SettingsForm settings={settings} onChange={setSettings} />;
}
```

**올바른 예: 단 한 번만 실행됨**

```tsx
function FilteredList({ items }: { items: Item[] }) {
  // buildSearchIndex()는 초기 렌더링 시 딱 한 번만 실행됨
  const [searchIndex, setSearchIndex] = useState(() => buildSearchIndex(items));
  const [query, setQuery] = useState('');

  return <SearchResults index={searchIndex} query={query} />;
}

function UserProfile() {
  // JSON.parse는 초기 렌더링 시 딱 한 번만 실행됨
  const [settings, setSettings] = useState(() => {
    const stored = localStorage.getItem('settings');
    return stored ? JSON.parse(stored) : {};
  });

  return <SettingsForm settings={settings} onChange={setSettings} />;
}
```

localStorage/sessionStorage에서 초기값을 계산하거나, 데이터 구조(인덱스, 맵)를 구축하거나, DOM에서 읽어오거나, 무거운 변환 작업을 수행할 때 지연 초기화를 사용하세요.

단순한 원시 값(`useState(0)`), 직접적인 참조(`useState(props.value)`), 또는 가벼운 리터럴(`useState({})`)의 경우 함수 형태를 사용할 필요가 없습니다.

### 5.7 비긴급 업데이트를 위한 Transition 사용

**영향도: MEDIUM (UI 반응성 유지)**

UI 반응성을 유지하기 위해 자주 발생하고 긴급하지 않은 상태 업데이트는 transition으로 표시하세요.

**잘못된 예: 스크롤 때마다 UI를 차단함**

```tsx
function ScrollTracker() {
  const [scrollY, setScrollY] = useState(0);
  useEffect(() => {
    const handler = () => setScrollY(window.scrollY);
    window.addEventListener('scroll', handler, { passive: true });
    return () => window.removeEventListener('scroll', handler);
  }, []);
}
```

    window.addEventListener('scroll', handler, { passive: true });
    return () => window.removeEventListener('scroll', handler);

}, []);
}

````

---

## 6. 렌더링 성능

**영향도: MEDIUM**

렌더링 프로세스를 최적화하면 브라우저가 수행해야 하는 작업량이 줄어듭니다.

### 6.1 SVG 요소 대신 SVG 래퍼 애니메이션 처리

**영향도: LOW (하드웨어 가속 활성화)**

많은 브라우저가 SVG 요소 자체의 CSS3 애니메이션에 대해 하드웨어 가속을 지원하지 않습니다. SVG를 `<div>`로 감싸고 래퍼에 애니메이션을 적용하세요.

**잘못된 예: SVG 직접 애니메이션 - 하드웨어 가속 미지원**

```tsx
function LoadingSpinner() {
  return (
    <svg
      className="animate-spin"
      width="24"
      height="24"
      viewBox="0 0 24 24"
    >
      <circle cx="12" cy="12" r="10" stroke="currentColor" />
    </svg>
  );
}
````

**올바른 예: 래퍼 div 애니메이션 - 하드웨어 가속 지원**

```tsx
function LoadingSpinner() {
  return (
    <div className="animate-spin">
      <svg width="24" height="24" viewBox="0 0 24 24">
        <circle cx="12" cy="12" r="10" stroke="currentColor" />
      </svg>
    </div>
  );
}
```

이는 모든 CSS transform 및 transition (`transform`, `opacity`, `translate`, `scale`, `rotate`)에 적용됩니다. 래퍼 div를 사용하면 브라우저가 GPU 가속을 활용하여 더 부드러운 애니메이션을 보여줄 수 있습니다.

### 6.2 긴 목록을 위한 CSS content-visibility

**영향도: HIGH (더 빠른 초기 렌더링)**

화면 밖(off-screen) 요소의 렌더링을 지연시키기 위해 `content-visibility: auto`를 적용하세요.

**CSS:**

```css
.message-item {
  content-visibility: auto;
  contain-intrinsic-size: 0 80px;
}
```

**예시:**

```tsx
function MessageList({ messages }: { messages: Message[] }) {
  return (
    <div className="overflow-y-auto h-screen">
      {messages.map((msg) => (
        <div key={msg.id} className="message-item">
          <Avatar user={msg.author} />
          <div>{msg.content}</div>
        </div>
      ))}
    </div>
  );
}
```

1,000개의 메시지가 있는 경우, 브라우저는 화면 밖에 있는 약 990개 아이템에 대한 레이아웃/페인팅을 건너뜁니다 (초기 렌더링 속도 약 10배 향상).

### 6.3 정적 JSX 요소 호이스팅

**영향도: LOW (재생성 방지)**

정적인 JSX 요소를 컴포넌트 외부로 추출하여 매 렌더링 시 재생성되는 것을 방지하세요.

**잘못된 예: 렌더링 때마다 요소를 다시 생성함**

```tsx
function LoadingSkeleton() {
  return <div className="animate-pulse h-20 bg-gray-200" />;
}

function Container() {
  return <div>{loading && <LoadingSkeleton />}</div>;
}
```

**올바른 예: 동일한 요소를 재사용함**

```tsx
const loadingSkeleton = <div className="animate-pulse h-20 bg-gray-200" />;

function Container() {
  return <div>{loading && loadingSkeleton}</div>;
}
```

이는 크고 정적인 SVG 노드와 같이 매 렌더링 시 재생성 비용이 큰 경우 특히 유용합니다.

**참고:** 프로젝트에 [React Compiler](https://react.dev/learn/react-compiler)가 활성화되어 있다면, 컴파일러가 정적 JSX 요소를 자동으로 호이스팅하고 컴포넌트 리렌더링을 최적화하므로 수동 호이스팅이 필요하지 않습니다.

### 6.4 SVG 정밀도 최적화

**영향도: LOW (파일 크기 감소)**

파일 크기를 줄이기 위해 SVG 좌표 정밀도를 낮추세요. 최적의 정밀도는 viewBox 크기에 따라 다르지만, 일반적으로 정밀도를 낮추는 것이 권장됩니다.

**잘못된 예: 과도한 정밀도**

```svg
<path d="M 10.293847 20.847362 L 30.938472 40.192837" />
```

**올바른 예: 소수점 1자리**

```svg
<path d="M 10.3 20.8 L 30.9 40.2" />
```

**SVGO를 이용한 자동화:**

```bash
npx svgo --precision=1 --multipass icon.svg
```

### 6.5 깜빡임 없는 하이드레이션 불일치 방지

**영향도: MEDIUM (시각적 깜빡임 및 하이드레이션 에러 방지)**

클라이언트 측 저장소(localStorage, 쿠키)에 의존하는 콘텐츠를 렌더링할 때, React가 하이드레이션되기 전에 DOM을 업데이트하는 동기 스크립트를 주입하여 SSR 에러와 하이드레이션 후 깜빡임을 모두 방지하세요.

**잘못된 예: SSR 에러 발생**

```tsx
function ThemeWrapper({ children }: { children: ReactNode }) {
  // 서버에서는 localStorage를 사용할 수 없어 에러가 발생함
  const theme = localStorage.getItem('theme') || 'light';

  return <div className={theme}>{children}</div>;
}
```

서버 측 렌더링 중에 `localStorage`가 정의되지 않아 실패하게 됩니다.

**잘못된 예: 시각적 깜빡임 발생**

```tsx
function ThemeWrapper({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState('light');

  useEffect(() => {
    // 하이드레이션 이후에 실행되어 시각적 깜빡임(flash) 유발
    const stored = localStorage.getItem('theme');
    if (stored) {
      setTheme(stored);
    }
  }, []);

  return <div className={theme}>{children}</div>;
}
```

컴포넌트가 처음에는 기본값(`light`)으로 렌더링되었다가 하이드레이션 직후 업데이트되면서, 잘못된 콘텐츠가 순간적으로 보이는 현상이 발생합니다.

**올바른 예: 깜빡임 없고 하이드레이션 불일치도 없음**

```tsx
function ThemeWrapper({ children }: { children: ReactNode }) {
  return (
    <>
      <div id="theme-wrapper">{children}</div>
      <script
        dangerouslySetInnerHTML={{
          __html: `
            (function() {
              try {
                var theme = localStorage.getItem('theme') || 'light';
                var el = document.getElementById('theme-wrapper');
                if (el) el.className = theme;
              } catch (e) {}
            })();
          `,
        }}
      />
    </>
  );
}
```

인라인 스크립트는 요소가 표시되기 전에 동기적으로 실행되어 DOM에 올바른 값이 이미 적용되어 있도록 보장합니다. 깜빡임도 없고 하이드레이션 불일치도 발생하지 않습니다.

이 패턴은 테마 토글, 사용자 설정, 인증 상태, 그리고 기본값 노출 없이 즉시 렌더링되어야 하는 모든 클라이언트 전용 데이터에 특히 유용합니다.

### 6.6 표시/숨김을 위해 Activity 컴포넌트 사용

**영향도: MEDIUM (상태 및 DOM 유지)**

가시성이 자주 토글되는 비용이 큰 컴포넌트의 상태와 DOM을 유지하기 위해 React의 `<Activity>`를 사용하세요.

**사용 방법:**

```tsx
import { Activity } from 'react';

function Dropdown({ isOpen }: Props) {
  return (
    <Activity mode={isOpen ? 'visible' : 'hidden'}>
      <ExpensiveMenu />
    </Activity>
  );
}
```

불필요한 리렌더링과 상태 손실을 방지합니다.

### 6.7 명시적 조건부 렌더링 사용

**영향도: LOW (0이나 NaN 렌더링 방지)**

조건이 `0`, `NaN` 또는 렌더링될 수 있는 다른 falsy 값인 경우, `&&` 대신 명시적인 삼항 연산자(`? :`)를 사용하여 조건부 렌더링을 수행하세요.

**잘못된 예: count가 0일 때 "0"이 렌더링됨**

```tsx
function Badge({ count }: { count: number }) {
  return <div>{count && <span className="badge">{count}</span>}</div>;
}

// count = 0일 때 렌더링 결과: <div>0</div>
// count = 5일 때 렌더링 결과: <div><span class="badge">5</span></div>
```

**올바른 예: count가 0일 때 아무것도 렌더링되지 않음**

```tsx
function Badge({ count }: { count: number }) {
  return <div>{count > 0 ? <span className="badge">{count}</span> : null}</div>;
}

// count = 0일 때 렌더링 결과: <div></div>
// count = 5일 때 렌더링 결과: <div><span class="badge">5</span></div>
```

---

## 7. JavaScript 성능

**영향도: LOW-MEDIUM**

핫 패스(hot path)에 대한 미세 최적화가 모여 유의미한 개선을 이룰 수 있습니다.

### 7.1 DOM CSS 변경 사항 일괄 처리

**영향도: MEDIUM (Reflow/Repaint 감소)**

스타일을 속성 하나씩 변경하지 마세요. 브라우저의 reflow를 최소화하기 위해 클래스나 `cssText`를 사용하여 여러 CSS 변경 사항을 한데 묶으세요.

**잘못된 예: 여러 번의 reflow 발생**

```typescript
function updateElementStyles(element: HTMLElement) {
  // 각 줄이 reflow를 트리거함
  element.style.width = '100px';
  element.style.height = '200px';
  element.style.backgroundColor = 'blue';
  element.style.border = '1px solid black';
}
```

**올바른 예: 클래스 추가 - 1번의 reflow**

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
  element.classList.add('highlighted-box');
}
```

**올바른 예: cssText 변경 - 1번의 reflow**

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

가능하면 인라인 스타일보다 CSS 클래스를 선호하세요. 클래스는 브라우저에 의해 캐싱되며 더 나은 관심사 분리를 제공합니다.

### 7.2 반복 조회를 위한 인덱스 맵 구축

**영향도: LOW-MEDIUM (100만 건의 연산을 2천 건으로 단축)**

동일한 키로 `.find()`를 여러 번 호출하는 경우 Map을 사용해야 합니다.

**잘못된 예 (조회당 O(n)):**

```typescript
function processOrders(orders: Order[], users: User[]) {
  return orders.map((order) => ({
    ...order,
    user: users.find((u) => u.id === order.userId),
  }));
}
```

**올바른 예 (조회당 O(1)):**

```typescript
function processOrders(orders: Order[], users: User[]) {
  const userById = new Map(users.map((u) => [u.id, u]));

  return orders.map((order) => ({
    ...order,
    user: userById.get(order.userId),
  }));
}
```

맵을 한 번 구축(O(n))하면, 모든 조회는 O(1)이 됩니다.
1,000개의 주문 × 1,000명의 사용자일 때: 100만 번의 연산 → 2,000번의 연산.

### 7.3 루프 내 프로퍼티 접근 캐싱

**영향도: LOW-MEDIUM (조회 횟수 감소)**

핫 패스(hot path)에서는 객체 프로퍼티 조회를 캐싱하세요.

**잘못된 예: N번 반복 시 3회의 조회 발생**

```typescript
for (let i = 0; i < arr.length; i++) {
  process(obj.config.settings.value);
}
```

**올바른 예: 총 1회 조회**

```typescript
const value = obj.config.settings.value;
const len = arr.length;
for (let i = 0; i < len; i++) {
  process(value);
}
```

### 7.4 반복되는 함수 호출 캐싱

**영향도: MEDIUM (불필요한 연산 방지)**

렌더링 중에 동일한 입력값으로 함수가 반복적으로 호출될 때, 모듈 레벨 Map을 사용하여 함수 결과를 캐싱하세요.

**잘못된 예: 불필요한 중복 연산**

```typescript
function ProjectList({ projects }: { projects: Project[] }) {
  return (
    <div>
      {projects.map(project => {
        // 동일한 프로젝트 이름에 대해 slugify()가 100번 이상 호출될 수 있음
        const slug = slugify(project.name);

        return <ProjectCard key={project.id} slug={slug} />;
      })}
    </div>
  );
}
```

**올바른 예: 결과 캐싱**

```typescript
// 모듈 레벨 캐시
const slugifyCache = new Map<string, string>();

function cachedSlugify(text: string): string {
  if (slugifyCache.has(text)) {
    return slugifyCache.get(text)!;
  }
  const result = slugify(text);
  slugifyCache.set(text, result);
  return result;
}

function ProjectList({ projects }: { projects: Project[] }) {
  return (
    <div>
      {projects.map(project => {
        // 고유한 프로젝트 이름당 한 번만 연산됨
        const slug = cachedSlugify(project.name);

        return <ProjectCard key={project.id} slug={slug} />;
      })}
    </div>
  );
}
```

**단일 값 함수를 위한 더 간단한 패턴:**

```typescript
let isLoggedInCache: boolean | null = null;

function isLoggedIn(): boolean {
  if (isLoggedInCache !== null) {
    return isLoggedInCache;
  }

  isLoggedInCache = document.cookie.includes('auth=');
  return isLoggedInCache;
}

// 인증 상태 변경 시 캐시 지우기
function onAuthChange() {
  isLoggedInCache = null;
}
```

훅(hook)이 아닌 Map을 사용하면 React 컴포넌트뿐만 아니라 유틸리티, 이벤트 핸들러 등 어디서나 작동합니다.

참조: [https://vercel.com/blog/how-we-made-the-vercel-dashboard-twice-as-fast](https://vercel.com/blog/how-we-made-the-vercel-dashboard-twice-as-fast)

### 7.5 Storage API 호출 캐싱

**영향도: LOW-MEDIUM (비싼 I/O 비용 감소)**

`localStorage`, `sessionStorage`, `document.cookie`는 동기식이며 비용이 많이 듭니다. 메모리의 Map에 읽기 값을 캐싱하세요.

**잘못된 예: 호출할 때마다 스토리지를 읽음**

```typescript
function getTheme() {
  return localStorage.getItem('theme') ?? 'light';
}
// 10번 호출 = 10번의 스토리지 읽기 발생
```

**올바른 예: Map 캐시 사용**

```typescript
const storageCache = new Map<string, string | null>();

function getLocalStorage(key: string) {
  if (!storageCache.has(key)) {
    storageCache.set(key, localStorage.getItem(key));
  }
  return storageCache.get(key);
}

function setLocalStorage(key: string, value: string) {
  localStorage.setItem(key, value);
  storageCache.set(key, value); // 캐시 동기화
}
```

훅(hook)이 아닌 Map을 사용하면 React 컴포넌트뿐만 아니라 유틸리티, 이벤트 핸들러 등 어디서나 작동합니다.

**쿠키 캐싱:**

```typescript
let cookieCache: Record<string, string> | null = null;

function getCookie(name: string) {
  if (!cookieCache) {
    cookieCache = Object.fromEntries(document.cookie.split('; ').map((c) => c.split('=')));
  }
  return cookieCache[name];
}
```

**중요: 외부 변경 시 캐시 무효화**

```typescript
window.addEventListener('storage', (e) => {
  if (e.key) storageCache.delete(e.key);
});

document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'visible') {
    storageCache.clear();
  }
});
```

다른 탭이나 서버 설정 쿠키 등에 의해 스토리지 내용이 외부에서 변경될 수 있다면 캐시를 무효화해야 합니다.

### 7.6 여러 배열 반복 통합

**영향도: LOW-MEDIUM (반복 횟수 감소)**

여러 번의 `.filter()`나 `.map()` 호출은 배열을 여러 번 순회하게 합니다. 이를 하나의 루프로 통합하세요.

**잘못된 예: 3번의 순회 발생**

```typescript
const admins = users.filter((u) => u.isAdmin);
const testers = users.filter((u) => u.isTester);
const inactive = users.filter((u) => !u.isActive);
```

**올바른 예: 1번의 순회 발생**

```typescript
const admins: User[] = [];
const testers: User[] = [];
const inactive: User[] = [];

for (const user of users) {
  if (user.isAdmin) admins.push(user);
  if (user.isTester) testers.push(user);
  if (!user.isActive) inactive.push(user);
}
```

### 7.7 배열 비교 시 조기 길이 확인

**영향도: MEDIUM-HIGH (길이가 다를 때 비용이 큰 작업 방지)**

정렬, 깊은 비교(deep equality), 직렬화 등 비용이 큰 작업으로 배열을 비교할 때는 길이를 먼저 확인하세요. 길이가 다르면 두 배열은 같을 수 없습니다.

실제 애플리케이션에서 이 최적화는 hot path(이벤트 핸들러, 렌더 루프)에서 실행되는 비교 작업에 특히 가치가 있습니다.

**잘못된 예: 항상 비용이 큰 비교를 수행함**

```typescript
function hasChanges(current: string[], original: string[]) {
  // 길이가 다르더라도 항상 정렬 및 조인(join)을 수행함
  return current.sort().join() !== original.sort().join();
}
```

`current.length`가 5이고 `original.length`가 100일 때도 두 번의 O(n log n) 정렬이 실행됩니다. 또한 배열을 합치고 문자열을 비교하는 데 따른 오버헤드도 발생합니다.

**올바른 예 (O(1) 길이 확인 우선 수행):**

```typescript
function hasChanges(current: string[], original: string[]) {
  // 길이가 다르면 즉시 반환
  if (current.length !== original.length) {
    return true;
  }
  // 길이가 같을 때만 정렬/비교 수행
  const currentSorted = current.toSorted();
  const originalSorted = original.toSorted();
  for (let i = 0; i < currentSorted.length; i++) {
    if (currentSorted[i] !== originalSorted[i]) {
      return true;
    }
  }
  return false;
}
```

이 새로운 방식이 더 효율적인 이유:

- 길이가 다를 때 정렬 및 조인에 드는 오버헤드를 피할 수 있습니다.
- 합쳐진 문자열에 대한 메모리 소비를 피할 수 있습니다 (대형 배열에서 특히 중요).
- 원본 배열을 변형(mutate)시키지 않습니다.
- 차이점이 발견되는 즉시 조기에 반환합니다.

### 7.8 함수에서 조기 반환

**영향도: LOW-MEDIUM (불필요한 연산 방지)**

결과가 결정되었다면 즉시 반환하여 불필요한 처리를 건너뛰세요.

**잘못된 예: 에러를 찾은 후에도 모든 항목을 계속 처리함**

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
    // 에러를 찾은 후에도 모든 사용자를 계속해서 확인하고 있음
  }

  return hasError ? { valid: false, error: errorMessage } : { valid: true };
}
```

**올바른 예: 첫 에러 발견 즉시 반환함**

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

### 7.9 RegExp 생성 호이스팅

**영향도: LOW-MEDIUM (재생성 방지)**

렌더링 내부에서 RegExp를 생성하지 마세요. 모듈 스코프로 호이스팅하거나 `useMemo()`를 사용하여 메모이제이션하세요.

**잘못된 예: 렌더링마다 새로운 RegExp 생성**

```tsx
function Highlighter({ text, query }: Props) {
  const regex = new RegExp(`(${query})`, 'gi');
  const parts = text.split(regex);
  return <>{parts.map((part, i) => ...)}</>;
}
```

**올바른 예: 메모이제이션 또는 호이스팅**

```tsx
const EMAIL_REGEX = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

function Highlighter({ text, query }: Props) {
  const regex = useMemo(
    () => new RegExp(`(${escapeRegex(query)})`, 'gi'),
    [query]
  );
  const parts = text.split(regex);
  return <>{parts.map((part, i) => ...)}</>;
}
```

**주의: 글로벌 정규표현식은 가변적인(mutable) 상태를 가집니다**

글로벌 정규식(`/g`)은 가변적인 `lastIndex` 상태를 가집니다:

```typescript
const regex = /foo/g;
regex.test('foo'); // true, lastIndex = 3
regex.test('foo'); // false, lastIndex = 0
```

### 7.10 정렬 대신 루프를 사용하여 최소/최대값 도출

**영향도: LOW (O(n log n) 대신 O(n))**

가장 작거나 큰 요소를 찾는 데는 배열을 한 번만 순회하면 됩니다. 정렬은 불필요하고 속도도 느립니다.

**잘못된 예 (O(n log n) - 최근 항목을 찾기 위해 정렬):**

```typescript
interface Project {
  id: string;
  name: string;
  updatedAt: number;
}

function getLatestProject(projects: Project[]) {
  const sorted = [...projects].sort((a, b) => b.updatedAt - a.updatedAt);
  return sorted[0];
}
```

최대값 하나를 찾기 위해 전체 배열을 정렬하고 있습니다.

**잘못된 예 (O(n log n) - 가장 오래된 항목과 최신 항목을 위해 정렬):**

```typescript
function getOldestAndNewest(projects: Project[]) {
  const sorted = [...projects].sort((a, b) => a.updatedAt - b.updatedAt);
  return { oldest: sorted[0], newest: sorted[sorted.length - 1] };
}
```

최소/최대값만 필요한데도 여전히 불필요하게 정렬합니다.

**올바른 예 (O(n) - 단일 루프):**

```typescript
function getLatestProject(projects: Project[]) {
  if (projects.length === 0) return null;

  let latest = projects[0];

  for (let i = 1; i < projects.length; i++) {
    if (projects[i].updatedAt > latest.updatedAt) {
      latest = projects[i];
    }
  }

  return latest;
}

function getOldestAndNewest(projects: Project[]) {
  if (projects.length === 0) return { oldest: null, newest: null };

  let oldest = projects[0];
  let newest = projects[0];

  for (let i = 1; i < projects.length; i++) {
    if (projects[i].updatedAt < oldest.updatedAt) oldest = projects[i];
    if (projects[i].updatedAt > newest.updatedAt) newest = projects[i];
  }

  return { oldest, newest };
}
```

배열을 한 번만 순회하며 복사나 정렬이 발생하지 않습니다.

**대안: 소형 배열인 경우 Math.min/Math.max 사용**

```typescript
const numbers = [5, 2, 8, 1, 9];
const min = Math.min(...numbers);
const max = Math.max(...numbers);
```

이는 작은 배열에서는 잘 작동하지만, 스프레드 연산자의 제한으로 인해 매우 큰 배열에서는 느려질 수 있습니다. 안정성을 위해 루프 방식을 사용하세요.

### 7.11 O(1) 조회를 위해 Set/Map 사용

**영향도: LOW-MEDIUM (O(n)을 O(1)로 단축)**

반복적인 소속 여부 확인(membership check)을 위해 배열을 Set/Map으로 변환하세요.

**잘못된 예 (조회당 O(n)):**

```typescript
const allowedIds = ['a', 'b', 'c', ...];
items.filter(item => allowedIds.includes(item.id));
```

**올바른 예 (조회당 O(1)):**

```typescript
const allowedIds = new Set(['a', 'b', 'c', ...]);
items.filter(item => allowedIds.has(item.id));
```

### 7.12 불변성을 위해 sort() 대신 toSorted() 사용

**영향도: MEDIUM-HIGH (React 상태에서의 뮤테이션 버그 방지)**

`.sort()`는 원본 배열을 변형(mutate)시키며, 이는 React 상태 및 props 사용 시 버그를 유발할 수 있습니다. 변형 없이 새로운 정렬 배열을 생성하려면 `.toSorted()`를 사용하세요.

**잘못된 예: 원본 배열을 변형함**

```typescript
function UserList({ users }: { users: User[] }) {
  // users prop 배열을 변형시킵니다!
  const sorted = useMemo(
    () => users.sort((a, b) => a.name.localeCompare(b.name)),
    [users]
  );
  return <div>{sorted.map(renderUser)}</div>;
}
```

**올바른 예: 새로운 배열을 생성함**

```typescript
function UserList({ users }: { users: User[] }) {
  // 새로운 정렬 배열을 생성하며 원본은 변경되지 않음
  const sorted = useMemo(
    () => users.toSorted((a, b) => a.name.localeCompare(b.name)),
    [users]
  );
  return <div>{sorted.map(renderUser)}</div>;
}
```

**React에서 이것이 중요한 이유:**

1. Props/State 뮤테이션은 React의 불변성 모델을 깨뜨립니다. React는 props와 state를 읽기 전용으로 취급할 것을 기대합니다.
2. 오래된 클로저 버그 유발 - 클로저(콜백, Effect) 내부에서 배열을 변형시키면 예기치 않은 동작이 발생할 수 있습니다.

**브라우저 지원: 구형 브라우저를 위한 폴백(Fallback)**

```typescript
// 구형 브라우저를 위한 폴백
const sorted = [...items].sort((a, b) => a.value - b.value);
```

`.toSorted()`는 모든 최신 브라우저(Chrome 110+, Safari 16+, Firefox 115+, Node.js 20+)에서 사용 가능합니다. 구형 환경의 경우 스프레드 연산자를 사용하세요.

**기타 불변 배열 메서드:**

- `.toSorted()` - 불변 정렬
- `.toReversed()` - 불변 반전(reverse)
- `.toSpliced()` - 불변 splice
- `.with()` - 불변 요소 교체

---

## 8. 고급 패턴

**영향도: LOW**

특정 상황에서 정밀한 구현이 필요한 고급 패턴입니다.

### 8.1 이벤트 핸들러를 Ref에 저장

**영향도: LOW (안정적인 구독)**

콜백이 변경되어도 재구독(re-subscribe)하지 않아야 하는 Effect에서 사용할 경우 콜백을 ref에 저장하세요.

**잘못된 예: 렌더링 때마다 재구독함**

```tsx
function useWindowEvent(event: string, handler: () => void) {
  useEffect(() => {
    window.addEventListener(event, handler);
    return () => window.removeEventListener(event, handler);
  }, [event, handler]);
}
```

**올바른 예: 안정적인 구독**

```tsx
import { useEffectEvent } from 'react';

function useWindowEvent(event: string, handler: () => void) {
  const onEvent = useEffectEvent(handler);

  useEffect(() => {
    window.addEventListener(event, onEvent);
    return () => window.removeEventListener(event, onEvent);
  }, [event]);
}
```

**최신 React를 사용하는 경우 `useEffectEvent`를 대안으로 사용하세요:**

`useEffectEvent`는 동일한 패턴을 위해 더 깔끔한 API를 제공합니다. 항상 최신 버전의 핸들러를 호출하는 안정적인 함수 참조를 생성합니다.

### 8.2 useLatest로 안정적인 콜백 Ref

**영향도: LOW (Effect 재실행 방지)**

의존성 배열에 추가하지 않고도 콜백 내에서 최신 값에 접근하세요. 오래된 클로저를 피하면서도 Effect의 불필요한 재실행을 방지합니다.

**구현:**

```typescript
function useLatest<T>(value: T) {
  const ref = useRef(value);
  useEffect(() => {
    ref.current = value;
  }, [value]);
  return ref;
}
```

**잘못된 예: 콜백이 바뀔 때마다 Effect가 재실행됨**

```tsx
function SearchInput({ onSearch }: { onSearch: (q: string) => void }) {
  const [query, setQuery] = useState('');

  useEffect(() => {
    const timeout = setTimeout(() => onSearch(query), 300);
    return () => clearTimeout(timeout);
  }, [query, onSearch]);
}
```

**올바른 예: 안정적인 Effect, 최신 콜백 사용**

```tsx
function SearchInput({ onSearch }: { onSearch: (q: string) => void }) {
  const [query, setQuery] = useState('');
  const onSearchRef = useLatest(onSearch);

  useEffect(() => {
    const timeout = setTimeout(() => onSearchRef.current(query), 300);
    return () => clearTimeout(timeout);
  }, [query]);
}
```

---

## 참조 (References)

1. [https://react.dev](https://react.dev)
2. [https://nextjs.org](https://nextjs.org)
3. [https://swr.vercel.app](https://swr.vercel.app)
4. [https://github.com/shuding/better-all](https://github.com/shuding/better-all)
5. [https://github.com/isaacs/node-lru-cache](https://github.com/isaacs/node-lru-cache)
6. [https://vercel.com/blog/how-we-optimized-package-imports-in-next-js](https://vercel.com/blog/how-we-optimized-package-imports-in-next-js)
7. [https://vercel.com/blog/how-we-made-the-vercel-dashboard-twice-as-fast](https://vercel.com/blog/how-we-made-the-vercel-dashboard-twice-as-fast)
