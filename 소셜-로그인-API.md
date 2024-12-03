### 개요
- 소셜 서비스를 통하여 우리 서비스에 로그인/회원가입/소셜연동 합니다.

---

### 요청
- method: `GET`
- path: `/api/v1/auth/login/oauth2/code/{providerId}`
- 경로변수: providerId(소셜서비스 식별자)
  - google
  - kakao
  - naver
- params : 쿼리파라미터 형태로 제공 필요
  - `state`: 우리 서비스를 거쳐서 사용자가 인가를 받았는지 식별하기 위한 값. 이 값을 통해 사용자의 인가요청을 식별(필수)
  - `code`: 소셜서비스에게 권한부여를 허가받았다는 자격증명(필수)
  - `scope`: 권한부여를 허용할 scope 목록(선택)

---

### 성공 응답
- JSON 형태로 제공
- 상태코드 : 200 OK
- 필드
  - `$.isSuccess`: API 성공 여부(부울, 여기서는 반드시 true로 제공됨)
  - `$.code`: 성공 메시지 Code(문자열)
  - `$.message`: code 를 설명하는 간단한 사유 메시지(문자열)
  - `$.description`: code 를 설명하는 상세한 사유 메시지(문자열)
  - `$.data.accessToken.tokenValue`: 액세스토큰 값
  - `$.data.accessToken.tokenExpiresAt`: 액세스토큰의 만료시각
  - `$.data.accessToken.tokenType`: 액세스토큰의 유형(이 값을 Authorization 헤더의 첫 값으로 하고, 한 칸 뒤에 토큰 값을 보낼 것) 
  - `$.data.refreshToken.tokenValue`: 리프레시토큰 값
  - `$.data.refreshToken.tokenExpiresAt`: 리프레시토큰의 만료시각
  - `$.data.memberCreated`: 회원이 생성됐는 지 여부(부울, true 이면 회원이 가입된 것이고, false 이면 기존 회원)
  - `$.data.createdMember`: 회원가입 됐다면, 회원가입의 정보가 이 객체를 통해 전달됨(회원가입되지 않았다면 null)
    - `$.data.createdMember.memberId`: 가입된 회원의 고유 식별자(숫자)
    - `$.data.createdMember.email`: 가입된 회원의 이메일
    - `$.data.createdMember.username`: 가입된 회원의 아이디
    - `$.data.createdMember.nickname`: 가입된 회원의 닉네임
    - `$.data.createdMember.role`: 가입된 회원의 우리 서비스 역할명
    - `$.data.createdMember.registeredAt`: 가입된 회원의 가입시점

---

### 성공 결과
- 소셜 로그인 후, 액세스토큰 및 리프레시 토큰이 발급됩니다.
- 매 요청마다, 헤더로 `Authorization: <token_type> 액세스토큰` 을 보내면, 서비스 사용자 인증에 사용합니다.
- 액세스토큰이 만료될 경우 리프레시 토큰을 가지고, 토큰 재갱신 API를 호출하면 액세스 토큰 재갱신에 사용할 수 있습니다.
- 우리 서비스에 이미 소셜 연동이 되어 있는 회원일 경우, 그대로 로그인 처리됩니다.
- 우리 서비스에 소셜 연동되어 있지 않지만, 같은 이메일의 회원이 찾아질 경우 소셜 연동이 추가되고 로그인처리 됩니다.
- 우리 서비스에 소셜 연동되어 있지 않고, 같은 이메일의 회원이 없을 경우 소셜 연동이 추가되고 회원 가입된 뒤, 로그인처리 됩니다.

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
