### 개요
- 회원가입을 수행합니다.
- 소셜 로그인 방식으로도 회원가입이 가능합니다.
- 이 방식으로 회원 가입 후 소셜 로그인을 통해 소셜 연동을 해도 무방합니다. (대신 소셜 계정의 이메일이 같아야합니다.)

---

### 요청
- method: `POST`
- path: `/api/v1/members`
- params : JSON 형태로 Body에 전송 필요
  - `email`: 이메일. 앞서 인증이 완료됐고, 현재 인증이 유효해야함(필수)
  - `password`: 비밀번호(필수)
  - `username`: 아이디(필수)
  - `nickname`: 닉네임(필수)

---

### 성공 응답
- JSON 형태로 제공
- 상태코드 : 201 CREATED
- 필드
  - `$.isSuccess`: API 성공 여부(부울, 여기서는 반드시 true로 제공됨)
  - `$.code`: 성공 메시지 Code(문자열)
  - `$.message`: code 를 설명하는 간단한 사유 메시지(문자열)
  - `$.description`: reasonCode 를 설명하는 상세한 사유 메시지(문자열)
  - `$.data.registeredMember.memberId`: 가입된 회원의 고유 식별자
  - `$.data.registeredMember.email`: 가입된 회원의 이메일
  - `$.data.registeredMember.username`: 가입된 회원의 아이디(사용자 입장)
  - `$.data.registeredMember.nickname`: 가입된 회원의 닉네임
  - `$.data.registeredMember.role`: 가입된 회원의 서비스 역할
  - `$.data.registeredMember.registeredAt`: 가입된 회원 가입 시점

---

### 성공 결과
- 회원이 가입됐습니다.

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
  - email: 이메일은 필수입니다.
  - password: 패스워드는 필수입니다.
  - username: 아이디는 필수입니다.
  - nickname: 닉네임은 필수입니다.
- `Error.InvalidEmailFormat`: 이메일 형식이 올바르지 않을 때
- `Error.InvalidPasswordFormat`: 패스워드 형식이 올바르지 않을 때
- `Error.InvalidUsernameFormat`: 아이디이 올바르지 않을 때
- `Error.InvalidNicknameFormat`: 닉네임 형식이 올바르지 않을 때
- `Error.DuplicateMemberEmail` : 중복되는 이메일을 가진 회원이 존재할 때
- `Error.DuplicateMemberUsername` : 중복되는 아이디를 가진 회원이 존재할 때
- `Error.DuplicateMemberNickname` : 중복되는 닉네임을 가진 회원이 존재할 때
- `Error.EmailVerificationNotFound`: 이메일 인증이 만료됐거나 인증이 존재하지 않을 때
- `Error.EmailNotVerified`: 이메일이 인증된 상태가 아닐 때
- `Error.EmailVerificationExpired` : 이메일 인증이 만료됐을 때

---
