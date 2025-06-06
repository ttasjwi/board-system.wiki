## 개요
- 



---

## 테스트 픽스쳐
```kotlin
package com.ttasjwi.board.system.user.domain.model.fixture

import com.ttasjwi.board.system.common.auth.Role
import com.ttasjwi.board.system.common.time.AppDateTime
import com.ttasjwi.board.system.common.time.fixture.appDateTimeFixture
import com.ttasjwi.board.system.user.domain.model.User

fun userFixture(
    userId: Long = 1L,
    email: String = "test@gmail.com",
    password: String = "1111",
    username: String = "test",
    nickname: String = "테스트유저",
    role: Role = Role.USER,
    registeredAt: AppDateTime = appDateTimeFixture()
): User {
    return User(
        userId = userId,
        email = email,
        password = password,
        username = username,
        nickname = nickname,
        role = role,
        registeredAt = registeredAt,
    )
}
```
- user-domain 모듈에서는 테스트 시, 회원 객체 생성의 편의를 위해 userFixture 클래스를 사용해서 사용자를 생성한다.
- 그러나 이 기능은 user-application-service에서도 테스트의 편의를 위해 사용하면 편리하다.
- 그러나 test 소스셋에 위치한 기능은 다른 모듈들 사이에 공유할 수 없다.
  - 같은 테스트 픽스쳐 생성을 위해, 서로 다른 모듈에서 동일한 픽스쳐를 생성해서 정의해야하는 중복문제가 발생한다.

---





## 성과
![image](https://github.com/user-attachments/assets/c8e88978-3679-4c78-a09d-8b036efb6fad)

- 모듈a main 소스셋에서 모듈 b 의 main 소스셋을 의존하고, 테스트 픽스쳐 소스셋에서 테스트 픽스쳐 소스셋을 의존할 수 있게 됐다.
- 모듈b 내부에서는 textFixtures 소스셋을 활용해 테스트를 사용할 수 있다.

 