---
title: 깜빡임 없는 하이드레이션 불일치 방지
impact: MEDIUM
impactDescription: 시각적 깜빡임 및 하이드레이션 에러 방지
tags: rendering, ssr, hydration, localStorage, flicker
---

## 깜빡임 없는 하이드레이션 불일치 방지

클라이언트 측 저장소(`localStorage`, 쿠키 등)에 의존하는 콘텐츠를 렌더링할 때, React가 하이드레이션(hydration)되기 전에 DOM을 업데이트하는 동기 스크립트를 삽입하면 SSR 오류와 하이드레이션 이후의 깜빡임을 모두 방지할 수 있습니다.

**잘못된 예 (SSR 중단):**

```tsx
function ThemeWrapper({ children }: { children: ReactNode }) {
  // 서버에는 localStorage가 없으므로 에러가 발생합니다.
  const theme = localStorage.getItem('theme') || 'light';

  return <div className={theme}>{children}</div>;
}
```

서버 측 렌더링 중에 `localStorage`가 정의되지 않아 에러가 발생합니다.

**잘못된 예 (시각적 깜빡임 발생):**

```tsx
function ThemeWrapper({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState('light');

  useEffect(() => {
    // 하이드레이션 이후에 실행되므로 시각적인 깜빡임(flash)이 발생합니다.
    const stored = localStorage.getItem('theme');
    if (stored) {
      setTheme(stored);
    }
  }, []);

  return <div className={theme}>{children}</div>;
}
```

컴포넌트가 먼저 기본값(`light`)으로 렌더링된 후 하이드레이션이 끝나고 나서 업데이트되므로, 잘못된 스타일이 잠깐 나타나는 현상이 발생합니다.

**올바른 예 (깜빡임과 하이드레이션 불일치 모두 해결):**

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

인라인 스크립트는 요소가 표시되기 전에 동기적으로 실행되어 DOM 환경을 올바른 값으로 미리 설정합니다. 이를 통해 깜빡임이나 하이드레이션 불일치 없이 즉각적으로 올바른 스타일을 보여줄 수 있습니다.

이 패턴은 테마 전환, 사용자 설정, 인증 상태 등 기본값으로의 깜빡임 없이 즉시 렌더링되어야 하는 클라이언트 전용 데이터에 매우 유용합니다.
