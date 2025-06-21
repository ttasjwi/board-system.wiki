
## 시간 클래스
java 에서는 시간에 관한 정보를 다음 클래스들을 통해 다룬다.
- LocalDateTime
  - 시간대 정보가 없는 단순한 날짜-시간 정보 (예: 2022년 2월 7일 0시 0분 0초)
  - 어느 시간대 기준인지를 알 수 없기 때문에, **절대 시점 표현에는 적합하지 않음**
  - 데이터베이스에 저장하거나 외부 시스템과 주고받을 때는 시간대 정보가 손실될 수 있어 주의가 필요하다.
- Instant
  - 절대 시점 (예: 1970-01-01T00:00:00Z 기준으로 몇 초가 지났는지)
  - 시간대(Time Zone)와는 무관한 **UTC 기반 시점 정보**만 포함
  - 이후 시간대 정보를 추가하면 `ZonedDateTime`으로 변환 가능
- ZonedDateTime
  - 시간대 + 날짜/시간 정보를 모두 포함 (예: 2022년 2월 7일 0시 0분 0초, Asia/Seoul 기준)
  - `Instant`와 `LocalDateTime` 양방향 변환 가능
  - 클라이언트 입장에서는 "어느 시간대에서 몇 시인지"를 파악할 수 있어 가장 신뢰할 수 있는 형태

---

## 문제 상황
- 모든 시간 정보를 ZonedDateTime 으로 관리하면 편리하겠지만, 라이브러리/저장소 API를 사용하는 과정에서는 각 API별 요구 시간정보 타입이 다르다.
  - 데이터베이스에서 적은 비용으로 더 많은 시간대를 표현하려면 시간대 정보를 제거하여 저장하는 것이 좋으므로 LocalDateTime 으로 저장하는 것이 좋다.
  - 애플리케이션에서 사용하는 Jwt 라이브러리는 만료시각이 언제인지 설정하기 위해 Instant 타입 사용을 요구한다.
- 위의 과정을 거치게 될 경우 시간대 정보가 유실되게 되는데, 이 값을 ZonedDateTime 으로 변경하려면 시간대 정보를 더하는 로직을 애플리케이션 로직 여러곳에서 작성해야한다.

---

## 해결안
```kotlin

class AppDateTime private constructor(zonedDateTime: ZonedDateTime) : Comparable<AppDateTime> {

    /**
     * 기준 시간은 java.time.ZonedDateTime 으로 설정.
     * 나노초 단위로의 시간은 관리하지 않기로 하였다.
     */
    private val zonedDateTime: ZonedDateTime = zonedDateTime.withNano(0)

    companion object {

        /**
         * 우리 서비스의 기준 시간대. 서울 표준시이다.
         */
        val SERVER_ZONE: ZoneId = ZoneId.of("Asia/Seoul")

        /**
         * 연월일 시분초로 시간을 생성. 시간대 정보는 우리 서비스의 SERVER_ZONE 을 기준으로 생성된다.
         */
        fun of(
            year: Int,
            month: Int,
            dayOfMonth: Int,
            hour: Int,
            minute: Int,
            second: Int,
        ): AppDateTime {
            return AppDateTime(ZonedDateTime.of(year, month, dayOfMonth, hour, minute, second, 0, SERVER_ZONE))
        }

        /**
         * 현재 시간을 생성. 시간대 정보는 우리 서비스의 SERVER_ZONE 을 기준으로 생성된다.
         */
        fun now(): AppDateTime {
            return AppDateTime(ZonedDateTime.now(SERVER_ZONE))
        }

        /**
         * LocalDateTime 으로부터 생성. 우리 서비스의 SERVER_ZONE 을 기준으로 생성된다.
         */
        fun from(localDate: LocalDateTime): AppDateTime {
            return AppDateTime(ZonedDateTime.of(localDate, SERVER_ZONE))
        }

        /**
         * ZonedDateTime 으로부터 생성.
         * 여기서 전달되는 ZonedDateTime 은 우리 서비스의 SERVER_ZONE 이 적용된 채 생성됨이 전제되므로 굳이 Zone을 변경하진 않는다.
         */
        fun from(zonedDateTime: ZonedDateTime): AppDateTime {
            require(zonedDateTime.zone == SERVER_ZONE) {
                "생성시 전달된 객체의 시간대가 우리 서비스의 Zone 이 아님. (우리 서비스의 Zone=$SERVER_ZONE, 전달된 Zone=${zonedDateTime.zone})"
            }
            return AppDateTime(zonedDateTime)
        }

        /**
         * Instant 로부터 생성. 우리 서비스의 SERVER_ZONE 을 기준으로 생성된다.
         */
        fun from(instant: Instant): AppDateTime {
            return AppDateTime(ZonedDateTime.ofInstant(instant, SERVER_ZONE))
        }
    }

    /**
     * 연 정보를 반환한다.
     */
    val year: Int
        get() = zonedDateTime.year

    /**
     * 월 정보를 반환한다.
     */
    val month: Int
        get() = zonedDateTime.monthValue

    /**
     * 일 정보를 반환한다.
     */
    val dayOfMonth: Int
        get() = zonedDateTime.dayOfMonth

    /**
     * 시 정보를 반환한다.
     */
    val hour: Int
        get() = zonedDateTime.hour

    /**
     * 분 정보를 반환한다.
     */
    val minute: Int
        get() = zonedDateTime.minute

    /**
     * 초 정보를 반환한다.
     */
    val second: Int
        get() = zonedDateTime.second

    /**
     * 시간대 정보를 반환한다.
     */
    val zone: ZoneId
        get() = zonedDateTime.zone

    /**
     * 시간대 정보이 없는 LocalDateTime 으로 변환합니다.
     */
    fun toLocalDateTime(): LocalDateTime = zonedDateTime.toLocalDateTime()

    /**
     * 시간대 정보를 포함한 ZonedDateTime 으로 변환합니다.
     */
    fun toZonedDateTime(): ZonedDateTime = zonedDateTime

    /**
     * 절대 시간을 나타내는 Instant 로 변환합니다.
     */
    fun toInstant(): Instant = zonedDateTime.toInstant()

    /**
     * 지정한 시단위 만큼 시간을 증가시킨 AppDateTime 을 반환합니다.
     */
    fun plusHours(hours: Long): AppDateTime = AppDateTime(zonedDateTime.plusHours(hours))

    /**
     * 지정산 시단위 만큼 시간을 감소시킨 AppDateTime 을 반환합니다.
     */
    fun minusHours(hours: Long): AppDateTime = AppDateTime(zonedDateTime.minusHours(hours))

    /**
     * 지정한 분단위 만큼 시간을 증가시킨 AppDateTime 을 반환합니다.
     */
    fun plusMinutes(minutes: Long): AppDateTime = AppDateTime(zonedDateTime.plusMinutes(minutes))

    /**
     * 지정한 분단위만큼 시간을 감소시킨 AppDateTime 을 반환합니다.
     */
    fun minusMinutes(minutes: Long): AppDateTime = AppDateTime(zonedDateTime.minusMinutes(minutes))

    /**
     * 지정한 초단위만큼 시간을 증가시킨 AppDateTime 을 반환합니다.
     */
    fun plusSeconds(seconds: Long): AppDateTime = AppDateTime(zonedDateTime.plusSeconds(seconds))

    /**
     * 지정한 초단위 만큼 시간을 감소시킨 AppDateTime 을 반환합니다.
     */
    fun minusSeconds(seconds: Long): AppDateTime = AppDateTime(zonedDateTime.minusSeconds(seconds))

    /**
     * 동등성 확인
     */
    override fun equals(other: Any?): Boolean {
        if (this === other) return true
        if (other !is AppDateTime) return false
        if (zonedDateTime != other.zonedDateTime) return false
        return true
    }

    /**
     * 해시코드
     */
    override fun hashCode(): Int {
        return zonedDateTime.hashCode()
    }

    /**
     * 비교 기준
     */
    override fun compareTo(other: AppDateTime): Int {
        return this.zonedDateTime.compareTo(other.zonedDateTime)
    }

    /**
     * 디버깅 문자열
     */
    override fun toString(): String {
        return zonedDateTime.toString()
    }
}
```
- AppDateTime 클래스를 새로 만들어서, 내부적으로 ZonedDateTime 으로 저장해서 관리한다.
- 시간대 정보 등에 대한 중복 로직은 AppDateTime 한 곳에서 관리하게 한다.
- 타입 변환도 AppDateTime이 모두 담당한다.
  - LocalDateTime > AppDateTime > ZonedDateTime, Instant
  - ZonedDateTime > AppDateTime > LocalDateTime, Instant
  - Instant > AppDateTime > LocalDateTime, ZonedDateTime

