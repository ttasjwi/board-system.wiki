
## 문제상황
- 성능 테스트 목적으로 RDS 에 벌크로 데이터를 삽입해둬야한다.


---

## RDS 접근 설정
- 일단 현재 rds 는 board-system-subnet-group에 위치해있다.

![image](https://github.com/user-attachments/assets/ef0a82df-ddb3-49b2-95d6-1c88f9ee827d)


- 이들 서브넷 그룹의 라우팅 테이블에서 라우팅 규칙을 수정할 필요가 있다.
  - 인터넷 게이트에 임시 연결
- rds로 들어오는 인바운드 규칙은 이미 현재 ip 기준 접근 허용을 해놨다.

---

## RDS 접근