
## 문제상황
- 성능 테스트 목적으로 RDS 에 벌크로 데이터를 삽입해둬야한다.

---

## 회원 데이터 삽입
```mysql
use board_db_production;

create table if not exists users(
    user_id       BIGINT       NOT NULL,
    email         VARCHAR(255) NOT NULL,
    password      VARCHAR(68)  NOT NULL,
    username      VARCHAR(15)  NOT NULL,
    nickname      VARCHAR(15)  NOT NULL,
    role          VARCHAR(10)  NOT NULL,
    registered_at DATETIME     NOT NULL
);

ALTER TABLE users
    ADD PRIMARY KEY (user_id),
    ADD CONSTRAINT unique_email UNIQUE (email),
    ADD CONSTRAINT unique_username UNIQUE (username),
    ADD CONSTRAINT unique_nickname UNIQUE (nickname);

LOAD DATA LOCAL INFILE 'C:\\Users\\ttasjwi\\data\\users.csv'
    INTO TABLE users
    FIELDS TERMINATED BY ','
    LINES TERMINATED BY '\n'
    (user_id, email, password, username, nickname, role, registered_at);

SELECT COUNT(*) FROM users;
SELECT * FROM users WHERE nickname='user00012345';
```

---

## 소셜연동 테이블 생성
```mysql
use board_db_production;

CREATE TABLE IF NOT EXISTS social_connections(
    social_connection_id   BIGINT       NOT NULL PRIMARY KEY,
    user_id                BIGINT       NOT NULL,
    social_service         VARCHAR(20)  NOT NULL,
    social_service_user_id VARCHAR(100) NOT NULL,
    linked_at              DATETIME     NOT NULL
);
```

---

