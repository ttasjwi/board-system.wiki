### 개요
- 게시판을 생성합니다.
- 게시판을 생성한 사용자는 게시판의 관리자가 됩니다.

---

### 요청
- method: `POST`
- path: `/api/v1/boards`
- params : Json 형태로 Body 전달 필요
  - `name`: 게시판 제목
  - `description`: 게시판 설명
  - `slug`: 게시판 슬러그

---

### 성공 응답
- JSON 형태로 제공
- 상태코드 : 200 OK
- 필드
  - `$.isSuccess`: API 성공 여부(부울, 여기서는 반드시 true로 제공됨)
  - `$.code`: 성공 메시지 Code(문자열)
  - `$.message`: code 를 설명하는 간단한 사유 메시지(문자열)
  - `$.description`: code 를 설명하는 상세한 사유 메시지(문자열)
  - `$.data.createdBoard.boardId`: 게시판 식별자
  - `$.data.createdBoard.name`: 게시판 이름
  - `$.data.createdBoard.description`: 게시판 설명
  - `$.data.createdBoard.managerId`: 생성된 게시판의 매니저 식별자
  - `$.data.createdBoard.slug`: 게시판 슬러그
  - `$.data.createdBoard.createdAt`: 게시판 생성시점


---

### 성공 결과
- 게시판이 생성됩니다.
- 게시판을 생성한 사용자는 게시판의 관리자가 됩니다.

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
