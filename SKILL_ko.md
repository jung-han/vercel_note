---
name: vercel-react-best-practices-ko
description: Vercel Engineering의 React 및 Next.js 성능 최적화 가이드라인입니다. 이 스킬은 React/Next.js 코드를 작성, 검토 또는 리팩토링할 때 최적의 성능 패턴을 보장하기 위해 사용해야 합니다. React 컴포넌트, Next.js 페이지, 데이터 페칭, 번들 최적화 또는 성능 개선과 관련된 작업에서 활성화됩니다.
---

# Vercel React 모범 사례 (Vercel React Best Practices)

Vercel에서 관리하는 React 및 Next.js 애플리케이션을 위한 종합 성능 최적화 가이드입니다. 8개 카테고리에 걸쳐 45개(현재 47개)의 규칙을 포함하고 있으며, 자동 리팩토링 및 코드 생성을 안내하기 위해 영향도에 따라 우선순위가 지정되어 있습니다.

## 적용 시점

다음과 같은 경우에 이 가이드라인을 참조하세요:

- 새로운 React 컴포넌트나 Next.js 페이지를 작성할 때
- 데이터 페칭(클라이언트 또는 서버 측)을 구현할 때
- 성능 문제에 대해 코드를 검토할 때
- 기존 React/Next.js 코드를 리팩토링할 때
- 번들 크기나 로딩 시간을 최적화할 때

## 우선순위에 따른 규칙 카테고리

| 우선순위 | 카테고리                  | 영향도      | 접두사       |
| -------- | ------------------------- | ----------- | ------------ |
| 1        | Waterfall 제거            | CRITICAL    | `async-`     |
| 2        | 번들 크기 최적화          | CRITICAL    | `bundle-`    |
| 3        | 서버 측 성능              | HIGH        | `server-`    |
| 4        | 클라이언트 측 데이터 페칭 | MEDIUM-HIGH | `client-`    |
| 5        | 리렌더링 최적화           | MEDIUM      | `rerender-`  |
| 6        | 렌더링 성능               | MEDIUM      | `rendering-` |
| 7        | JavaScript 성능           | LOW-MEDIUM  | `js-`        |
| 8        | 고급 패턴                 | LOW         | `advanced-`  |

## 빠른 참조 (Quick Reference)

### 1. Waterfall 제거 (CRITICAL)

- `async-defer-await` - 실제로 사용되는 분기(branch) 내부로 await 이동
- `async-parallel` - 독립적인 작업에는 Promise.all() 사용
- `async-dependencies` - 부분적 의존성에는 better-all 패턴 사용
- `async-api-routes` - Promise는 일찍 시작하고, API 라우트 후반부에서 await
- `async-suspense-boundaries` - 콘텐츠 스트리밍을 위해 Suspense 사용

### 2. 번들 크기 최적화 (CRITICAL)

- `bundle-barrel-imports` - 배럴(barrel) 파일을 피하고 직접 임포트
- `bundle-dynamic-imports` - 무거운 컴포넌트에는 next/dynamic 사용
- `bundle-defer-third-party` - 분석/로깅 도구는 하이드레이션 이후에 로드
- `bundle-conditional` - 기능이 활성화될 때만 모듈 로드
- `bundle-preload` - 체감 속도 향상을 위해 호버/포커스 시 프리로드

### 3. 서버 측 성능 (HIGH)

- `server-cache-react` - 요청 당 중복 제거를 위해 React.cache() 사용
- `server-cache-lru` - 요청 간 캐싱을 위해 LRU 캐시 사용
- `server-serialization` - 클라이언트 컴포넌트로 전달되는 데이터 최소화
- `server-parallel-fetching` - 페칭 병렬화를 위해 컴포넌트 구조 재편성
- `server-after-nonblocking` - 비차단 작업을 위해 after() 사용

### 4. 클라이언트 측 데이터 페칭 (MEDIUM-HIGH)

- `client-swr-dedup` - 자동 요청 중복 제거를 위해 SWR 사용
- `client-event-listeners` - 글로벌 이벤트 리스너 중복 제거

### 5. 리렌더링 최적화 (MEDIUM)

- `rerender-defer-reads` - 콜백에서만 사용되는 상태는 구독하지 않기
- `rerender-memo` - 비용이 큰 작업은 메모이제이션된 컴포넌트로 추출
- `rerender-dependencies` - Effect에서 원시 값 의존성 사용
- `rerender-derived-state` - 가공되지 않은 값 대신 파생된 불리언 구독
- `rerender-functional-setstate` - 안정적인 콜백을 위해 함수형 setState 사용
- `rerender-lazy-state-init` - 비용이 큰 값의 경우 useState에 함수 전달
- `rerender-transitions` - 비긴급 업데이트에 startTransition 사용

### 6. 렌더링 성능 (MEDIUM)

- `rendering-animate-svg-wrapper` - SVG 대신 div 래퍼 애니메이션 처리
- `rendering-content-visibility` - 긴 목록에는 content-visibility 사용
- `rendering-hoist-jsx` - 정적 JSX를 컴포넌트 외부로 추출
- `rendering-svg-precision` - SVG 좌표 정밀도 감소
- `rendering-hydration-no-flicker` - 클라이언트 전용 데이터에 인라인 스크립트 사용
- `rendering-activity` - 표시/숨김 처리에 Activity 컴포넌트 사용
- `rendering-conditional-render` - 조건부 렌더링 시 && 대신 삼항 연산자 사용

### 7. JavaScript 성능 (LOW-MEDIUM)

- `js-batch-dom-css` - 클래스나 cssText를 통해 CSS 변경 사항 그룹화
- `js-index-maps` - 반복되는 조회를 위해 Map 구축
- `js-cache-property-access` - 루프 내에서 객체 프로퍼티 캐싱
- `js-cache-function-results` - 모듈 레벨 Map에 함수 결과 캐싱
- `js-cache-storage` - localStorage/sessionStorage 읽기 값 캐싱
- `js-combine-iterations` - 여러 개의 filter/map을 하나의 루프로 통합
- `js-length-check-first` - 비용이 큰 비교 전에 배열 길이 확인
- `js-early-exit` - 함수에서 조기 반환(early return)
- `js-hoist-regexp` - 루프 외부로 RegExp 생성 위치 이동
- `js-min-max-loop` - 정렬 대신 루프를 사용하여 최소/최대값 도출
- `js-set-map-lookups` - O(1) 조회를 위해 Set/Map 사용
- `js-tosorted-immutable` - 불변성을 위해 toSorted() 사용

### 8. 고급 패턴 (LOW)

- `advanced-event-handler-refs` - 이벤트 핸들러를 ref에 저장
- `advanced-use-latest` - 안정적인 콜백 ref를 위해 useLatest 사용

## 사용 방법

상세한 설명과 코드 예시는 개별 규칙 파일을 참조하세요:

```
rules/async-parallel.md
rules/bundle-barrel-imports.md
rules/_sections.md
```

각 규칙 파일에는 다음 내용이 포함되어 있습니다:

- 중요성에 대한 간략한 설명
- 설명과 함께 포함된 잘못된 코드 예시
- 설명과 함께 포함된 올바른 코드 예시
- 추가적인 컨텍스트 및 참조 문헌

## 전체 컴파일 문서

모든 규칙이 확장된 전체 가이드는 `AGENTS.md`를 참조하세요.
