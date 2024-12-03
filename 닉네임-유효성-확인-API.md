### 개요
- 닉네임이 우리 서비스에서 사용 가능한 닉네임인지 확인합니다.

---

### 요청
- method: `GET`
- path: `/api/v1/members/nickname-available`
- params : 쿼리 파라미터 형태로 전송 필요
  - `nickname`: 유효성을 확인하고 싶은 닉네임 값(필수)
- 예) `/api/v1/members/nickname-available?nickname=ttasjwi`

---

### 성공 응답
- JSON 형태로 제공
- 상태코드 : 200 OK
- 필드
  - `$.isSuccess`: API 성공 여부(부울, 여기서는 반드시 true로 제공됨)
  - `$.code`: 성공 메시지 Code(문자열)
  - `$.message`: code 를 설명하는 간단한 사유 메시지(문자열)
  - `$.description`: reasonCode 를 설명하는 상세한 사유 메시지(문자열)
  - `$.data.nicknameAvailable.nickname`: 전달받은 닉네임 값(문자열)
  - `$.data.nicknameAvailable.isAvailable`: 사용 가능하면 true, 사용 불가능하면 false
  - `$.data.nicknameAvailable.reasonCode`: 닉네임이 사용가능한지, 사용 불가능한 지, 그리고 왜 그러한 지를 Code 형태로 제공(문자열)
  - `$.data.nicknameAvailable.message`: reasonCode 를 설명하는 간단한 사유 메시지(문자열)
  - `$.data.nicknameAvailable.description`: reasonCode 를 설명하는 상세한 사유 메시지(문자열)

---

### 성공 응답 사용법
닉네임 유효성 확인 시, 성공응답에는 reasonCode 필드가 포함됩니다. 이 reasonCode 는 다음 유형이 있습니다.
- `NicknameAvailableCheck.Available`: 닉네임이 우리 서비스에서 사용 가능한 닉네임일 때
- `NicknameAvailableCheck.Taken`: 닉네임의 포맷은 유효하지만 이미 다른 사용자에 의해 사용되고 있어 사용불가능한 닉네임일 때
- `NicknameAvailableCheck.InvalidFormat`: 닉네임의 포맷이 유효하지 않을 때 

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
- `Error.NullArgument` : 특정 필드가 누락됐을 때
  - 현재 API는 닉네임 사용 가능 여부를 판단하므로 nickname 값이 필수입니다. 따라서 nickname 값이 누락되면 이 예외가 발생합니다.

---
