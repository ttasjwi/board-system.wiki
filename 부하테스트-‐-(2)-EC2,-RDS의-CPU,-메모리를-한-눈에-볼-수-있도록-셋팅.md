
## 개요
- 병목 지점을 알아내기 위해 EC2, RDS의 CPU 사용률과 메모리 사용률을 한 눈에 볼 수 있도록 셋팅해볼 것이다. 

---

## 대시보드 생성
![image](https://github.com/user-attachments/assets/2a8a501c-8bac-4082-b0f3-ad5a50903a00)

- CloudWatch -> DashBoard -> 대시보드 생성


---

## EC2 CPU 사용률 모니터링 설정

![image](https://github.com/user-attachments/assets/9cab0303-7dce-49aa-b2da-1026c9456920)

![image](https://github.com/user-attachments/assets/95078e27-7efc-4ecb-b511-4adaff8933c0)

- `+` 버튼 클릭

![image](https://github.com/user-attachments/assets/f77b5341-b2c9-47a5-9e14-046660ed8228)

![image](https://github.com/user-attachments/assets/b134d079-58fa-470f-acb7-1f925ec25312)

- EC2 클릭

![image](https://github.com/user-attachments/assets/1a585c9f-20a6-431c-9d86-1cdc196688a5)

- 인스턴스별 지표

![image](https://github.com/user-attachments/assets/40362f9c-06f3-43b7-88d3-7f3137cf37de)

- `cpuutilization` -> `board-system-server`

![image](https://github.com/user-attachments/assets/a144e9de-8632-4c54-b0e9-3b0f1c63858e)

- 그래프로 표시된 지표 -> 기간 -> 1분


![image](https://github.com/user-attachments/assets/f37a42e7-205e-4328-94c7-f219e4e22244)


---

## EC2 메모리 사용률 모니터링 추가
![image](https://github.com/user-attachments/assets/33a28ce0-ee08-4af0-98a6-f4a7764aeb59)

- 위와 유사한데 EC2를 선택하지 않고 CWAgent 선택

![image](https://github.com/user-attachments/assets/123d1b7b-5f22-4705-a74d-f7791c402be9)

- instance Id

![image](https://github.com/user-attachments/assets/8c747709-df72-435b-a96f-5b6d9a49d0e5)

![image](https://github.com/user-attachments/assets/9ab6c0dd-112a-4700-a87b-5752963d036c)


- 기간 : 1분

![image](https://github.com/user-attachments/assets/5929c56c-73be-46ff-b4eb-502370ccb0f7)

---

## RDS CPU 사용률 추가
![image](https://github.com/user-attachments/assets/7c17fb1b-9cdc-41ae-8975-e7dde8a88b68)

- RDS

![image](https://github.com/user-attachments/assets/9ff06d3e-3ef3-4a4d-8bab-c89d5c814a2e)

- DBInstanceIdentifier

![image](https://github.com/user-attachments/assets/02adaf24-f91f-4877-ae06-33e4cb0bbe77)

- cpuutilization

![image](https://github.com/user-attachments/assets/307be90c-7cb6-4d2e-bcf7-2ac42ad0ff08)


---

## RDS 사용가능 메모리양
![image](https://github.com/user-attachments/assets/9e6657ce-1903-4a9c-8ce0-bed77f85148a)

- freeable memory

![image](https://github.com/user-attachments/assets/169ffe2e-170a-44d2-8206-90116100d9ad)

---

## 대시보드 완성

![image](https://github.com/user-attachments/assets/c95e48b0-b03c-4b33-9bbf-6d976061d6ce)
