# Database

<details>

<summary><strong>InterMax5.4 Job Scheduler 사용 가이드</strong></summary>

```
INSERT INTO intermax.XAPM_JOB_SCHEDULE
(
  SCHEDULE_ID,         --스케쥴 아이디 등록
  SCHEDULE_NAME,       --스케쥴 명
  ENABLE,               --스케쥴 사용 유/무
  FREQ_TYPE,            --스케쥴 타입 (1,4로 나눠지며 1은 특정 날짜 발생 / 4는 주기적인 발생을 설정할 때 사용)
  FREQ_INTERVAL,        --스케쥴 일자 주기 (FREQ_TYPE이 1이면 0값 사용, FREQ_TYPE값이 4이면 해당 값으로 발생 주기를 설정 ex) 값이 4면 4일 마다 발생)
  FREQ_SUBDAY_TYPE,     --스케쥴 주기 타입 (1,4로 나눠지며 1은 특정 날짜 발생 / 4는 주기적인 발생을 설정할 때 사용)
  FREQ_SUBDAY_INTERVAL, --스케쥴 분 단위 인터벌 (FREQ_SUBDAY_TYPE이 1이면 0값 사용, FREQ_SUBDAY_TYPE값이 4이면 해당 값으로 발생 주기를 설정 ex) 값이 4면 4분 마다 발생)
  FREQ_RELATIVE_INTERVAL --현재 사용되지 않는 옵션
  FREQ_RECURRENCE_FACTOR -- 현재 사용되지 않는 옵션
  ACTIVE_START_DATE,    --스케쥴 시작 일자
  ACTIVE_END_DATE,      --스케쥴 종료 일자
  ACTIVE_START_TIME,    --스케쥴 작동 시간
  ACTIVE_END_TIME,      --스케쥴 종료 시간
  MODIFIED_TIME,        --스케쥴 등록 / 수정 시간
  DESCRIPTION           -- 스케쥴 설명 
 )
VALUES ( 
 1, -- 고유의 ID 값 (Int)
 '매일 10분 간격 동작',
 1, -- ENABLE (사용 유무 1-사용 or 0-미사용)
 4, --freq_type 
 1, --freq_interval
 4, --freq_subday_type
 10, --freq_subday_interval 스케쥴 실행 주기 ( 1분 설정시 , 1 )
 NULL,
 NULL,
 20241212, --스케쥴 시작 일자
 99991231, --스케쥴 종료 일자(yyyy, 9999설정시 무한)
 000000, --스케쥴 시작 시간
 235959, --스케쥴 종료 시간
 now(),
 '매일 10분 간격으로 발생합니다. 일정은 2024년 12월 12일부터 사용됩니다.'
 );



▶ JOB 등록 테이블
 INSERT INTO XAPM_JOB_QUERY
 (
  JOB_ID, -- JOB ID 등록
  JOB_NAME, -- JOB Name 등록
  SCHEDULE_ID, -- 해당 JOB을 실행할 Schedule ID를 입력 (XAPM_JOB_SCHEDULE 테이블 참조)
  ENABLE, -- 사용 유무 1사용 or 0미사용
  QUERY, -- 실행할 쿼리문
  QUERY_TIMEOUT, -- 쿼리 타임 아웃 설정 - 초 단위 (0일 경우 타임아웃 없음)
  DESCRIPTION -- JOB 설명
)  

VALUES (
  1, -- 고유한 JOB ID 입력
  'JOB_TEST() 호출',
  1, --해당 잡이 실행될 스케쥴 아이디
  1, --사용 유/무
  'SELECT 1;', --호출할 쿼리 작성 ( 일반 쿼리도 사용 가능, EX) INSERT INTO... / UPDATE BLABLA... )
  0, --(쿼리타임아웃 설정)
  '매일 10분 간격으로, JOB_TEST() 펑션 호출'
)



▶ 잡 스케줄러 실행 기록 테이블
SELECT * FROM XAPM_JOB_HISTORY 
→ 해당 테이블 조회시 실행되었던 스케쥴의 기록을 확인 가능

---------------------------------------------------------------------------
▶ 잡 스케줄러 예시
EX) 매일 특정 시간에 한번 씩만 발생하고 싶을 경우

ACTIVE_START_TIME이 될 때마다 매일 한 번씩 발생

INSERT INTO intermax.XAPM_JOB_SCHEDULE
(
  SCHEDULE_ID,         --스케쥴 아이디 등록
  SCHEDULE_NAME,       --스케쥴 명
  ENABLE,               --스케쥴 사용 유/무
  FREQ_TYPE,            --스케쥴 타입 (1,4로 나눠지며 1은 특정 날짜 발생 / 4는 주기적인 발생을 설정할 때 사용)
  FREQ_INTERVAL,        --스케쥴 일자 주기 (FREQ_TYPE이 1이면 0값 사용, FREQ_TYPE값이 4이면 해당 값으로 발생 주기를 설정 ex) 값이 4면 4일 마다 발생)
  FREQ_SUBDAY_TYPE,     --스케쥴 주기 타입 (1,4로 나눠지며 1은 특정 날짜 발생 / 4는 주기적인 발생을 설정할 때 사용)
  FREQ_SUBDAY_INTERVAL, --스케쥴 분 단위 인터벌 (FREQ_SUBDAY_TYPE이 1이면 0값 사용, FREQ_SUBDAY_TYPE값이 4이면 해당 값으로 발생 주기를 설정 ex) 값이 4면 4분 마다 발생)
  FREQ_RELATIVE_INTERVAL --현재 사용되지 않는 옵션
  FREQ_RECURRENCE_FACTOR -- 현재 사용되지 않는 옵션
  ACTIVE_START_DATE,    --스케쥴 시작 일자
  ACTIVE_END_DATE,      --스케쥴 종료 일자
  ACTIVE_START_TIME,    --스케쥴 작동 시간
  ACTIVE_END_TIME,      --스케쥴 종료 시간
  MODIFIED_TIME,        --스케쥴 등록 / 수정 시간
  DESCRIPTION           -- 스케쥴 설명 
 )
VALUES ( 
 1, -- 고유의 ID 값 (Int)
 '매일 03시 동작',
 1, -- ENABLE (사용 유무 1-사용 or 0-미사용)
 4, --freq_type 
 1, --freq_interval
 1, --freq_subday_type
 0, --freq_subday-interval스케쥴 실행 주기 ( 1분 설정시 , 1 )
 NULL,
 NULL,
 20241212, --스케쥴 시작 일자
 99991231, --스케쥴 종료 일자(yyyy, 9999설정시 무한)
 030000, --스케쥴 시작 시간
 235959, --스케쥴 종료 시간
 now(),
 '매일 03시00분00초에 수행됩니다'
 );
```

</details>

