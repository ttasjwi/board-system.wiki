### 개요
- 이메일 인증을 수행합니다.

---

### 요청
- method: `POST`
- path: `/api/v1/members/email-verification`
- params : JSON 형태로 Body에 전송 필요
  - `email`: 인증의 대상이 되는 email(필수)
  - `code`: 이메일을 통해 전달받은 이메일 인증코드(code)

---

### 성공 응답
- JSON 형태로 제공
- 상태코드 : 200 OK
- 필드
  - `$.isSuccess`: API 성공 여부(부울, 여기서는 반드시 true로 제공됨)
  - `$.code`: 성공 메시지 Code(문자열)
  - `$.message`: code 를 설명하는 간단한 사유 메시지(문자열)
  - `$.description`: reasonCode 를 설명하는 상세한 사유 메시지(문자열)
  - `$.data.verificationResult.email`: 인증받은 이메일 주소(요청 email과 동일함)
  - `$.data.verificationResult.verificationExpiresAt`: 인증의 만료시각

---

### 성공 결과
- 사용자의 이메일이 인증됩니다.
- 인증만료시각까지 이메일 인증이 유효합니다.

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
  - email: 이메일 인증을 위해 필요한 email 이 누락됐을 때
  - code: 이메일 인증을 위해 필요한 인증코드(code)가 누락됐을 때
- `Error.InvalidEmailFormat`: 이메일 형식이 올바르지 않을 때
  - 이메일의 포맷이 유효하지 않으면 예외가 발생합니다.
- `Error.EmailVerificationNotFound`: 이메일 인증이 만료됐거나 인증이 존재하지 않을 때
- `Error.EmailVerificationExpired` : 이메일 인증이 만료됐을 때
- `Error.InvalidEmailVerificationCode`: 이메일 인증 코드가 잘못됐을 때



---
