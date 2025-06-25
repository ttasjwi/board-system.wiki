## SSL/ TLS란?
- 쉽게 말하면, **HTTP를 HTTPS로 바꿔주는 인증서**이다. 
- 지난 글에서 **ELB**는 **SSL/TLS 기능**을 제공한다고 했다. **SSL/TLS 인증서를 활용해 HTTP가 아닌 HTTPS로 통신할 수 있게 만들어준다.**

---

## HTTPS
- HTTPS를 적용시켜야 하는 이유:
  - 보안적인 이유: 데이터를 서버와 주고 받을 때 암호화를 시켜서 통신을 한다. 암호화를 하지 않으면 누군가 중간에서 데이터를 가로채서 해킹할 수도 있다. 보안에 좋지 않다. 
  - 사용자 이탈: 어떤 사이트에 들어갔는데 아래와 같이 보인다면 왠지 믿음직스럽지 못한 사이트라고 생각할 것이다. 
- HTTPS 인증을 받은 웹 사이트가 백엔드 서버와 통신하려면, 백엔드 서버의 주소도 HTTPS 인증을 받아야 한다. 따라서 **백엔드 서버와 통신할 때도** IP 주소로 통신하는 게 아니라, **HTTPS 인증을 받은 도메인 주소로 통신을 한다.**

---

## 도메인 구입
- AWS Route 53 을 통해 구입하는 방법
- 가비아를 통해 구입하는 방법 << 나는 이 방법을 썼다.

---

## Route53 에 도메인 등록
![image](https://github.com/user-attachments/assets/b2ff5415-fcd8-45cf-9837-a1f4bab579ad)

![image](https://github.com/user-attachments/assets/abe97fe4-6eb1-49e8-b008-1415b04e5918)

- 호스팅 영역 생성 : 아까 구입해둔 도메인 지정

![image](https://github.com/user-attachments/assets/90489e17-abf6-4ddc-b90d-093b7743c3ed)

- 레코드 생성


