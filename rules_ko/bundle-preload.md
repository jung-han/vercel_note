---
title: 사용자 의도에 기반한 프리로드
impact: MEDIUM
impactDescription: 체감 지연 시간 단축
tags: bundle, preload, user-intent, hover
---

## 사용자 의도에 기반한 프리로드

무거운 번들은 사용자가 필요로 하기 직전에 미리 로드(preload)하여 체감 지연 시간을 줄이세요.

**예시 (호버/포커스 시 프리로드):**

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

**예시 (기능 플래그 활성화 시 프리로드):**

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

`typeof window !== 'undefined'` 체크는 프리로드되는 모듈이 SSR 번들에 포함되는 것을 방지하여, 서버 번들 크기와 빌드 속도를 최적화합니다.
