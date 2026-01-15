---
title: 배럴 파일 임포트 피하기
impact: CRITICAL
impactDescription: 200-800ms 임포트 비용 발생, 빌드 속도 저하
tags: bundle, imports, tree-shaking, barrel-files, performance
---

## 배럴 파일 임포트 피하기

수천 개의 미사용 모듈이 로드되는 것을 방지하기 위해 배럴 파일 대신 소스 파일에서 직접 임포트하세요. **배럴 파일**이란 여러 모듈을 다시 내보내는(re-export) 진입점 파일입니다 (예: `export * from './module'`이 포함된 `index.js`).

인기 있는 아이콘이나 컴포넌트 라이브러리들은 엔트리 파일에 **최대 10,000개의 re-export**를 가질 수 있습니다. 많은 React 패키지들의 경우 **임포트하는 데만 200-800ms가 소요**되며, 이는 개발 속도와 운영 환경의 콜드 스타트(cold start) 모두에 영향을 미칩니다.

**트리 쉐이킹(tree-shaking)이 해결해주지 못하는 이유:** 라이브러리가 외부 모듈(bundled되지 않음)로 표시된 경우 번들러가 이를 최적화할 수 없습니다. 트리 쉐이킹을 위해 이를 번들링하면 전체 모듈 그래프 분석으로 인해 빌드가 상당히 느려집니다.

**잘못된 예 (라이브러리 전체를 로드):**

```tsx
import { Check, X, Menu } from 'lucide-react';
// 1,583개의 모듈을 로드하며 개발 환경에서 약 2.8초 추가 소요
// 런타임 비용: 모든 콜드 스타트에서 200-800ms 발생

import { Button, TextField } from '@mui/material';
// 2,225개의 모듈을 로드하며 개발 환경에서 약 4.2초 추가 소요
```

**올바른 예 (필요한 것만 로드):**

```tsx
import Check from 'lucide-react/dist/esm/icons/check';
import X from 'lucide-react/dist/esm/icons/x';
import Menu from 'lucide-react/dist/esm/icons/menu';
// 3개의 모듈만 로드 (약 2KB vs 1MB)

import Button from '@mui/material/Button';
import TextField from '@mui/material/TextField';
// 사용하는 모듈만 로드
```

**대안 (Next.js 13.5+):**

```js
// next.config.js - optimizePackageImports 사용
module.exports = {
  experimental: {
    optimizePackageImports: ['lucide-react', '@mui/material'],
  },
};

// 이후 편리한 배럴 임포트 방식 유지 가능:
import { Check, X, Menu } from 'lucide-react';
// 빌드 시점에 자동으로 직접 임포트 방식으로 변환됨
```

직접 임포트를 사용하면 개발 서버 부팅 속도가 15-70% 빨라지고, 빌드 속도는 28%, 콜드 스타트는 40% 개선되며 HMR도 훨씬 빨라집니다.

영향을 받는 주요 라이브러리: `lucide-react`, `@mui/material`, `@mui/icons-material`, `@tabler/icons-react`, `react-icons`, `@headlessui/react`, `@radix-ui/react-*`, `lodash`, `ramda`, `date-fns`, `rxjs`, `react-use`.

참고: [How we optimized package imports in Next.js](https://vercel.com/blog/how-we-optimized-package-imports-in-next-js)
