
## ElastiCache
- AWS의 인메모리데이터베이스 서비스
- 레디스 지원


---

## 서브넷 그룹
![image](https://github.com/user-attachments/assets/ac5dbf7d-8172-4475-825e-aa46f56ad092)

---

## 보안그룹
![image](https://github.com/user-attachments/assets/dfabdec7-ddc8-4092-9999-28e2a4275b96)

- 인바운드 규칙 : 6379 포트 / 모든 ip 에서 접근허용
  - ElastiCache는 기본적으로 같은 VPC 내에서만 접근을 할 수 있고, 외부 IP에 대해 접근하는 게 막혀있다. 
  - 따라서 보안 그룹에서 모든 IP를 대상으로 허용한다고 하더라도 외부에서 접근할 수는 없으

---

## ElastiCache 생성
![image](https://github.com/user-attachments/assets/0b6e99ca-758d-4b8f-96ef-ac3524420cca)

- Redis OSS

![image](https://github.com/user-attachments/assets/32be2cc5-a7cc-4b17-9e96-0e2077364249)

- Redis OSS
- 자체 캐시 설계
- 클러스터 캐시
  - 클러스터모드 비활성화

![image](https://github.com/user-attachments/assets/91fa9d2b-af0b-46f6-94b4-4a372a2d5a5a)

- 클러스터 이름: board-system-elasticache
- 위치: AWS 클라우드
- 다중 AZ : OFF
- 자동 장애 조치 : OFF

![image](https://github.com/user-attachments/assets/4b5dd4b5-b40a-4fd6-a363-507b61828441)

- 노드유형: cache.t3.micro
- 복제본 개수: 0

![image](https://github.com/user-attachments/assets/65b1d39b-79b8-49b4-8f1c-62c710a74689)

- 보안그룹 연결

![image](https://github.com/user-attachments/assets/7ce98777-2f1c-42a7-93f7-27391afee371)

- 가용영역 배치는 별도로 안함

![image](https://github.com/user-attachments/assets/72be808a-3b43-463f-864f-cc551da88d98)

- 저장중 암호화 x
- 전송중 암호화 x

![image](https://github.com/user-attachments/assets/2a1bc891-9bfd-41b4-8d78-657992beade0)

- 백업 x

![image](https://github.com/user-attachments/assets/169471cb-2309-4189-98db-f51c48f34ea0)

- 그 외 값은 별도로 설정 x

![image](https://github.com/user-attachments/assets/c00f5d98-bc2f-42be-9629-e157f5f71c01)

- 정상적으로 잘 생성된 것을 볼 수 있다.
