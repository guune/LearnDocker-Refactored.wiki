
# 사용법
## 1. 개요
MSW는 네트워크 요청을 가로채서 모의 응답(Mock Response)을 보내주는 라이브러리임. 브라우저(개발)와 Node(테스트) 환경 모두에서 동일한 핸들러를 재사용할 수 있다는 장점이 있음.

## 2. 설치
```bash
npm i msw --save-dev
```

## 3. 공통: 요청 핸들러 정의 (Handlers)
REST API나 GraphQL 요청을 가로채고 응답을 정의하는 곳. 이 핸들러들은 브라우저와 테스트 환경에서 **공유됨**.

```typescript
// src/mocks/handlers.ts
import { http, HttpResponse } from 'msw'
 
export const handlers = [
  // GET 요청 가로채기
  http.get('https://api.example.com/user', () => {
    return HttpResponse.json({
      id: 'abc-123',
      firstName: 'John',
      lastName: 'Maverick',
    })
  }),
]
```

## 4. 환경별 설정

### A. 테스트 환경 (Node.js / Vitest)

**1. 서버 설정 파일 생성**
`setupServer`를 사용하여 요청을 가로채는 노드 서버 인스턴스 생성.   

```typescript
// src/mocks/node.ts
import { setupServer } from 'msw/node' // 'msw/node' 임을 주의
import { handlers } from './handlers'
 
export const server = setupServer(...handlers)
```

**2. 테스트 설정 파일에 통합 (vitest.setup.ts)**
테스트 생명주기에 맞춰 서버를 켜고 끄는 로직 추가.
```typescript
// vitest.setup.ts
import { beforeAll, afterEach, afterAll } from 'vitest'
import { server } from './mocks/node.js'
 
// 테스트 시작 전 서버 가동
beforeAll(() => server.listen())

// 각 테스트 종료 후 핸들러 리셋 (테스트 간 간섭 방지)
afterEach(() => server.resetHandlers())

// 모든 테스트 종료 후 서버 종료
afterAll(() => server.close())
```

### B. 브라우저 환경 (Development)

브라우저에서는 **Service Worker**를 통해 네트워크 요청을 가로챔.   

**1. 워커 스크립트 생성 (최초 1회)**
MSW가 제공하는 기본 서비스 워커 파일을 public 폴더로 복사.   

```bash
npx msw init <PUBLIC_DIR> --save
# 예: npx msw init ./public --save
```
> **Tip:** 생성된 `mockServiceWorker.js` 파일은 Git에 커밋하는 것을 권장.   
> **확인:** 브라우저에서 `http://localhost:3000/mockServiceWorker.js` 접속 시 스크립트 내용이 보이는지 확인.   

**2. 워커 설정 파일 생성**
`setupWorker`를 사용하여 브라우저용 워커 인스턴스 생성. (Node 설정과 다름)   

```typescript
// src/mocks/browser.ts
import { setupWorker } from 'msw/browser' // 'msw/browser' 임을 주의
import { handlers } from './handlers'
 
export const worker = setupWorker(...handlers)
```

**3. 앱 진입점에서 조건부 실행**
개발 환경(`development`)일 때만 모킹이 동작하도록 설정. 서비스 워커 등록이 비동기이므로 `await` 후 렌더링해야 함.   

```typescript
// src/main.tsx (또는 index.jsx)
import React from 'react'
import ReactDOM from 'react-dom/client'
import { App } from './App'
 
async function enableMocking() {
  // 프로덕션에서는 모킹하지 않음
  if (process.env.NODE_ENV !== 'development') {
    return
  }
 
  const { worker } = await import('./mocks/browser')
 
  // 워커 시작 (서비스 워커 등록 완료 대기)
  return worker.start()
}
 
enableMocking().then(() => {
  ReactDOM.createRoot(document.getElementById('root')!).render(
    <React.StrictMode>
      <App />
    </React.StrictMode>
  )
})
```

정말 완벽한 정리입니다! 💯
**문제 상황(Problem) -> 원인 분석(Analysis) -> 해결책(Solution)**의 흐름이 아주 논리적이고 깔끔합니다.

작성하신 내용을 Wiki나 개발 문서에 그대로 올릴 수 있도록, **가독성(Formatting)**만 살짝 다듬어 드릴게요. 이대로 복사해서 기록해두시면 나중에 다른 팀원들이 봤을 때도 바로 이해할 수 있을 겁니다.

---
# 고려사항
## [MSW] Unhandled Request Strategy 설정
### 1. 문제 상황
`worker.start()` 옵션을 `onUnhandledRequest: 'error'`로 설정할 경우, 핸들러에 정의되지 않은 요청을 모두 에러로 처리함.
이로 인해 브라우저가 기본적으로 요청하는 **정적 리소스(favicon, css, js 등)**까지 차단되어 앱 실행에 문제가 발생함.

> **Error Log:**
> `[MSW] Error: intercepted a request without a matching request handler: GET /quiz/src/assets/favicon.ico`

### 2. 타입 분석 (Analysis)
MSW의 `UnhandledRequestStrategy` 타입을 확인한 결과, 단순 문자열 옵션 외에 **콜백 함수**를 지원함을 확인.

```typescript
type UnhandledRequestStrategy = 'bypass' | 'warn' | 'error' | UnhandledRequestCallback;
type UnhandledRequestCallback = (request: Request, print: UnhandledRequestPrint) => void;
```

### 3. 해결 방안 (Solution)
모든 요청을 차단하는 대신, **Callback 함수**를 사용하여 **API 요청(`/api`)인 경우에만 에러 로그를 출력**하도록 함.

**적용 코드 (`src/main.tsx`):**
```typescript
return worker.start({
    onUnhandledRequest(request, print) {
        // 1. 요청 URL에 '/api'가 포함된 경우 (백엔드 요청)
        if (request.url.includes('/api')) {
            print.error(); // 콘솔에 빨간색 에러 로그 출력 (놓친 API 확인용)
            return;
        }

        // 2. 그 외 정적 리소스 요청은 통과 (bypass)
        return;
    },
});
```

---


## 5. 참고 자료
- [MSW 공식 문서 - Quick Start](https://mswjs.io/docs/quick-start)