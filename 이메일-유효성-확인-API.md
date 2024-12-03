### 개요
- 이메일이 우리 서비스에서 사용 가능한 이메일인지 확인합니다.

---

### 요청
- method: `GET`
- path: `/api/v1/members/email-available`

---

### 요청 파라미터
- 쿼리 파라미터 형태로 전송 필요
- 필드
  - `email`: 유효성을 확인하고 싶은 이메일값(필수)
- 예) `/api/v1/members1/email-available?email=ttasjwi920@gmail.com`

---

### 성공 응답
- JSON 형태로 제공
- 상태코드 : 200 OK
- 필드
  - `$.isSuccess`: API 성공 여부(true)
  - `$.code`: 
  - `$.message`:
  - `$.description`: 
  - `$.data.emailAvailable.email`: 전달받은 이메일 값
  - `$.data.emailAvailable.isAvailable`: 사용 가능하면 true, 사용 불가능하면 false
  - `$.data.emailAvailable.reasonCode`: 이메일이 사용가능한 사유를 Code 형태로 제공(문자열)
  - `$.data.emailAvailable.message`: reasonCode 를 설명하는 간단한 사유 메시지(문자열)
  - `$.data.emailAvailable.description`: reasonCode 를 설명하는 상세한 사유 메시지(문자열)

---

### 예외
- 예외가 발생했을 때

---
