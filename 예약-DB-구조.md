# 예약 DB 구조

확인일: 2026-11-12. 프로젝트에 설정된 MariaDB의 SHOW CREATE TABLE 결과를 기준으로 정리했습니다. DB 접속 정보나 사용자 데이터는 포함하지 않습니다.

## 1. 관계도 (ERD)

아래 관계는 실제 외래 키 기준입니다. users는 예약 기능이 참조하는 사용자 테이블이며, 사용자 테이블 전체 컬럼은 생략했습니다.

```mermaid
erDiagram
    reservation_event ||--o{ reservation_event_day : has
    reservation_event ||--o{ reservation_booth : has
    reservation_booth ||--o{ reservation_booth_occupancy : occupied
    reservation_event_day ||--o{ reservation_booth_occupancy : scheduled
    users ||--o{ reservation_booth_occupancy : photographer
    reservation_booth_occupancy ||--o{ reservation_reserve : receives
    users ||--o{ reservation_reserve : cosplayer
    reservation_reserve ||--o{ reservation_slot : locks
    reservation_booth_occupancy ||--o{ reservation_slot : occupies
    users ||--o{ reservation_slot : holds
    reservation_event {
        bigint EVENT_ID PK
        varchar EVENT_NAME
        varchar LOCATION
    }
    reservation_event_day {
        bigint EVENT_DAY_ID PK
        bigint EVENT_ID FK
        date EVENT_DATE
        time OPEN_TIME
        time CLOSE_TIME
    }
    reservation_booth {
        bigint BOOTH_ID PK
        bigint EVENT_ID FK
        varchar BOOTH_NAME
        int POSITION_ROW
        int POSITION_COL
    }
    reservation_booth_occupancy {
        bigint OCCUPANCY_ID PK
        bigint BOOTH_ID FK
        bigint EVENT_DAY_ID FK
        bigint USER_ID FK
        date OCCUPANCY_DATE
    }
    reservation_reserve {
        bigint RESERVATION_ID PK
        bigint OCCUPANCY_ID FK
        bigint USER_ID FK
        datetime START_TIME
        datetime END_TIME
        varchar STATUS
    }
    reservation_slot {
        bigint SLOT_ID PK
        bigint RESERVATION_ID FK
        bigint OCCUPANCY_ID FK
        bigint USER_ID FK
        datetime SLOT_START
    }
    users {
        bigint USER_ID PK
    }
```

관계도에서 부모 한 건에 자식이 0건 이상 연결될 수 있음을 표시했습니다. 필수 외래 키로 연결된 자식은 부모 한 건을 참조합니다.

## 2. reservation_event — 행사

| 컬럼 | DB 타입 | 필수 | 역할 / 기본값 |
| --- | --- | --- | --- |
| EVENT_ID | BIGINT | O | PK, AUTO_INCREMENT |
| EVENT_NAME | VARCHAR(100) | O | 행사 이름 |
| LOCATION | VARCHAR(255) | O | 장소 |
| DELETE_YN | CHAR(1) | O | 논리 삭제 여부, 기본 N |
| CREATE_DT | DATETIME | O | 기본 등록 시각 |
| UPDATE_DT | DATETIME | O | 기본 등록 시각, 수정 시 자동 갱신 |

행사별 승인 모드 컬럼은 아직 없습니다. 행사 등록 시 행사 번호를 생성한 뒤 운영일과 부스에 연결합니다.

## 3. reservation_event_day — 행사 운영일

| 컬럼 | DB 타입 | 필수 | 역할 |
| --- | --- | --- | --- |
| EVENT_DAY_ID | BIGINT | O | PK, AUTO_INCREMENT |
| EVENT_ID | BIGINT | O | FK → reservation_event.EVENT_ID |
| EVENT_DATE | DATE | O | 운영 날짜 |
| OPEN_TIME | TIME | O | 운영 시작 시각 |
| CLOSE_TIME | TIME | O | 운영 종료 시각 |

- UNIQUE(EVENT_ID, EVENT_DATE): 같은 행사의 같은 날짜는 한 건만 등록합니다.
- CHECK: 00:00:00 ≤ OPEN_TIME < CLOSE_TIME < 24:00:00. 자정을 넘기는 운영이나 24:00 종료는 현재 허용하지 않습니다.
- 날짜마다 운영 시간을 다르게 설정할 수 있습니다.
- 이 테이블에는 DELETE_YN, CREATE_DT, UPDATE_DT 컬럼이 없습니다.

## 4. reservation_booth — 부스

| 컬럼 | DB 타입 | 필수 | 역할 / 기본값 |
| --- | --- | --- | --- |
| BOOTH_ID | BIGINT | O | PK, AUTO_INCREMENT |
| BOOTH_NAME | VARCHAR(50) | O | 부스 이름 |
| DELETE_YN | CHAR(1) | O | 논리 삭제 여부, 기본 N |
| IS_USING | CHAR(1) | O | 기존 사용 여부 필드, 기본 N. 세부 업무 의미는 확정 필요 |
| EVENT_ID | BIGINT | O | FK → reservation_event.EVENT_ID |
| POSITION_ROW | INT | O | 배치 행, 1 이상 |
| POSITION_COL | INT | O | 배치 열, 1 이상 |

- UNIQUE(EVENT_ID, POSITION_ROW, POSITION_COL): 행사 내 같은 좌표 중복 방지.
- CHECK: 행·열 모두 1 이상.
- 부스 수는 해당 행사의 부스 행 개수로 계산할 수 있습니다.
- 부스에는 고정 사진사 번호를 저장하지 않습니다. 사진사는 날짜별 점유에서 결정됩니다.

## 5. reservation_booth_occupancy — 사진사의 하루 점유

| 컬럼 | DB 타입 | 필수 | 역할 / 기본값 |
| --- | --- | --- | --- |
| OCCUPANCY_ID | BIGINT | O | PK, AUTO_INCREMENT |
| BOOTH_ID | BIGINT | O | FK → reservation_booth.BOOTH_ID |
| USER_ID | BIGINT | O | FK → users.USER_ID. 점유 사진사 |
| OCCUPANCY_DATE | DATE | O | 점유 날짜 |
| DELETE_YN | CHAR(1) | O | 논리 삭제 여부, 기본 N |
| EVENT_DAY_ID | BIGINT | O | FK → reservation_event_day.EVENT_DAY_ID |

- UNIQUE(BOOTH_ID, OCCUPANCY_DATE): 부스는 같은 날 한 번만 점유.
- UNIQUE(USER_ID, OCCUPANCY_DATE): 사진사는 같은 날 부스 하나만 점유. 행사 구분 없이 날짜 기준.
- 외래 키만으로 사진사 역할, 점유 날짜와 행사 날짜 일치, 부스와 운영일의 행사 일치까지 보장하지 않습니다.
- DELETE_YN을 Y로 바꿔도 UNIQUE는 유지됩니다. 재점유 정책은 추가 설계가 필요합니다.

**현재 이 테이블에는 STATUS, 관리자 처리 정보가 없습니다.** 관리자 승인 및 자동 승인 지원은 아래 추가 예정 항목을 참고합니다.

## 6. reservation_reserve — 코스어의 촬영 예약

| 컬럼 | DB 타입 | 필수 | 역할 / 기본값 |
| --- | --- | --- | --- |
| RESERVATION_ID | BIGINT | O | PK, AUTO_INCREMENT |
| OCCUPANCY_ID | BIGINT | O | FK → reservation_booth_occupancy.OCCUPANCY_ID |
| USER_ID | BIGINT | O | FK → users.USER_ID. 신청한 코스어 |
| START_TIME | DATETIME | O | 촬영 시작 날짜·시각 |
| END_TIME | DATETIME | O | 촬영 종료 날짜·시각 |
| IS_ACTIVATING | CHAR(1) | O | 기존 활성 여부 필드, 기본 N. STATUS와 동일하다고 가정하지 않음 |
| DELETE_YN | CHAR(1) | O | 논리 삭제 여부, 기본 N |
| STATUS | VARCHAR(20) | O | 기본 PENDING, 허용값 PENDING / ACCEPTED / REJECTED |

- CHECK: 시작 < 종료, 촬영 길이는 정확히 30분 또는 60분.
- CHECK: 시작 시각의 분은 0 또는 30, 초는 0.
- 인덱스: USER_ID, (OCCUPANCY_ID, START_TIME).
- DATETIME 자체에 날짜가 포함되므로 별도 예약 DATE 컬럼은 없습니다.
- 부스는 점유를 통해, 사용자 이름은 users를 통해 JOIN으로 조회합니다.
- 현재 CREATE_DT, UPDATE_DT, 처리 시각 컬럼은 없습니다. 신청 시각 표시와 내역 정렬을 위해 추가 검토합니다.

## 7. reservation_slot — 현재 선점 중인 30분 구간

| 컬럼 | DB 타입 | 필수 | 역할 |
| --- | --- | --- | --- |
| SLOT_ID | BIGINT | O | PK, AUTO_INCREMENT |
| RESERVATION_ID | BIGINT | O | FK → reservation_reserve.RESERVATION_ID |
| OCCUPANCY_ID | BIGINT | O | FK → reservation_booth_occupancy.OCCUPANCY_ID |
| USER_ID | BIGINT | O | FK → users.USER_ID. 코스어 |
| SLOT_START | DATETIME | O | 날짜를 포함한 슬롯 시작 시각 |

- UNIQUE(OCCUPANCY_ID, SLOT_START): 같은 점유의 같은 시간 중복 방지.
- UNIQUE(USER_ID, SLOT_START): 코스어의 같은 시간 중복 방지.
- CHECK: 시작 시각의 분은 0 또는 30, 초는 0.
- 예약 30분은 1행, 60분은 2행을 저장합니다.
- 대기·수락에서는 유지하고 거절 시 해당 예약의 슬롯을 삭제하는 설계입니다. 등록·삭제 로직은 별도 구현이 필요합니다.
- 슬롯의 사용자·점유가 연결된 예약의 값과 같은지, 슬롯이 예약 범위 안에 있고 누락되지 않았는지는 개별 외래 키만으로 보장되지 않습니다.

## 8. 예약 내역과 변경 이력의 차이

현재 요구인 '본인이 신청한/신청받은 예약과 최신 상태'는 예약 테이블을 JOIN해서 조회할 수 있습니다. 별도 이력 테이블이 반드시 필요한 것은 아닙니다.

| 화면 | 조회 기준 |
| --- | --- |
| 코스어 마이페이지 | 예약 USER_ID = 로그인 사용자 |
| 사진사 마이페이지 | 점유 USER_ID = 로그인 사용자 |
| 관리자 예약 내역 | 전체 예약과 조건 검색. 관리자 권한 확인 필요 |

반면 누가 언제 상태를 바꿨는지 모든 변경 과정을 보존하려면 상태 변경 이력 테이블을 별도로 검토합니다. '목록에 최신 상태 표시'와 '모든 변경 이벤트 기록'은 다른 요구입니다.
상태 변경 후 프론트 재조회 등 갱신 처리가 있어야 최신 상태가 보입니다. 이력 테이블 자체가 실시간 갱신을 제공하지는 않습니다.

## 9. 추가 예정 설계 — 현재 DB 미반영

- 사진사 점유의 STATUS(PENDING / ACCEPTED / REJECTED).
- 점유 승인·거절 처리 관리자 번호, 처리 시각, 거절 사유.
- 자동 승인 / 관리자 승인 설정. 설정 단위를 행사·운영일·부스 중 어디로 할지는 확정 필요.
- 승인된 점유에만 코스어 촬영 신청을 허용하는 정책.
- 대기 점유가 부스를 선점하는지와 거절/취소 후 재점유 방식.
- 예약 CREATE_DT, UPDATE_DT 및 필요시 상태 처리 시각.
- 취소 상태, 대기 만료, 점유 취소 시 기존 예약 처리 정책.

업무 규칙 변경은 문서에 적는 것과 DB/API에 구현하는 것을 구분합니다. 이 문서 작성 중 DB를 변경하지 않았습니다.

## 10. Java 타입 대응

| SQL | Java |
| --- | --- |
| BIGINT | Long |
| DATE | LocalDate |
| TIME | LocalTime |
| DATETIME | LocalDateTime |
| CHAR(1) Y/N | String 또는 명시적인 boolean 변환 |

관련 문서: [예약 개념과 용어](예약-개념)
