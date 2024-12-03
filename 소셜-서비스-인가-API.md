### 개요
- 소셜 서비스 로그인을 위해, 소셜 서비스의 인가가 필요합니다.
- 인가를 위해 지정된 엔드포인트로 인가 요청을 하고, 리다이렉트 된 페이지로 이동시킵시오.

---

### 요청
- method: `GET`
- path: `/api/v1/auth/oauth2/authorization/{providerId}`
- 경로 변수 : providerId(소셜서비스 제공자 식별자)
  - google (구글)
  - naver (네이버)
  - kakao (카카오)

---

### 성공 응답
- 상태코드 : 302 Found (리다이렉트)
- 헤더 `Location: https://xxx.xxx.com` 형태의 응답이 전달

---

### 성공 결과
- 리다이렉트 응답이 내려집니다.
- Location 에 포함된 URL, 쿼리파라미터 그대로 해당 사이트로 이동시키면 됩니다.
- 최종 사용자가 권한부여 승인을 할 경우, 현재 Location 에 포함된 쿼리 파라미터 `redirect_uri` 위치로 리다이렉트 됩니다.
- 이 페이지에서 우리 서비스의 소셜 로그인 API를 호출하여 사용자를 로그인 시킵시오.
- 이 페이지로 보내지는 쿼리 파라미터들을 모두 그대로 '소셜 로그인' 엔드포인트로 전달해주시면 소셜로그인 할 수 있습니다. (state, code, scope 등...) 

---

### 예외
- 예외가 발생했을 때 `$.isSuccess` 값이 false 이고, Http 상태코드는 400번대 또는 500번대의 값이 전달됩니다.
- 예외는 `$.errors` 목록에 순서대로 제공됩니다
- 각각의 예외는 code, message, description, source 필드를 가집니다.
- 필드
  - `$.isSuccess`: API 성공 여부(부울, 여기서는 반드시 false 로 제공됨)
  - `$.code`: 실패 메시지 code(문자열)
  - `$.message`: code를 설명하는 간단한 메시지(문자열)
  - `$.description`: 
  - `$.errors`: 예외 리스트
    - `$.errors[*].code`: 예외 메시지 code (문자열)
    - `$.errors[*].message`: code 를 설명하는 간단한 메시지(문자열)
    - `$.errors[*].description`: code 를 설명하는 상세 메시지(문자열)
    - `$.errors[*].source`: 예외의 원인으로 추정되는 필드나 속성, 개념(문자열)

---

### 알려진 예외 code
- `Error.InvalidOAuth2ProviderId`: 경로변수의 소셜서비스 식별자가 올바르지 않을 때(google, kakao, naver 가 아닐 때)

---
