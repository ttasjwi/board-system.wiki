
## 서브넷
- 하나의 큰 네트워크(VPC, 회사 네트워크 등)를 작은 네트워크 단위로 나눈 것
- 사용목적
  - 용도에 따라 네트워크를 분리해서 사용하고 싶기 때문
  - 주 분류
    - 퍼블릭 서브넷: 외부에서 접근이 가능한 네트워크
    - 프라이빗 서브넷: 외부에서 접근이 불가능한 네트워크

---

## 퍼블릭 서브넷 생성
![image](https://github.com/user-attachments/assets/2ab08c07-81d1-4ae8-83bb-95313f399a2e)

- 이름: board-system-public-subnet-a
- 가용영역(AZ): ap-northeast-2a
- CIDR 블록: 10.0.0.0/24

---

## 프라이빗 서브넷 생성
![image](https://github.com/user-attachments/assets/22716fd3-c5de-46fd-bf3a-97d136ee8577)

- 이름: board-system-private-subnet-a
- 가용영역(AZ): ap-northeast-2a
- CIDR 블록: 10.0.1.0/24

![image](https://github.com/user-attachments/assets/80c2b42f-f0d7-4ba6-8a88-43e546e83a38)

- 이름: board-system-private-subnet-b
- 가용영역(AZ): ap-northeast-2b
- CIDR 블록: 10.0.2.0/24

---

## 생성된 서브넷
![image](https://github.com/user-attachments/assets/b90866b8-13f9-43e6-bd67-8e340e933ca8)
