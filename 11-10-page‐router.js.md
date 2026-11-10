# [TIL] page-router.js — `.html` 주소를 클린 URL로 정리하고 페이지 파일 응답

## 결론

- **이 파일이 하는 일**: `/product.html?id=76` 같은 이전 주소는 `/product?id=76`으로 308 리다이렉트하고, 확장자 없는 주소는 `public/`의 HTML 파일로 응답함. 위험한 경로는 리다이렉트하지 않고 400/404로 막음
- **오늘 새로 이해한 핵심**
  1. **308 리다이렉트**: 영구 이동이면서 HTTP 메서드와 본문을 그대로 유지함 (301은 POST가 GET으로 바뀔 수 있음)
  2. **`express.static`의 `extensions: ['html']`**: `/product` 요청에 파일이 없으면 `product.html`을 찾아 응답 → 페이지마다 라우트를 등록하지 않아도 됨
  3. **경로는 디코딩한 뒤 검사해야 안전함**: `%2e%2e%2f`는 디코딩하면 `../`가 됨. 디코딩이 실패하는 주소도 있어서 `try/catch`로 400 처리

## 학습 대상

- **파일**: `server/page-router.js`
- **연관 파일**
  - `app.js`: 프록시 다음에 `app.use(createPageRouter(publicDir))`로 등록
  - `docs/CLEAN_PAGE_URLS.md`: 요청 주소별 결과 표, 구현 범위, 배포 후 확인 사항
  - `tests/page-urls.test.cjs`: 리다이렉트·정적 응답·위험 경로·잘못된 인코딩·HEAD/POST·프록시 테스트
  - `public/js/component.js`, `brand.js`, `category.js`, `search.js`: 화면 쪽에서도 확장자 없는 주소 사용
- **호출 API**: 없음. `/api/*`는 앞의 프록시가 처리해서 이 라우터까지 오지 않음

## 동작 흐름

1. **라우터 생성 (서버 시작 시 1번)**
   - `express.Router()` 생성, `publicDir`을 절대 경로(`root`)로 바꿈
   - 미들웨어 2개 등록: ① `.html` 주소 정리 미들웨어 → ② `express.static`
2. **입력값 검증 (요청마다)**
   - `GET`, `HEAD`가 아니면 → 건드리지 않고 `next()`
   - `req.path` 디코딩 → 실패하면 400
   - `//`로 시작, `\`·제어 문자 포함, `.`·`..` 경로 조각 포함 → 404
3. **파일 확인 및 리다이렉트**
   - `.html`로 끝나지 않고 `/index`도 아니면 → `next()` (② `express.static`으로)
   - `public/`에 그 파일이 실제로 있고 dotfile이 아니면 → 확장자를 뗀 주소 + 원래 쿼리로 308 리다이렉트
4. **성공/실패 처리**

| 요청 | 결과 |
| --- | --- |
| `/product.html?id=76` | 308 → `/product?id=76` |
| `/index.html?source=home`, `/index` | 308 → `/?source=home`, `/` |
| `/product?id=76` | 200, `product.html` 응답 (주소 유지) |
| `/`, `/site.css` | 200, `index.html`, `site.css` 응답 |
| `/missing`, `/missing.html`, `/.private.html` | 404 |
| `/%2e%2e%2fsecret.html`, `/%5cevil.html`, `//evil.example/product.html` | 404 (리다이렉트 안 함) |
| `/%E0%A4%A` | 400, 서버는 계속 정상 동작 |
| `POST /product.html` | 리다이렉트 안 함 → 404 |

## 핵심 코드 분석

### 포인트 1: GET/HEAD만 처리하고, 주소를 안전하게 디코딩

```js
router.use(async (req, res, next) => {
  if (!['GET', 'HEAD'].includes(req.method)) return next();
  let pathname;
  try {
    pathname = decodeURIComponent(req.path);
  } catch {
    return res.sendStatus(400);
  }
```

- **동작 원리**
  - 페이지는 조회만 하는 대상 → `GET`(본문 포함)과 `HEAD`(헤더만)만 처리하고 나머지는 다음으로 넘김
  - `req.path`는 쿼리를 뺀 경로이고, 브라우저가 인코딩한 그대로 들어옴 (`/%EB%AF%B8.html`)
  - 디스크 파일 이름은 디코딩된 글자라서 `decodeURIComponent`로 풀어야 비교·검사할 수 있음
  - `%` 뒤가 16진수 2자리가 아니거나 올바른 UTF-8이 아니면 `URIError: URI malformed`가 남
- **왜 이렇게 작성했는지**
  - 잘못된 주소는 클라이언트 잘못이라 400이 맞음
  - 이 미들웨어는 `async` 함수 → 안에서 난 에러는 거부된 Promise가 됨. Express 4는 이걸 잡지 못해서 처리되지 않은 거부(unhandled rejection)가 되고, Node 15+에서는 서버 프로세스가 종료됨
    - `try/catch` 없이 같은 코드를 실행해 보면 `/%E0%A4%A` 요청 한 번에 프로세스가 `URIError`로 종료됨(exit code 1)
    - 테스트 `malformed URI returns 400, server remains healthy`가 400 응답 뒤에도 `/`가 200인지 확인하는 이유

### 포인트 2: 위험한 경로는 리다이렉트하지 않고 404

```js
const segments = pathname.split('/').slice(1);
if (pathname.startsWith('//') || /[\\\x00-\x1f]/.test(pathname) ||
    segments.some(segment => segment === '.' || segment === '..')) {
  return res.sendStatus(404);
}
```

- **동작 원리**
  - `segments`: 경로를 `/`로 나눈 조각 (`/a/b.html` → `['a', 'b.html']`)
  - `//`로 시작: 그대로 `Location`에 넣으면 `//evil.example/...`이 다른 사이트 주소(프로토콜 생략 URL)로 해석됨 → 오픈 리다이렉트
  - `\`: 브라우저는 주소의 `\`를 `/`처럼 처리함 → `/\evil.example`도 다른 사이트로 갈 수 있음
  - `\x00-\x1f` 제어 문자: 줄바꿈 등이 응답 헤더에 섞이는 걸 막음
  - `.`·`..` 조각: `path.join(root, '../secret.html')`이 `public/` 밖을 가리키는 걸 막음
- **왜 이렇게 작성했는지**
  - 반드시 **디코딩한 뒤에** 검사해야 함. `req.path`의 `%2e%2e%2f`는 원래 문자열로는 `..`가 아니라 그냥 통과됨
  - 이 라우터는 사용자 주소로 `Location` 헤더를 만들기 때문에, 이상한 주소를 리다이렉트 대상으로 쓰지 않는 게 목적 (코드 주석: "잘못된 경로를 리다이렉트 대상으로 사용하거나 public 밖에서 탐색하지 않는다")

### 포인트 3: 실제로 있는 `.html` 파일만 클린 URL로 308 리다이렉트

```js
const isHtml = pathname.endsWith('.html');
if (!isHtml && pathname !== '/index') return next();

const file = path.join(root, pathname === '/index' ? 'index.html' : pathname.slice(1));
try {
  if (!(await fs.stat(file)).isFile()) return next();
  if (segments.some(segment => segment.startsWith('.'))) return next();
  const cleanPath = pathname === '/index' || pathname === '/index.html'
    ? '/'
    : pathname.slice(0, -5).split('/').map(encodeURIComponent).join('/');
  const queryAt = req.url.indexOf('?');
  const query = queryAt === -1 ? '' : req.url.slice(queryAt);
  return res.redirect(308, cleanPath + query);
} catch (error) {
  if (error.code === 'ENOENT' || error.code === 'ENOTDIR') return next();
  return next(error);
}
```

- **동작 원리**
  - `fs.stat`으로 파일이 **실제로 있을 때만** 리다이렉트. 없으면(`ENOENT`, `ENOTDIR`) `next()` → 결국 404
  - dotfile(`.private.html`)은 `express.static`처럼 공개하지 않음 → 리다이렉트도 안 함
  - `cleanPath`
    - `pathname.slice(0, -5)`: 끝의 `.html`(5글자) 제거
    - 조각마다 `encodeURIComponent`로 다시 인코딩 → 한글·공백이 있어도 `Location` 헤더가 안전함
    - `/index`, `/index.html`은 `/`로 통일
  - `query`: `req.url`에서 `?` 뒤를 **인코딩된 원문 그대로** 붙임 → `redirect=%2Fproduct%3Fid%3D76`, `keyword=a%26b`가 깨지지 않음
  - `res.redirect`의 기본값은 302 → 308을 직접 지정
- **왜 이렇게 작성했는지**
  - 이전 `.html` 링크를 하나하나 고치지 않아도 서버에서 주소창이 정리됨 (첫 이동 때 요청 1번 추가)
  - 없는 파일까지 리다이렉트하면 `/아무거나.html` → `/아무거나` → 404처럼 쓸데없는 왕복이 생김
  - `/index`를 따로 처리하는 이유: 그냥 두면 `extensions` 옵션 때문에 `/index`와 `/`가 같은 화면인 주소 2개가 됨
  - 쿼리를 그대로 붙여서 상품 ID, 검색어, 로그인 후 돌아갈 주소(`redirect`)가 유지됨

### 포인트 4: 확장자 없는 주소를 HTML 파일로 응답

```js
router.use(express.static(root, { extensions: ['html'] }));
```

- **동작 원리**
  - `express.static(root)`: `root` 안의 파일을 주소 그대로 응답 (`/site.css` → `site.css`, `/` → `index.html`)
  - `extensions: ['html']`: 주소에 맞는 파일이 없으면 `.html`을 붙여 다시 찾음 (`/product` → `product.html`)
  - 응답만 할 뿐 주소를 바꾸지 않음 → 주소창은 `/product?id=76` 그대로
  - dotfile은 기본 설정(`dotfiles: 'ignore'`)으로 무시, `..`로 `root` 밖을 읽는 요청도 자체적으로 막음
- **왜 이렇게 작성했는지**
  - 새 HTML 파일을 `public/`에 넣기만 하면 라우트 등록이나 서버 재시작 없이 바로 `/새페이지`로 열림 (테스트 `new page works without server restart or route registration`)
  - `.html` 정리는 포인트 3이, 확장자 보완은 `express.static`이 맡아서 역할이 나뉨

## 새로 알게 된 점

- **301과 308의 차이**
  - 둘 다 영구 이동. 브라우저·검색 엔진이 새 주소를 기억(캐시)함
  - 301: 브라우저가 POST를 GET으로 바꿔 다시 요청할 수 있음 (옛날 브라우저 관행이라 명세도 이를 허용함) → 본문이 사라질 수 있음
  - 308: 메서드와 본문을 **반드시 그대로** 유지 (POST는 POST로)
  - 임시 이동도 같은 짝이 있음: 302(메서드 바뀔 수 있음) ↔ 307(메서드 유지)
  - 영구 리다이렉트는 브라우저 캐시가 남음 → 나중에 되돌리기 어려우니 확장자 없는 주소를 계속 지원한다는 전제로 써야 함
- **`express.static`의 `extensions` 옵션**
  - 파일을 찾지 못했을 때 붙여 볼 확장자 목록. 배열 순서대로 시도함
  - 정확한 파일이 있으면 그 파일이 먼저 응답됨
  - 리다이렉트가 아니라 내부에서 다른 파일로 응답하는 것 → 주소는 바뀌지 않음
- **경로 탐색 공격(Path Traversal)**
  - `../`로 상위 폴더로 올라가 공개 폴더 밖의 파일을 읽거나 확인하려는 공격
  - 인코딩(`%2e%2e%2f`)으로 숨겨 오는 경우가 많음 → 반드시 디코딩한 뒤에 검사
  - `path.join`은 `..`를 실제로 계산해서 경로를 바꿔버림 → `path.join('/app/public', '../secret.html')` = `/app/secret.html`
  - 방어 방법: `..` 조각 거부, 또는 최종 경로가 `root` 안에 있는지 확인
- **`decodeURIComponent`가 실패하는 경우**
  - `%` 뒤가 16진수 2자리가 아님: `/%`, `/%zz`
  - 올바른 UTF-8 바이트 순서가 아님: `/%E0%A4%A`(잘림), `/%FF`, `/%C0%AF`
  - 실패하면 `URIError: URI malformed`를 던짐 → 사용자 입력을 디코딩할 때는 항상 `try/catch`
- **Express 4와 async 미들웨어**
  - Express 4는 `async` 함수에서 난 에러(거부된 Promise)를 자동으로 잡지 않음
  - 직접 `try/catch`로 처리하거나 `next(error)`로 넘겨야 함 (Express 5부터는 자동으로 잡음)

## 스스로 질문해보기

### 1. `/product.html?id=76`을 요청하면 어떤 순서로 처리돼서 `/product?id=76`이 될까?

1. 프록시: `/api`로 시작하지 않음 → 다음으로
2. 페이지 라우터 ① 주소 정리 미들웨어
   - `GET` → 통과
   - `req.path` = `/product.html` → 디코딩 결과 같음
   - 위험 경로 아님 → 통과
   - `.html`로 끝남 → `public/product.html` 확인 → 파일 있음, dotfile 아님
   - `cleanPath` = `/product`, `query` = `?id=76`
   - `308 Location: /product?id=76` 응답
3. 브라우저가 `GET /product?id=76`을 새로 요청
4. 프록시 통과 → ① 미들웨어: `.html`도 `/index`도 아님 → `next()`
5. ② `express.static`: `product` 파일 없음 → `extensions`로 `product.html` 찾음 → 200 응답
6. 결과: 주소창은 `/product?id=76`, 화면은 `product.html`

### 2. `segments.some(s => s === '..')` 검사가 없으면 무슨 일이 생길까?

- `/%2e%2e%2fsecret.html` → 디코딩하면 `/../secret.html` → `path.join` 결과가 `public/` **밖의** 파일을 가리킴
- 지금 코드에서는 이 검사를 빼도 바로 뚫리지는 않음
  - 아래쪽 dotfile 검사(`segment.startsWith('.')`)가 `..`도 `.`으로 시작한다고 보고 막음 → 결과는 똑같이 404 (직접 실행해서 확인)
  - 하지만 그 전에 `fs.stat`이 이미 `public/` 밖의 파일을 조회함 → `ENOENT`·`ENOTDIR` 말고 다른 에러(권한 등)가 나면 500으로 넘어가 404와 응답이 달라짐
- dotfile 검사까지 없으면 (예: 나중에 `.well-known` 같은 폴더를 열려고 고친 경우)
  - `public/` 밖에 `secret.html`이 있으면 `308 Location: /../secret`, 없으면 404 → **응답 차이로 서버의 파일 존재 여부를 알아낼 수 있음** (직접 실행해서 확인)
  - 파일 내용은 `express.static`이 자체적으로 `..`를 막아서 새지 않음
- 결론: `..` 검사는 "`public/` 밖은 아예 조회하지 않는다"를 보장하는 첫 번째 방어선. 다른 검사에 기대면 코드를 고칠 때 쉽게 깨짐

### 3. 미들웨어 순서를 바꿔서 프록시보다 라우터가 먼저 오면 어떻게 될까?

- 대부분의 API 요청은 우연히 계속 동작함 (직접 실행해서 확인)
  - `GET /api/products`: `.html`이 아님 → `next()` → `express.static`에서 파일 없음 → `next()` → 프록시 → BE 응답
  - `POST`·`PUT`·`DELETE`: 라우터가 `GET`/`HEAD`만 처리해서 그대로 프록시로 감
- 하지만 API 요청이 BE에 도착하지 못하는 경우가 생김
  - `/api/%E0%A4%A`처럼 디코딩이 안 되는 주소 → BE 대신 FE 라우터가 400 응답
  - `/api/...html`인데 `public/`에 같은 경로의 파일이 있으면 → BE 대신 FE가 308 리다이렉트하거나 파일을 응답함
  - 위험 경로 검사에 걸리면 → BE 대신 FE가 404 응답
- 모든 API `GET` 요청마다 `public/`에서 파일을 찾는 디스크 조회가 쓸데없이 생김
- 결론: 더 구체적인 규칙(`/api`)을 먼저, 넓은 규칙(나머지 전부)을 나중에 등록해야 함
  - 테스트 `API proxy path and cookie remain unchanged`가 `/api/example.html?id=76`이 리다이렉트되지 않고 BE로 가는지 확인함
