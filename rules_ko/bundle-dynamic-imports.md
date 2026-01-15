---
title: 무거운 컴포넌트를 위한 다이내믹 임포트
impact: CRITICAL
impactDescription: TTI 및 LCP에 직접적인 영향
tags: bundle, dynamic-import, code-splitting, next-dynamic
---

## 무거운 컴포넌트를 위한 다이내믹 임포트

초기 렌더링에 필요하지 않은 대용량 컴포넌트는 `next/dynamic`을 사용하여 지연 로딩(lazy-load)하세요.

**잘못된 예 (Monaco 에디터가 메인 청크에 포함되어 약 300KB 추가):**

```tsx
import { MonacoEditor } from './monaco-editor';

function CodePanel({ code }: { code: string }) {
  return <MonacoEditor value={code} />;
}
```

**올바른 예 (Monaco 에디터를 필요할 때 로드):**

```tsx
import dynamic from 'next/dynamic';

const MonacoEditor = dynamic(() => import('./monaco-editor').then((m) => m.MonacoEditor), {
  ssr: false,
});

function CodePanel({ code }: { code: string }) {
  return <MonacoEditor value={code} />;
}
```
