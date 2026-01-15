# React 모범 사례 (React Best Practices)

에이전트 및 LLM에 최적화된 React 모범 사례를 생성하고 유지 관리하기 위한 구조화된 저장소입니다.

## 구조

- `rules/` - 개별 규칙 파일 (한 파일당 하나의 규칙)
  - `_sections.md` - 섹션 메타데이터 (제목, 영향도, 설명)
  - `_template.md` - 새 규칙 생성을 위한 템플릿
  - `area-description.md` - 개별 규칙 파일 예시
- `src/` - 빌드 스크립트 및 유틸리티
- `metadata.json` - 문서 메타데이터 (버전, 조직, 초록)
- **`AGENTS.md`** - 컴파일된 결과물 (자동 생성됨)
- **`test-cases.json`** - LLM 평가를 위한 테스트 케이스 (자동 생성됨)

## 시작하기

1. 의존성 설치:

   ```bash
   pnpm install
   ```

2. 규칙으로부터 AGENTS.md 빌드:

   ```bash
   pnpm build
   ```

3. 규칙 파일 유효성 검사:

   ```bash
   pnpm validate
   ```

4. 테스트 케이스 추출:
   ```bash
   pnpm extract-tests
   ```

## 새 규칙 생성하기

1. `rules/_template.md` 파일을 `rules/area-description.md`로 복사합니다.
2. 적절한 영역 접두사(prefix)를 선택합니다:
   - `async-`: Waterfall 제거 (Section 1)
   - `bundle-`: 번들 크기 최적화 (Section 2)
   - `server-`: 서버 측 성능 (Section 3)
   - `client-`: 클라이언트 측 데이터 페칭 (Section 4)
   - `rerender-`: 리렌더링 최적화 (Section 5)
   - `rendering-`: 렌더링 성능 (Section 6)
   - `js-`: JavaScript 성능 (Section 7)
   - `advanced-`: 고급 패턴 (Section 8)
3. Frontmatter와 내용을 채웁니다.
4. 설명과 함께 명확한 예시가 포함되어 있는지 확인합니다.
5. `pnpm build`를 실행하여 AGENTS.md와 test-cases.json을 다시 생성합니다.

## 규칙 파일 구조

각 규칙 파일은 다음 구조를 따라야 합니다:

````markdown
---
title: 규칙 제목
impact: MEDIUM
impactDescription: 선택적 설명
tags: tag1, tag2, tag3
---

## 규칙 제목

규칙에 대한 간략한 설명과 왜 중요한지에 대한 이유를 적습니다.

**잘못된 예 (무엇이 잘못되었는지 설명):**

```typescript
// 잘못된 코드 예시
```
````

**올바른 예 (무엇이 옳은지 설명):**

```typescript
// 올바른 코드 예시
```

예시 이후의 추가적인 설명 텍스트(선택 사항).

참조: [링크](https://example.com)

## 파일 명명 규칙

- `_`로 시작하는 파일은 특수 파일입니다 (빌드에서 제외됨).
- 규칙 파일: `area-description.md` (예: `async-parallel.md`)
- 섹션은 파일 이름 접두사에서 자동으로 추론됩니다.
- 규칙은 각 섹션 내에서 제목순으로 정렬됩니다.
- ID(예: 1.1, 1.2)는 빌드 중에 자동으로 생성됩니다.

## 영향도 수준 (Impact Levels)

- `CRITICAL` - 최우선 순위, 중대한 성능 이점
- `HIGH` - 상당한 성능 향상
- `MEDIUM-HIGH` - 중간 이상의 이점
- `MEDIUM` - 중간 수준의 성능 향상
- `LOW-MEDIUM` - 낮은 수준에서 중간 사이의 이점
- `LOW` - 점진적인 개선

## 스크립트

- `pnpm build` - 규칙들을 AGENTS.md로 컴파일
- `pnpm validate` - 모든 규칙 파일 유효성 검사
- `pnpm extract-tests` - LLM 평가용 테스트 케이스 추출
- `pnpm dev` - 빌드 및 유효성 검토 실행

## 기여하기

규칙을 추가하거나 수정할 때:

1. 해당 섹션에 맞는 올바른 파일 접두사를 사용하세요.
2. `_template.md` 구조를 따르세요.
3. 설명과 함께 명확한 나쁜 예/좋은 예를 포함하세요.
4. 적절한 태그를 추가하세요.
5. `pnpm build`를 실행하여 AGENTS.md와 test-cases.json을 다시 생성하세요.
6. 규칙은 제목에 따라 자동으로 정렬됩니다 - 번호를 직접 관리할 필요가 없습니다!

## 감사의 말 (Acknowledgments)

원작자: [@shuding](https://x.com/shuding) ([Vercel](https://vercel.com)).
