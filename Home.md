
#### 프로젝트 관련
- [프로젝트 기획](https://github.com/ttasjwi/board-system/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B8%B0%ED%9A%8D)
- [애플리케이션 내부 아키텍처](https://github.com/ttasjwi/board-system/wiki/%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-%EB%82%B4%EB%B6%80-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)
---

#### 프로젝트 설계


---


#### 개발 환경 관련


---

#### 컨테이너링


---


#### 인프라 관련
- [애플리케이션 외부 아키텍처](https://github.com/ttasjwi/board-system/wiki/%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-%EC%99%B8%EB%B6%80-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)
- [GitHub Actions를 활용한 무중단 CI/CD]

---

#### 애플리케이션 기능 설계
- 회원
  - 회원 요구사항
  - 회원 테이블 설계
  - 이메일 인증 요구사항
  - 이메일 인증 설계
  - 이메일 인증 구현
  - 회원가입 기능 설계
  - 회원가입 기능 구현
  - 로그인 기능 설계
  - 로그인 기능 구현

---

#### DataBase

---

#### Redis


---


#### 기타
- AppDateTime

#### API 명세
- [이메일 유효성 확인](https://github.com/ttasjwi/board-system/wiki/%EC%9D%B4%EB%A9%94%EC%9D%BC-%EC%9C%A0%ED%9A%A8%EC%84%B1-%ED%99%95%EC%9D%B8-API)
- [아이디 유효성 확인](https://github.com/ttasjwi/board-system/wiki/%EC%95%84%EC%9D%B4%EB%94%94-%EC%9C%A0%ED%9A%A8%EC%84%B1-%ED%99%95%EC%9D%B8-API)
- [닉네임 유효성 확인](https://github.com/ttasjwi/board-system/wiki/%EB%8B%89%EB%84%A4%EC%9E%84-%EC%9C%A0%ED%9A%A8%EC%84%B1-%ED%99%95%EC%9D%B8-API)
- [인증이메일 발송](https://github.com/ttasjwi/board-system/wiki/%EC%9D%B8%EC%A6%9D%EC%9D%B4%EB%A9%94%EC%9D%BC-%EB%B0%9C%EC%86%A1-API)
- [이메일 인증](https://github.com/ttasjwi/board-system/wiki/%EC%9D%B4%EB%A9%94%EC%9D%BC-%EC%9D%B8%EC%A6%9D-API)
- [회원가입](https://github.com/ttasjwi/board-system/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-API)
- [로그인](https://github.com/ttasjwi/board-system/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8-API)
- [토큰 재갱신](https://github.com/ttasjwi/board-system/wiki/%ED%86%A0%ED%81%B0-%EC%9E%AC%EA%B0%B1%EC%8B%A0-API)
- [소셜 서비스 인가](https://github.com/ttasjwi/board-system/wiki/%EC%86%8C%EC%85%9C-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%EA%B0%80-API)
- [소셜 로그인](https://github.com/ttasjwi/board-system/wiki/%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-API)
- [게시판 생성](https://github.com/ttasjwi/board-system/wiki/%EA%B2%8C%EC%8B%9C%ED%8C%90-%EC%83%9D%EC%84%B1-API)



---

#### 새로 구현할 기능

##### 전체 서비스
- 내 프로필
- 회원 목록 조회(관리자)
- 회원 비밀번호 변경
- 회원 닉네임 변경
- 회원 아이디 변경
- 회원 이메일 변경
- 회원 탈퇴
- 회원 제재

##### 게시판
- 게시판 사용자 제재
- 게시판 권한 설정

##### 게시글
- 게시글 작성
- 게시글 조회
- 게시글 검색

##### 댓글
- 댓글 작성
- 댓글 삭제

##### 게시글 좋아요/싫어요
- 게시글 추천
- 게시글 싫어요
- 게시글 추천 취소
- 게시글 싫어요 취소
