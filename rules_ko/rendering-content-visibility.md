---
title: 긴 목록을 위한 CSS content-visibility 활용
impact: HIGH
impactDescription: 초기 렌더링 속도 향상
tags: rendering, css, content-visibility, long-lists
---

## 긴 목록을 위한 CSS content-visibility 활용

`content-visibility: auto`를 적용하여 화면 밖 요소의 렌더링을 지연시키세요.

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

1,000개의 메시지가 있을 때, 브라우저는 화면 밖에 있는 약 990개 아이템의 레이아웃/페인팅 과정을 건너뜁니다 (초기 렌더링 최대 10배 향상).
