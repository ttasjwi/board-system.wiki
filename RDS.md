
## RDS
- 관계형 데이터베이스 서비스(Relational Database Service)

---

## RDS 서브넷그룹 생성
![image](https://github.com/user-attachments/assets/4d7ce812-1db5-4f36-bb90-9aac9acd07f2)

- RDS는 기본적으로 서브넷 그룹을 지정하고 배치해야한다.
- 서브넷 그룹은 2개 이상의 AZ 에 위치한 서로 다른 서브넷들의 묶음이다.
- 여기서는 이전에 만든 private-subnet-a, private-subnet-b 를 지정한다. (이들은 각각 ap-northeast-2a, ap-northeast-2b 에 위치했다.)

---

## RDS 보안그룹 생성


---

## RDS 파라미터 그룹 생성
![image](https://github.com/user-attachments/assets/a39d0d36-e7c8-458f-bfae-6932136ab3a2)

![image](https://github.com/user-attachments/assets/76c26454-9770-4ab5-8444-fe4e1f762d47)


- character-set 설정 : 모두 `utf8mb4` 로 설정 (한글 + 이모지)
  - `character_set_client`
  - `character_set_connection`
  - `character_set_database`
  - `characater_set_filesystem`
  - `characater_set_results`
  - `character_set_server`
- collation 설정 : 문자열 정렬 기준이다. collation_connection, collation_server을 utf8mb4_unicode_ci로 설정.
  - utf8mb4_general_ci : 한글을 정렬 기준에서 제외해서 문제
  - utf8mb4_utf8mb4_0900_ai_ci : MySQL 8 을 기본값으로 하였으나  "가" 와 "ㄱㅏ"를 동일한 문자열로 취급하는 문제가 있음
  - utf8mb4_bin : 모든 문자열을 UTF-8 코드 포인트 값에 따라 바이너리 방식으로 비교, 대소문자 구분
    - 대소문자가 다른 것을 다르게 인식하는 것이 좋아보일 수 있어도, 사용자 경험 관점에서 aAAA 사용자와 Aaaa 사용자를 구분해야함.
    - 조회 과정에서도 aaa 로 검색했을 떄 Aaa 가 조회되지 않을 수 있고 쿼리를 수정해야하는 불편함이 발생
    - 보통 무한 detph 댓글 구현 시 경로 열거 방식에서 이 collation 을 부분적으로 활용하는게 나을 듯.
  - utf8mb4_unicode_ci : 대소문자 구분x, 전각/반각 문자 구분 x, 유니코드 표준
    - 제일 무난한 선택이므로 기본값은 utf8mb4_unicode_ci 로 한다.
![image](https://github.com/user-attachments/assets/08dd9386-e1c1-4fb3-8cc0-272aafc6c2fd)

- timezone : Asia/Seoul

---

## RDS 생성


---
