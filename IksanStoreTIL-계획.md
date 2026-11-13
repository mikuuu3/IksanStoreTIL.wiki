# iksan-store TIL 공부 계획 (11/9 ~ 11/25)

11/9(월)부터 11/25(수)까지 일요일 이틀(11/15, 11/22)을 빼면 **공부하는 날은 15일**이에요. 실제 코드를 다시 확인해서 계층별로 볼 함수와 위치까지 넣었어요.

## 전체 일정

| 주차 | 날짜 | 계층 | 주제 |
| --- | --- | --- | --- |
| 1주차 | 11/9 (월) | 1. 서버 | 전체 구조, API 프록시 |
| | 11/10 (화) | 1. 서버 | 페이지 라우터, 308 리다이렉트 |
| | 11/11 (수) | 2. 공통 API | `requestJson`, `ApiError` |
| | 11/12 (목) | 2. 공통 API | 401 처리, 로그인 이동, 캐시 |
| | 11/13 (금) | 3. 공통 UI | 스크립트 로딩 순서, `header:ready` |
| | 11/14 (토) | 3. 공통 UI | 검색, 커스텀 이벤트, 1주차 복습 |
| 2주차 | 11/16 (월) | 4. 사용자 흐름 | 상품 상세 (`product.js`) |
| | 11/17 (화) | 4. 사용자 흐름 | 찜, 장바구니 |
| | 11/18 (수) | 4. 사용자 흐름 | 주문서와 뒤로가기 (History API) |
| | 11/19 (목) | 4. 사용자 흐름 | 결제 재시도와 주문 완료 |
| | 11/20 (금) | 5. 비동기 | `accountGuard`: 세대, 요청 합치기 |
| | 11/21 (토) | 5. 비동기 | 탭 복귀 이벤트, 화면 정리, 2주차 복습 |
| 3주차 | 11/23 (월) | 6. 테스트 | `node:test`, `vm`, 가짜 DOM |
| | 11/24 (화) | 7. 배포 | Docker, Actions, `deploy.sh` |
| | 11/25 (수) | 8. 협업과 회고 | 전체 회고 TIL |

하루에 TIL 1편을 목표로 하되, 토요일은 그 주 내용을 다시 보는 날로 비워 두는 걸 추천해요.

---

## 1. 서버 계층 (11/9 ~ 11/10)

**목표:** 브라우저 요청이 FE 서버에 들어와서 어디로 가는지 설명할 수 있기

### 11/9 (월): 전체 구조와 API 프록시
- 볼 파일
  - `README.md`의 폴더 구조
  - 저장소 루트의 `app.js` 전체 (27줄, `public/js/`가 아니라 `package.json`과 같은 위치)
  - `docs/FE/TROUBLESHOOTING.md` 1·2번, `docs/FE/DEVLOG.md` 07-21
- 핵심 개념
  - Express 미들웨어와 `app.use`
  - 리버스 프록시
  - `http-proxy-middleware`의 `pathFilter`, `changeOrigin`
  - 같은 출처(Same-Origin)와 CORS
- 스스로 답해 볼 질문
  - 브라우저는 `/api/products`를 FE(8080)에 요청했는데, 응답은 어떻게 BE(3000)에서 오는 걸까?
  - 프록시를 쓰면 왜 CORS 설정이 필요 없을까?
  - `createApp()`을 함수로 감싸고 `require.main === module`로 실행을 나눈 이유는? (힌트: 테스트)
- TIL 후보
  - "프록시로 FE와 BE를 같은 출처처럼 쓰기"

### 11/10 (화): 페이지 라우터와 클린 URL
- 볼 파일
  - `server/page-router.js` 전체
  - `docs/CLEAN_PAGE_URLS.md`
  - `tests/page-urls.test.cjs`
- 핵심 개념
  - 301과 308의 차이 (308은 HTTP 메서드를 유지함)
  - `express.static`의 `extensions: ['html']` 옵션
  - 경로 탐색 공격(`..`) 막기
  - `decodeURIComponent`가 실패하는 경우
- 스스로 답해 볼 질문
  - `/product.html?id=76`을 요청하면 어떤 순서로 처리돼서 `/product?id=76`이 될까?
  - `segments.some(s => s === '..')` 검사가 없으면 무슨 일이 생길까?
  - 미들웨어 순서를 바꿔서 프록시보다 라우터가 먼저 오면 어떻게 될까?
- TIL 후보
  - "301과 308 리다이렉트의 차이"
  - "`express.static`의 `extensions` 옵션으로 확장자 없는 주소 만들기"

---

## 2. 공통 API 계층 (11/11 ~ 11/12)

**목표:** 모든 화면이 fetch를 직접 쓰지 않고 `requestJson`을 거치는 이유 이해하기

### 11/11 (수): `requestJson`과 `ApiError`
- 볼 파일: `public/js/api.js`
  - `ApiError` 클래스 (1~10줄)
  - `requestJson` (87~155줄)
- 핵심 개념
  - `fetch`가 4xx·5xx에서는 예외를 던지지 않는다는 점 (`response.ok`)
  - `credentials: 'include'`와 세션 쿠키
  - `class extends Error`로 사용자 정의 오류 만들기
  - 구조 분해와 나머지 매개변수(`...requestOptions`)
- 오류는 세 갈래로 나눠 봐요
  1. 서버에 닿지 못함 → `NETWORK_ERROR`
  2. 응답이 JSON이 아님 → `INVALID_JSON_RESPONSE`
  3. HTTP 오류 → 서버가 준 `code`를 그대로 전달
- 스스로 답해 볼 질문
  - 화면 코드에서 `error.code`로 분기하면 `error.message`로 분기할 때보다 뭐가 좋을까?
- TIL 후보
  - "fetch는 404에서도 성공한다: fetch 래퍼를 만드는 이유"

### 11/12 (목): 401 처리, 로그인 이동, 캐시
- 볼 파일
  - `api.js`: `navigateToLogin`(58줄), capture 단계 클릭 위임(68-85줄), 401 분기(131-142줄), `fetchListWithCache`(158줄)
  - `public/js/cache.js`, `public/js/skeleton.js`
  - 관련 커밋: `5d6c3d1` (비밀번호 오류 시 강제 로그아웃되던 문제)
- 핵심 개념
  - `location.replace`와 `location.href`의 차이 (방문 기록에 남는지)
  - 이벤트 capture 단계와 bubble 단계 (`addEventListener`의 세 번째 인자 `true`)
  - `sessionStorage`와 `localStorage`의 차이
  - TTL 캐시
- 스스로 답해 볼 질문
  - 로그인 실패나 비밀번호 확인 실패의 401은 왜 전역 리다이렉트에서 빼야 했을까?
  - `silent401` 옵션은 어떤 호출에 필요할까?
  - 401 응답일 때 빈 배열을 캐시하지 않는 이유는? (`fetchListWithCache` 주석 참고)
- TIL 후보
  - "로그인 페이지로 갈 때 `replace`를 써야 하는 이유"
  - "모든 401이 로그아웃은 아니다"

---

## 3. 공통 UI 계층 (11/13 ~ 11/14)

**목표:** 프레임워크 없이 공통 헤더와 네비게이션을 "컴포넌트처럼" 만든 방법 이해하기

`component.js`는 2,336줄이라 전부 읽지 말고 아래 범위만 보세요.

### 11/13 (금): 스크립트 로딩 순서와 동적 DOM
- 볼 파일
  - `public/order.html` 174~176줄 (`api.js`는 일반 script, 나머지는 `defer`)
  - `component.js`: `getSubHeaderHTML`(835줄), `header:ready` 발행(861줄), `getBottomNavHTML`(870줄), `bindHeaderBackButton`(563줄)
  - `TROUBLESHOOTING.md` 3·4번, `DEVLOG.md` 07-22
- 핵심 개념
  - 일반 `<script>`, `defer`, `async`의 실행 시점
  - `DOMContentLoaded`가 발생하는 시점
  - `new Event` / `CustomEvent` 발행과 구독
  - 이벤트 위임(`e.target.closest(...)`)
- 스스로 답해 볼 질문
  - 왜 `api.js`만 `defer`가 없을까? (다른 파일들이 `requestJson`을 쓰기 때문)
  - 동적으로 넣은 버튼에 이벤트를 연결하는 방법 두 가지는? (나중에 연결하기 / 위임)
- TIL 후보
  - "`defer` 스크립트와 `DOMContentLoaded`의 실행 순서"
  - "이벤트 위임은 왜 나중에 생긴 요소에도 동작할까"

### 11/14 (토): 검색, 커스텀 이벤트, 1주차 복습
- 볼 파일
  - `component.js`: 최근 검색어(450-493줄), 인기 검색어 `loadPopularKeywords`(505줄), `checkGlobalAuthStatus`와 `auth:updated`(906-945줄), `popstate`(1177줄)
  - 관련 커밋: `97ff34d` (인기 검색어가 동시 호출에서 중복으로 나가던 문제)
- 핵심 개념
  - `localStorage`에 배열 저장하기 (`JSON.stringify`, 중복 제거, 개수 제한)
  - 페이지끼리 결합도를 낮추는 커스텀 이벤트 (`home.js`가 `auth:updated`를 구독)
- 복습: 1주차 TIL 4~5편을 다시 읽고, 틀린 내용이나 빠진 연결 고리를 보완해요.

---

## 4. 핵심 사용자 흐름 (11/16 ~ 11/19)

**목표:** "상품 보기 → 담기 → 주문 → 완료 → 선물함"을 코드로 따라갈 수 있기

### 11/16 (월): 상품 상세
- 볼 파일: `public/js/product.js`
  - `loadProductDetail`(309줄)와 `fetchProductDetailWithCache`(294줄)
  - `renderProduct`(7줄)
  - 바텀시트 `initBottomSheet`(143줄)
  - 리뷰 페이지네이션 `loadProductReviews`(469줄, `append` 옵션)
- 핵심 개념
  - `URLSearchParams`로 쿼리 읽기
  - XSS를 막기 위한 이스케이프 (`textContent`와 `innerHTML`의 차이)
  - 스켈레톤 UI와 `createSkeletonGuard`
- TIL 후보
  - "`innerHTML`에 서버 데이터를 넣을 때 조심할 점"

### 11/17 (화): 찜과 장바구니
- 볼 파일
  - `component.js`: `ensureWishlistLoaded`(1395줄), `performWishlistToggle`(1452줄), `ensureCartLoaded`(1614줄), `getCartTotalQuantity`(1650줄)
  - `public/js/cart.js`, `docs/CART_SAMPLE.md`
- 핵심 개념
  - 같은 상품을 연속으로 눌러도 요청이 한 번만 나가게 막기
  - 조회 중에 토글하면 생기는 레이스 컨디션 (주석 1466~1467줄)
  - 응답을 받은 뒤 다시 조회하지 않고 캐시만 고치기
- 스스로 답해 볼 질문
  - `performWishlistToggle`은 왜 `ensureWishlistLoaded()`가 끝나길 기다린 다음에 판단할까?
- TIL 후보
  - "늦게 도착한 조회 응답이 내 클릭 결과를 덮어쓰는 문제"

### 11/18 (수): 주문서와 뒤로가기
- 볼 파일
  - `public/js/order.js` 1~230줄: `orderEntryFlow`, `markOrderEntryCompleted`, `leaveCompletedOrderEntry`, `pushState` 방지 기록(186~201줄)
  - 관련 커밋: `98e9b95`, `a4b4742`, `e859e89` (주문 완료 뒤 뒤로가기 문제)
- 핵심 개념
  - `history.pushState`, `history.replaceState`, `history.state`
  - `popstate` 이벤트
  - bfcache와 `pageshow`의 `event.persisted`
- 스스로 답해 볼 질문
  - 결제가 끝난 주문서로 뒤로가기했을 때 왜 다시 보이면 안 될까?
  - `history.go(-2)`를 쓰는 조건은 무엇일까?
- TIL 후보
  - "bfcache: 뒤로가기는 페이지를 새로 불러오지 않는다"
  - "`pushState`와 `replaceState`의 차이"

> 오늘 범위가 가장 어려워요. 하루에 다 이해되지 않아도 괜찮으니 "더 알아볼 것"에 남겨 두고 토요일 복습 때 다시 봐요.

### 11/19 (목): 결제 재시도와 주문 완료
- 볼 파일
  - `order.js`: `pendingOrderKey`(233줄), `submitPendingOrder`(280줄, `Idempotency-Key` 헤더 299줄), `handleOrderSubmitError`(395줄)
  - `public/js/complete.js`
  - `docs/ORDER_COMPLETE_SUMMARY_QA.md`, `docs/ORDER_COMPLETE_VALIDITY_QA.md`
  - `tests/order-recovery.test.cjs`
- 핵심 개념
  - 멱등성(Idempotency)과 `Idempotency-Key`
  - 네트워크가 끊겼을 때 결제를 두 번 하지 않게 만들기
- 스스로 답해 볼 질문
  - 결제 요청을 보냈는데 응답이 오지 않았다. 이 상태에서 다시 누르면 어떻게 돼야 할까?
- TIL 후보
  - "멱등성 키로 중복 결제 막기"

---

## 5. 비동기 레이스 컨디션 (11/20 ~ 11/21)

**목표:** "다른 탭에서 계정을 바꿨을 때 이전 계정의 화면이 남지 않는 이유" 설명하기

이 프로젝트에서 가장 깊게 다룬 주제예요. 2주차에 본 찜과 주문 코드가 이 위에서 동작해요.

### 11/20 (금): `accountGuard`
- 볼 파일
  - `component.js` 8~55줄 (`window.accountGuard`)
  - `docs/ACCOUNT_SWITCH_QA.md`의 "처리 방식" 1~8번
- 핵심 개념
  - **세대(generation) 번호**: 계정이 바뀔 때마다 숫자를 올려서, 요청을 보낼 때 받은 번호와 다르면 응답을 버려요.
  - **요청 합치기**: 이미 진행 중인 `pending` Promise가 있으면 새로 요청하지 않고 그걸 돌려줘요.
  - `snapshot()`, `isCurrent(token)`, `ensureAction(token)`
  - `finally { if (pending === promise) pending = null; }`가 필요한 이유
- 스스로 답해 볼 질문
  - 로그인 여부(true/false)가 아니라 `userId`로 비교하는 이유는? (A에서 B로 바뀌어도 둘 다 "로그인 상태"라서)
  - 인증 확인이 503으로 실패했을 때 로그아웃으로 처리하지 않는 이유는?
- TIL 후보
  - "세대 번호로 오래된 비동기 응답 버리기"
  - "동시에 나간 같은 요청을 Promise 하나로 합치기"

### 11/21 (토): 탭 복귀 이벤트, 화면 정리, 2주차 복습
- 볼 파일
  - `component.js`: `registerAccountView`(58~83줄), 탭 복귀 처리(93~113줄)
  - `giftbox.js` 276줄, `complete.js` 64줄 (실제로 쓰는 쪽)
  - 관련 커밋: `a854c53`, `16d51ae` (교환권 취소), `844875d` (문의)
- 핵심 개념
  - `focus`, `visibilitychange`, `pageshow`, `storage` 이벤트가 각각 언제 발생하는지
  - 여러 이벤트가 한꺼번에 발생해도 한 번만 처리하기 (`scheduled` 플래그와 `setTimeout(0)`)
  - `storage` 이벤트는 **다른 탭**에서만 발생한다는 점
- 복습: 2주차 TIL을 다시 보면서, 찜과 주문 코드에 나온 `isCurrent(owner)` 검사를 이제 설명할 수 있는지 확인해요.

---

## 6. 테스트 (11/23)

**목표:** 브라우저 없이 화면 코드를 테스트한 방법 이해하기

- 볼 파일
  - `package.json`의 `test` 스크립트
  - `tests/cart-guard.test.cjs` (가장 짧고 구조가 잘 보여요)
  - 여유가 있으면 `tests/account-switch.test.cjs`
- 핵심 개념
  - `node:test`, `node:assert/strict`
  - `vm.createContext` / `vm.runInContext`: 가짜 `window`·`document`를 만들고 그 안에서 실제 `component.js`를 실행하는 방식
  - 테스트 대역(가짜 fetch, 가짜 `setTimeout`)
  - `.cjs` 확장자의 의미
- 직접 해 보기
  - `npm test`를 실행해서 결과를 보고, 테스트 하나를 일부러 깨뜨려서 실패 메시지를 확인해 보세요.
- TIL 후보
  - "Node `vm` 모듈로 브라우저 스크립트 테스트하기"

---

## 7. 배포 (11/24)

**목표:** `main`에 병합한 코드가 서버에 반영되기까지의 과정 설명하기

- 볼 파일
  - `Dockerfile`, `docker-compose.yml`
  - `.github/workflows/deploy.yml`, `deploy.sh`
- 핵심 개념
  - Docker 이미지와 컨테이너, 레이어 캐시 (`package*.json`을 먼저 복사하는 이유)
  - `npm install --omit=dev`
  - 포트 매핑 `"3000:3000"`, 환경 변수 `BE_URL`
  - `healthcheck`, `restart: unless-stopped`
  - GitHub Actions의 `needs`와 `secrets`
  - Tailscale로 SSH 접속하기
  - `set -e`
- 스스로 답해 볼 질문
  - 로컬 기본 포트는 8080인데 컨테이너는 왜 3000일까? (`app.js`의 `process.env.PORT`와 Dockerfile의 `ENV PORT=3000`을 같이 보세요)
- TIL 후보
  - "`main` 병합부터 배포까지: Docker와 GitHub Actions 흐름"

---

## 8. 협업과 전체 회고 (11/25)

- 볼 자료
  - `README.md`의 팀 구성과 협업 흐름
  - GitHub Wiki
  - `git log --merges`로 본 PR 흐름
- 정리할 내용
  - 하나였던 저장소를 FE와 BE로 나눈 이유
  - `feature` → `develop` → `main` 흐름
  - 서로 PR을 리뷰한 경험
- 마무리: 지금까지 쓴 TIL 14편을 계층별로 묶고, 각 계층에서 가장 크게 배운 점을 한 줄씩 뽑아 **전체 회고 TIL**을 써요.

---

## 일정에서 뺀 것

관리자 화면(`admin-*.js`), `review.js`, `mypage.js`, `profile.js`는 지금까지 본 패턴(`requestJson`, `accountGuard`, 커스텀 이벤트)을 반복하는 코드라서 뺐어요. 공부가 일정보다 빨리 끝나면 토요일에 하나씩 골라서 "배운 패턴이 여기서는 어떻게 쓰였나"를 확인해 보세요.

## 매일 공부하는 방법

1. **문서 먼저** (10분): 해당 날짜의 `docs/` 문서나 커밋 메시지로 "어떤 문제가 있었는지"를 먼저 봐요.
2. **코드 읽기** (30~40분): 적어 둔 함수만 읽어요. 모르는 API는 MDN에서 찾아봐요.
3. **질문에 답하기** (10분): 위의 "스스로 답해 볼 질문"을 말로 설명해 봐요.
4. **TIL 쓰기** (15분): 아래 기본 틀로 한 편 써요.

코드가 바뀐 이유가 궁금할 때는 해당 줄의 커밋을 바로 찾아볼 수 있어요.

```bash
git log -L 8,55:public/js/component.js --oneline
```

---

## [TIL] 파일명 — 한 줄 주제

### 결론
- 이 파일이 하는 일을 한 줄로 요약
- 오늘 새로 이해한 핵심 1~3개

### 학습 대상
- 파일: public/js/파일명.js
- 연관 파일: (HTML, CSS, 공통 JS 등)
- 호출 API: (메서드 + 경로)

### 동작 흐름
1. 페이지 로드 시 하는 일
2. 입력값 검증
3. API 요청
4. 성공/실패 처리

### 핵심 코드 분석
- 포인트 1: 무엇을 하는 코드인지
  ```js
  // 해당 부분 발췌
  ```
  - 왜 이렇게 작성했는지 / 동작 원리

- 포인트 2: 무엇을 하는 코드인지
  ```js
  // 해당 부분 발췌
  ```
  - 왜 이렇게 작성했는지 / 동작 원리

### 새로 알게 된 점
- 개념, API, 브라우저 동작 등 일반화할 수 있는 지식

### 스스로 질문해보기
- TIL 공부 계획에 작성해놓은 `스스로 답해 볼 질문`에 대한 답변 작성