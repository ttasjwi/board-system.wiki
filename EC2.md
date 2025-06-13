
## EC2란
- 컴퓨터를 빌려서 원격으로 접속해 사용하는 서비스
- 쉽게 얘기하면 하나의 컴퓨터

---

## EC2 보안그룹 설정
![image](https://github.com/user-attachments/assets/dc46c0f9-83d9-427b-aeef-c256b7bf9fc2)

- 인바운드 규칙
  - SSH : EC2 접속을 SSH 를 통해 할 것인데, 내 IP 에서 접근가능하도록 설정
  - HTTP : 외부 요청을 80번 포트를 통해 할 것인데, 내 IP 에서 접근가능하도록 설정(공식 배포를 시작하면 모든 곳에서 접근가능하게 열기)
- 참고
  - 나중에 CI/CD 툴을 통해 GitHub Actions가 접근 가능하도록 할 것인데 그 때에 동적으로 권한을 열었다 닫아줄 것이다.

---

## EC2 생성
![image](https://github.com/user-attachments/assets/a9dc7649-2737-4f80-b352-93fe782b6adc)

- 이름: board-system-server
- 이미지: ubuntu
- 인스턴스 유형: t3a.small

![image](https://github.com/user-attachments/assets/da10ffac-df90-47e4-a5ca-2c1643211a7f)

- 키페어: board-system (pem 파일은 잘 만들어서 보관)
- vpc: board-system-vpc
- 서브넷: board-system-public-subnet-a
- 퍼블릭 IP 자동할당: 활성화
- 보안그룹: board-system-ec2-security-group

![image](https://github.com/user-attachments/assets/eb2b727f-5625-4242-9b29-6f07cc55ab63)

그 외 설정은 별도로 건들지 않음.

---

## EC2 접속
```config
# board-system
Host board-system
  HostName 13.209.85.239
  User ubuntu
  IdentityFile ~/.ssh/board-system.pem
```
- config 파일을 별도로 만들고 `~/.ssh` 폴더에 두기
  - `Host board-system` : board-system 이름을 식별명으로 지정
  - `HostName`: 주소
  - `User`: 사용자인데 ubuntu 로 해야함
  - `IdentifyFile`: pem 파일 경로

```shell
ssh board-system
```

---

## EC2 설정
- 시간대 변경
  ```shell
  date # 시간대 확인
  timedatectl list-timezones | grep Seoul # timedatectl 의 timezone 에 Asia/Seoul 이 있는 지 확인
  sudo timedatectl set-timezone Asia/Seoul # 시간대 변경
  date # 한국 시간대가 잘 뜨는 지 확인
  ```
- 도커 설치
  ```shell
  sudo apt-get update && \
  sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common && \
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - && \
  sudo apt-key fingerprint 0EBFCD88 && \
  sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" && \
  sudo apt-get update && \
  sudo apt-get install -y docker-ce && \
  sudo usermod -aG docker ubuntu && \
  newgrp docker && \
  sudo curl -L "https://github.com/docker/compose/releases/download/2.37.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose && \
  sudo chmod +x /usr/local/bin/docker-compose && \
  sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
  ```
- 도커 설치 확인
  ```shell
  docker -v # Docker 버전 확인
  docker compose version # Docker Compose 버전 확인
  ```

- Nginx 컨테이너 구성, 접속
  ```shell
  docker pull nginx

  # nginx 이름의 컨테이너를 실행해라 / 백그라운드에서 / 외부 80번 포트 - 내부 80 포트 / nginx 이미지로
  docker run --name nginx -d -p 80:80 nginx

  # bash 쉘로 nginx 컨테이너 접속
  docker exec -it nginx bash
  ```
- Nginx 설정파일 접근
  ```shell
  # vim 설치
  apt update
  apt upgrade -y
  apt install vim -y

  cd etc/nginx/conf.d
  vim default.conf
  ```
- Nginx 설정파일 수정
  ```config
  # 로드밸런싱 그룹 - blue 그룹 (세미콜론 써야함 주의)
  upstream blue {
  	server (e2-private-ip):8081;
  }

  # 로드밸런싱 그룹 - green 그룹
  upstream green {
	server (e2-private-ip):8082;
  }

  server {

  	include /etc/nginx/conf.d/service-env.inc;

	location / {
		proxy_pass http://$service_url;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header Host $http_host;
	}
  }
  ```
  - upstream 설정 부분
    - 로드밸런싱 그룹을 설정하는 부분이다.
    - 우리는 blue, greene 그룹을 설정했고 각 그룹에 한대의 서버들만 뒀다.
    - nginx 서버 입장에서는 blue, green 서버의 주소를 모르므로 이를 ec2의 private ip 기준으로 하여 잡아줬다.
  - server 설정
    - include : 외부 설정파일을 설정에 포함
      - 여기에 `$service_url` 변수값 설정을 두고 향후 동적으로 blue, green 값을 변경해가면서 블루그린 배포를 가능하게 할 예정
    - `location /` : / (루트) 로 들어온 요청을 어떻게 처리할 지 설정하는 부분
      - proxy_pass 설정 : 요청을 대상 서버로 포워딩 시킨다.
      - proxy_set_header : 대상 서버에 보낼 때 헤더 추가 설정
        - X-Real-IP : 클라이언트의 실제 IP 주소
        - X-Forwarded-For : 클라이언트 ip 주소 및 경유한 프록시 ip 주소들…
        - Host: 대상 서버 url
  ```shell
  vim service-env.inc
  ```
  ```config
  set $service_url green;
  ```
  - 여기까지 하면 80번 포트로 들어온 요청은 향후 외부에서 설정값을 바꿀 때마다 blue, green 으로 대상서버를 바꿔가면서 요청을 포워딩시킬 수 있게 된다.




- Nginx 컨테이너 구성
- 도커 컴포즈 파일 구성

---

## 그 외?
- Code Deploy?

---










## K6 보안그룹 설정
![image](https://github.com/user-attachments/assets/6ce1fdae-2161-4b5e-8cb0-99d87a633ab7)

- 부하테스트를 실행할 k6 보안그룹이다.
- 인바운드 규칙
  - SSH
  - 5665 포트 : k6 대시보드-




## K6 보안그룹 설정
![image](https://github.com/user-attachments/assets/6ce1fdae-2161-4b5e-8cb0-99d87a633ab7)

- 부하테스트를 실행할 k6 보안그룹이다.
- 인바운드 규칙
  - SSH
  - 5665 포트 : k6 대시보드에 접속할 포트이다.


---
