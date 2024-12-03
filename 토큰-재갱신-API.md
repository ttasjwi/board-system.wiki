### 개요
- 리프레시토큰을 통해 액세스 토큰을 재발급(갱신)합니다.

---

### 요청
- method: `POST`
- path: `/api/v1/auth/token-refresh`
- params : JSON 형태로 Body에 전송 필요
  - `refreshToken`: 리프레시토큰(필수)

---

### 성공 응답
- JSON 형태로 제공
- 상태코드 : 200 OK
- 필드
  - `$.isSuccess`: API 성공 여부(부울, 여기서는 반드시 true로 제공됨)
  - `$.code`: 성공 메시지 Code(문자열)
  - `$.message`: code 를 설명하는 간단한 사유 메시지(문자열)
  - `$.description`: code 를 설명하는 상세한 사유 메시지(문자열)
  - `$.data.tokenRefreshResult.accessToken`: 액세스토큰 값
  - `$.data.tokenRefreshResult.accessTokenExpiresAt`: 액세스토큰의 만료시각
  - `$.data.tokenRefreshResult.tokenType`: 액세스토큰의 유형(이 값을 Authorization 헤더의 첫 값으로 하고, 한 칸 뒤에 토큰 값을 보낼 것) 
  - `$.data.tokenRefreshResult.refreshToken`: 리프레시토큰 값
  - `$.data.tokenRefreshResult.refreshTokenExpiresAt`: 리프레시토큰의 만료시각
  - `$.data.tokenRefreshResult.refreshTokenRefreshed`: 리프레시토큰이 재갱신됐는 지 여부(부울, true 면 재갱신 됐고, false 이면 재갱신되지 않음)

---

### 성공 결과
- 액세스토큰이 새로 발급됩니다.
- 리프레시토큰의 만료시간에 임박한 경우, 리프레시 토큰도 재갱신합니다. (이 경우 기존 리프레시토큰은 무효화되므로 이 리프레시 토큰을 꼭 써주세요.)
- 매 요청마다, 헤더로 `Authorization: <token_type> 액세스토큰` 을 보내면, 서비스 사용자 인증에 사용합니다.
- 액세스토큰이 만료될 경우 리프레시 토큰을 가지고, 토큰 재갱신 API를 호출하면 액세스 토큰 재갱신에 사용할 수 있습니다.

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
- `Error.NullArgument`: 특정 필드가 누락됐을 때
  - refreshToken: 리프레시 토큰은 필수입니다.
- `Error.InvalidRefreshTokenFormat`: 리프레시 토큰의 포맷이 유효하지 않음. 토큰값이 잘못됐거나 리프레시 토큰이 아님
- `Error.RefreshTokenExpired`: 리프레시 토큰이 더 이상 유효하지 않을 때.


---
