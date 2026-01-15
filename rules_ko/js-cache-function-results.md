---
title: 반복되는 함수 호출 결과 캐싱
impact: MEDIUM
impactDescription: 불필요한 중복 연산 방지
tags: javascript, cache, memoization, performance
---

## 반복되는 함수 호출 결과 캐싱

렌더링 중 동일한 입력으로 함수가 반복 호출되는 경우, 모듈 수준의 Map을 사용하여 결과를 캐싱하세요.

**잘못된 예 (중복 연산 발생):**

```typescript
function ProjectList({ projects }: { projects: Project[] }) {
  return (
    <div>
      {projects.map(project => {
        // 동일한 프로젝트 이름에 대해 slugify()가 수백 번 호출될 수 있음
        const slug = slugify(project.name)

        return <ProjectCard key={project.id} slug={slug} />
      })}
    </div>
  )
}
```

**올바른 예 (결과 캐싱):**

```typescript
// 모듈 수준의 캐시
const slugifyCache = new Map<string, string>()

function cachedSlugify(text: string): string {
  if (slugifyCache.has(text)) {
    return slugifyCache.get(text)!
  }
  const result = slugify(text)
  slugifyCache.set(text, result)
  return result
}

function ProjectList({ projects }: { projects: Project[] }) {
  return (
    <div>
      {projects.map(project => {
        // 고유한 프로젝트 이름당 한 번만 연산됨
        const slug = cachedSlugify(project.name)

        return <ProjectCard key={project.id} slug={slug} />
      })}
    </div>
  )
}
```

**단일 값 함수의 단순한 패턴:**

```typescript
let isLoggedInCache: boolean | null = null;

function isLoggedIn(): boolean {
  if (isLoggedInCache !== null) {
    return isLoggedInCache;
  }

  isLoggedInCache = document.cookie.includes('auth=');
  return isLoggedInCache;
}

// 인증 상태 변경 시 캐시 초기화
function onAuthChange() {
  isLoggedInCache = null;
}
```

Hook이 아닌 Map을 사용하면 React 컴포넌트뿐만 아니라 유틸리티, 이벤트 핸들러 등 어디서나 작동합니다.

참고: [How we made the Vercel Dashboard twice as fast](https://vercel.com/blog/how-we-made-the-vercel-dashboard-twice-as-fast)
