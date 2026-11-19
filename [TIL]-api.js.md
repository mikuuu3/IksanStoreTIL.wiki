## [TIL] api.js — `requestJson`과 `ApiError`로 API 요청과 오류를 한곳에서 처리하기

### 결론
- **한 줄 요약:** `api.js`의 `requestJson`은 모든 화면이 BE API를 부를 때 쓰는 공통 함수로, 쿠키 전송·JSON 변환·오류 처리를 한곳에서 한다. 실패하면 `ApiError`에 `status`, `code`, `data`를 담아 던진다.
- **오늘 새로 이해한 핵심**
  1. `fetch`는 404·500 같은 HTTP 오류에서 예외를 던지지 않는다. 예외는 응답 자체를 못 받았을 때만 나므로 `response.ok`로 직접 확인해야 한다.
  2. 실패를 **네트워크 오류 / JSON 아님 / HTTP 오류** 세 갈래로 나눠 `ApiError`로 던지기 때문에, 화면 코드는 `error.code`만 보고 실패 이유를 구분할 수 있다.
  3. `credentials: 'include'`로 세션 쿠키를 함께 보내야 BE가 로그인한 사용자를 알아볼 수 있다.

### 학습 대상
- 파일: `public/js/api.js` (`ApiError` 1-10줄, `requestJson` 87-155줄)
- 연관 파일
  - `public/*.html`: `api.js`를 `defer` 없이 가장 먼저 불러온다. (예: `order.html` 174줄) 다른 스크립트가 `requestJson`을 써야 하기 때문이다.
  - `public/js/login.js`, `order.js`, `admin-sanctions.js` 등: `requestJson`을 호출하고 `error.code`로 분기하는 화면들
- 호출 API: 특정 API를 직접 호출하지 않는 공통 함수. 넘겨받은 `path`로 `fetch`한다.
  - 예: `login.js` → `POST /api/auth/login` (body: `email`, `password`)

### 동작 흐름
1. **요청 준비**
   - 옵션에서 `body`, `headers`, `silent401`을 꺼내고, 나머지는 `fetch` 옵션으로 그대로 넘긴다.
   - `credentials: 'include'`로 세션 쿠키를 함께 보낸다.
   - `body`가 있으면 `Content-Type: application/json`을 붙이고 `JSON.stringify`로 문자열로 바꾼다.
2. **API 요청**
   - `fetch(path, config)`를 실행한다.
   - 서버에 닿지 못하면 `NETWORK_ERROR`를 던진다. (`status` 0)
3. **응답 읽기**
   - `response.json()`으로 본문을 객체로 바꾼다.
   - JSON이 아니면 `INVALID_JSON_RESPONSE`를 던진다.
4. **성공/실패 처리**
   - 2xx(`response.ok`): JSON 전체(`{ code, message, data }`)를 반환한다.
   - 일반 401: 토스트를 띄우고 로그인 화면으로 이동한다. (11/12에 자세히)
   - 그 밖의 4xx·5xx: BE가 보낸 `message`, `code`, `data`를 담은 `ApiError`를 던진다.

### 핵심 코드 분석

- **포인트 1: `ApiError`, 실패 정보를 담는 공통 오류 객체**
  ```js
  class ApiError extends Error {
    constructor(message, { status = 0, code = 'REQUEST_FAILED', data = null } = {}) {
      super(message);
      this.name = 'ApiError';
      this.status = status;
      this.code = code;
      this.data = data;
    }
  }
  ```
  - `extends Error`로 상속해서 `throw`/`catch`, `message`, `stack`을 그대로 쓸 수 있다.
  - 상속한 클래스에서는 `this`를 쓰기 전에 **`super(message)`를 먼저 호출**해야 한다. 순서를 바꾸면 `ReferenceError`가 난다.
  - `this.name = 'ApiError'`로 바꿔 두면 콘솔에 `ApiError: ...`로 찍혀서 API 오류인지 바로 알 수 있다.
  - 두 번째 인자는 구조 분해 + 기본값 + `= {}`이다. BE가 `code`를 안 보내면 `undefined`가 되어 기본값 `'REQUEST_FAILED'`가 들어간다. `status`의 기본값 `0`은 "응답을 아예 받지 못함"이라는 뜻이다.

- **포인트 2: 옵션 정리와 `fetch` 설정 만들기**
  ```js
  const { body, headers = {}, silent401 = false, ...requestOptions } = options;
  const config = {
    credentials: 'include',
    ...requestOptions,
    headers: {
      ...(body !== undefined ? { 'Content-Type': 'application/json' } : {}),
      ...headers
    }
  };
  if (body !== undefined) {
    config.body = JSON.stringify(body);
  }
  ```
  - **구조 분해와 나머지 속성(`...requestOptions`)**
    - 구조 분해로 `options` 객체에서 `body`, `headers`, `silent401`만 골라 변수로 꺼내고, **꺼내지 않은 나머지 속성은 `...requestOptions`라는 새 객체에 모은다.**
    - 예: `{ method: 'POST', body: {...}, cache: 'no-store' }` → `body`만 따로 빠지고 `requestOptions`는 `{ method: 'POST', cache: 'no-store' }`가 된다.
    - 세 가지를 따로 꺼내는 이유: `body`는 문자열로 바꿔야 하고, `headers`는 기본 헤더와 합쳐야 하고, `silent401`은 `fetch` 옵션이 아니라서 `fetch`에 넘기면 안 된다. 나머지(`method` 등)는 손댈 필요가 없으니 그대로 넘긴다.
  - **`credentials: 'include'`와 세션 쿠키**
    - 이 프로젝트는 로그인 상태를 **세션 쿠키**로 유지한다. 로그인에 성공하면 BE가 응답의 `Set-Cookie` 헤더로 세션 ID를 내려주고, 브라우저가 저장한다.
    - 이후 요청에 이 쿠키가 실려야 BE가 세션 ID로 "누가 보낸 요청인지" 알 수 있다. 쿠키가 빠지면 로그인했어도 BE는 비로그인 요청으로 보고 401을 돌려준다.
    - `credentials`는 `fetch`가 쿠키를 보낼지 정하는 옵션이다. 기본값 `'same-origin'`은 같은 출처에만 쿠키를 보내고, `'include'`는 다른 출처까지 항상 보낸다. FE 서버가 `/api`를 프록시해서 지금은 같은 출처지만, `'include'`로 명시해서 쿠키가 확실히 실리게 했다.
  - **객체 전개 순서**: 객체 전개(`...`)는 **뒤에 오는 값이 앞의 값을 덮어쓴다.** 그래서 호출하는 쪽이 넘긴 옵션과 헤더가 기본값보다 우선한다.
  - `...(조건 ? {...} : {})`는 조건이 맞을 때만 속성을 넣는 패턴이다. `body`가 있을 때만 `Content-Type`이 들어간다.
  - `if (body)`가 아니라 `body !== undefined`로 검사한다. `0`, `false`, `''`도 본문으로 보낼 수 있게 하기 위해서다.

- **포인트 3: 실패를 세 갈래로 나눠서 던지기**
  ```js
  try {
    response = await fetch(path, config);
  } catch (error) {
    throw new ApiError('네트워크 연결을 확인해주세요.', { code: 'NETWORK_ERROR' });
  }

  try {
    result = await response.json();
  } catch (error) {
    throw new ApiError('서버 응답을 처리할 수 없습니다.', {
      status: response.status, code: 'INVALID_JSON_RESPONSE'
    });
  }

  if (!response.ok) {
    // (401 공통 처리 생략)
    throw new ApiError(result.message || 'API 요청에 실패했습니다.', {
      status: response.status, code: result.code, data: result.data
    });
  }
  return result;
  ```
  - `fetch`가 예외를 던지는 건 응답 자체를 못 받았을 때(인터넷 끊김, 서버 꺼짐 등)뿐이다. 그래서 첫 번째 `catch`는 **네트워크 오류**로 본다.
  - 응답은 왔지만 본문이 JSON이 아니면(예: 서버 앞단의 HTML 오류 페이지) 두 번째 `catch`로 간다.
  - `response.ok`는 상태 코드가 200~299일 때만 `true`다. **`fetch`는 404·500 응답도 "응답을 받았으니 성공"으로 끝내기 때문에**, 여기서 직접 확인하고 BE가 보낸 정보를 그대로 담아 던진다.
  - 성공하면 `result.data`가 아니라 **JSON 전체**를 반환한다. 화면에서 `result.code`(예: `'LOGIN_SUCCESS'`)도 확인해야 하기 때문이다.

### 새로 알게 된 점
- `fetch`는 HTTP 오류(4xx·5xx)에서 reject되지 않는다 → `response.ok`나 `response.status`를 직접 확인해야 한다.
- `response.json()`도 Promise를 반환하고, 본문이 JSON이 아니면 실패한다.
- 세션 로그인은 쿠키로 유지되며, `fetch`의 `credentials` 옵션이 쿠키를 보낼지 정한다. (`'same-origin'` 기본값, `'include'`는 항상 전송)
- `class extends Error`로 사용자 정의 오류를 만들 수 있고, 생성자에서는 `this`보다 `super()`를 먼저 호출해야 한다.
- 객체 구조 분해의 나머지 속성(`const { a, ...rest } = obj`)으로 필요한 값만 빼고 나머지를 새 객체로 모을 수 있다. 함수 매개변수에서 쓰면 나머지 매개변수(`function f(...args)`)라고 부른다.
- 객체 전개는 뒤에 오는 값이 앞을 덮어쓰고, `...(조건 ? 객체 : {})`로 조건부 속성을 넣을 수 있다.

### 스스로 질문해보기

**Q. 화면 코드에서 `error.code`로 분기하면 `error.message`로 분기할 때보다 뭐가 좋을까?**

A. `message`는 **사람에게 보여 주는 문구**이고, `code`는 **FE와 BE가 약속한 고정된 식별값**이기 때문이다.

1. **문구가 바뀌어도 분기가 깨지지 않는다.** BE가 "이미 존재하는 카테고리입니다"를 "이미 등록된 카테고리예요"로 다듬기만 해도 `message`로 비교하던 코드는 조용히 동작하지 않게 된다. `code`는 `'CATEGORY_ALREADY_EXISTS'`처럼 문구와 상관없이 그대로다.
2. **문구가 없거나 달라질 수 있는 경우에도 안전하다.** `requestJson`은 BE가 `message`를 안 보내면 `'API 요청에 실패했습니다.'`로 대체한다. 반대로 `code`는 BE가 안 보내면 `'REQUEST_FAILED'`, 네트워크 오류면 FE가 붙인 `'NETWORK_ERROR'`처럼 항상 정해진 값이 들어간다.
3. **화면마다 원하는 문구로 안내할 수 있다.** 같은 오류라도 `code`를 기준으로 화면에 맞는 문구를 직접 고를 수 있다.
   ```js
   // admin-products.js 313줄
   errEl.textContent = err.code === 'CATEGORY_ALREADY_EXISTS'
     ? '이미 존재하는 카테고리명입니다.'
     : (err.message || '저장에 실패했습니다.');
   ```
4. **실패 종류에 따라 동작 자체를 다르게 할 수 있다.** `order.js`는 `IDEMPOTENCY_KEY_REUSED`(397줄), `PRODUCT_PRICE_CHANGED`(406줄), `NETWORK_ERROR`(420줄)를 구분해서 각각 다른 처리를 한다. 긴 한국어 문장을 비교하는 것보다 짧은 코드 값을 비교하는 게 읽기도 쉽고 오타도 덜 난다.

정리하면, **분기는 `code`로 하고, 화면에 보여 줄 때는 `message`(또는 화면에서 정한 문구)를 쓰는 것**이 역할을 나누는 방법이다.