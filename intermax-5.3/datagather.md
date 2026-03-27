# DataGather

<details>

<summary><strong>xview_summary_min_xx 테이블 관련 가이드 문서</strong></summary>



DataGather 옵션 중 \
summary\_xview\_save\_minutes\_onoff 옵션이 있는데, **트랜잭션 모니터 관련 기능 동작 함**

***

### ■ summary\_xview\_save\_minutes\_onoff&#x20;

값 타입 : boolean \
기본 값 : false \
적용 범위 : M / S \
\[상세] \
master 에서 true 시 xview 관련 테이블 create / truncate slave 에서 true 시 xview 관련 테이블에 데이터 로깅

***

### ■ \<summary\_xview\_save\_minutes\_onoff> true / false 별 동작

1. **M / S 둘 다 true 일 때** \
   Master - xview 관련 테이블 생성 및 삭제 진행 (디스크 관리 가능)\
   Slave - xview 관련 테이블에 데이터 로깅 됨\
   \= xview 관련 테이블 생성 되고 데이터도 로깅됨, truncate 기능도 동작하여 자동으로 테이블 정리해줌
2. **M / S 둘 다 false 일 때** \
   Master - xview 관련 테이블 생성 및 삭제 되지 않음 \
   Slave - xview 관련 테이블에 데이터 로깅 되지 않음 \
   \= xview 관련 테이블 생성이 되어있지 않고 데이터 로깅도 되지 않아, 새로고침 시 기존 점 데이터는 사라지고 새로고침 된 시점에 점 데이터부터 나타남

※ 해당 옵션 사용 시 M / S 모두 boolean 값 동일 하게 사용 권장 (M 가 true 면 S 도 true)

***

### ■ xview\_summary\_min\_xx (숫자 구하는 공식) <br>

ex) \
현재 시간이 10시 10분이라고 한다면

* 10시 \* 6 = 60
* 10분 은 1 60 + 1 = xview\_summary\_min\_61 테이블이 됨

현재 시간이 14시 35분이라면&#x20;

* 14시 x 6 = 84&#x20;
* 35분 은 3 84 + 3 \
  \= xview\_summary\_min\_87 테이블이 됨

</details>

<details>

<summary><strong>RTM '힙메모리 사용률(%)' 데이터 수집 확인</strong></summary>

🟦 RTM > '힙 메모리 사용률(%)'은 수집된 was\_stat 데이터 중 'jvm\_heap\_size, jvm\_free\_heap, jvm\_max\_heap'들을 계산해서 전달되는 값이다.&#x20;

🟦 '힙 메모리 사용률(%)' 값은 게더의 옵션에 따라서 계산식이 달라진다.&#x20;

🟦 '힙 메모리 사용률(%)' 값에 대한 문의가 있을 시 아래 옵션에 따라 값이 많이 차이 나므로 해당 옵션 값을 확인해볼 필요가 있다.

✅ **옵션명** : jvm\_ratio\_type \
✅ **값 타입** : String \
✅ **기본 값** : jvm\_max\_heap \
✅ **적용 범위** : S \
✅ **입력 값** : jvm\_max\_heap or jvm\_heap\_size \
✅ jvm\_max\_heap 적용 시 계산식 : jvm\_heap\_usage 값을 jvm\_heap\_size - jvm\_free\_heap / jvm\_max\_heap 으로 계산 \
✅ jvm\_heap\_size 적용 시 계산식 : jvm\_heap\_usage 값을 jvm\_heap\_size - jvm\_free\_heap / jvm\_heap\_sze 으로 계산



*   계산된 값은 was\_stat 패킷 중 'JVM\_HEAP\_USAGE' 값으로 전달되어 화면에 표시된다. \
    (첨부 그림 참고)

    <figure><img src="../.gitbook/assets/image (358).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../.gitbook/assets/image (360).png" alt=""><figcaption></figcaption></figure>


* 참고링크

[https://doc.clickup.com/25540965/d/h/rbeb5-39565/107271ef90e2e7e/rbeb5-228323](https://doc.clickup.com/25540965/d/h/rbeb5-39565/107271ef90e2e7e/rbeb5-228323)

</details>

<details>

<summary><strong>예외트랜잭션을 업무트랜잭션과 맵핑 후 알람발생 및 sms 연동 가이드</strong></summary>

### \[확인방법]

1.  sms.xml의 p$description$ 파라미터 추가 (업무명이 추가되어야할 파라미터)

    <figure><img src="../.gitbook/assets/image (367).png" alt=""><figcaption></figcaption></figure>
2.  config에서 업무트랜잭션명 설정

    <figure><img src="../.gitbook/assets/image (368).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../.gitbook/assets/image (369).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../.gitbook/assets/image (370).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../.gitbook/assets/image (371).png" alt=""><figcaption></figcaption></figure>
3.  config에서 예외 알람 설정

    <figure><img src="../.gitbook/assets/image (373).png" alt=""><figcaption></figcaption></figure>
4. SMS맵핑연동 사용자 설정
5. DG슬레이브에 txn\_load\_list 옵션 true로 설정&#x20;

5-1.  \[2024-04-16 11:32:29]\[INFO ]\[jdg.server.resources.XmTxnLoad] Transaction List. \
&#x20;        processed=185, elapsed=55 로그 확인

6. 트랜잭션 발생 후 xapm\_alert\_history 테이블에 Alert Type 컬럼은 'Exception Alert' 의 확인과 Description 컬럼은 \[업무명]트랜잭션명으로 데이터 insert됨을 확인함.
7. xm\_sms\_test 테이블에도 알람 발생 시 데이터가 들어옴을 확인

</details>

<details>

<summary><strong>AutoScale 4번 사용 중 DGM에 해당 로그 발생 시 조치 방법</strong></summary>

AutoScale=4 번 사용 중 DataGather\_Master 에 아래와 같은 로그가 찍힌 다면

■ 로그 내용

{% code overflow="wrap" %}
```
remove was id Socket Error
org.postgresql.util.PSQLException: ERROR: more than one row returned by a subquery used as an expression
 Where : SQL statement "delete FROM XAPM_HOST_INFO WHERE host_name = (select distinct host_name from xapm_agent_info where server_id = v_id)"
```
{% endcode %}

* 같은 server\_id 에 host\_name이 2개 이상 들어가서, 쿼리에서 무엇을 삭제 해야 할 지 모르기 때문에 발생한 이슈

***

■조치 방법 해당 로그 발생 시 조치 방법으로 프로시저 중 "remove\_auto\_id" 가 있는데 \
이 프로시저에서

{% code overflow="wrap" %}
```
delete FROM XAPM_HOST_INFO WHERE host_name = (select distinct host_name from xapm_agent_info where server_id = v_id);

delete from xapm_alert_group_info where group_name = (select distinct host_name from xapm_agent_info where server_id = v_id);

delete FROM XAPM_AGENT_INFO WHERE host_name = (select distinct host_name from xapm_agent_info where server_id = v_id);
```
{% endcode %}

위 내용을 아래와 같이 변경해주면 해결할 수 있음

{% code overflow="wrap" %}
```
delete FROM XAPM_HOST_INFO WHERE host_name in (select distinct host_name from xapm_agent_info where server_id = v_id);

delete from xapm_alert_group_info where group_name = (select distinct host_name from xapm_agent_info where server_id = v_id);

delete FROM XAPM_AGENT_INFO WHERE host_name in (select distinct host_name from xapm_agent_info where server_id = v_id);
```
{% endcode %}

***

■기타 사항

* 동일 Error 이지만 xapm\_alert\_group\_info 테이블에서 발생하는 이슈라면

{% code overflow="wrap" %}
```
# delete from xapm_alert_group_info where group_name = (select distinct host_name from xapm_agent_info where server_id = v_id);
```
{% endcode %}

해당 부분은 주석처리 해줘도 무방

</details>

<details>

<summary><strong>파티션 생성 및 삭제</strong></summary>

## 1. 기본 정보

Master DG에서 매일 00:00 생성/ 오전 3시 삭제

DGM 기동 시 파티션 확인 및 없으면 생성

\------------ Master Gather 로그 확인 ----------------------------------------------

```
23 00:00:04.480 [CREATE PARTITION] New Partition Created. 
23 00:00:04.480 [CHECK PARTITION] DAILY PARTITION CREATED, Last Partitioned Day : 23 el=4232
                         ......................
23 03:36:15.568 [DROP PARTITION] Partition Dropped. el=15155Copy
```

## 2. 파티션 삭제 시간 변경 (2018년 8월 이후 버전 부터 적용)

#### 1) Master Gather의 DGServer.xml에서 아래 옵션 설정 (예시 : 10:30분 수행)

```
         <use_partition_time_fix>true</use_partition_time_fix>
         <partition_hour>10</partition_hour>
         <partition_min>30</partition_min>Copy
```

#### 2) DGM 재시작

## 3. 보관 주기 변경

*   환경설정 > 저장DB 설정 > 파티션 매니저

    <div align="left"><figure><img src="../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure></div>

## 4. 파티션 수동 생성

#### 1) PG

psql또는 pgadmin으로 PG접속 후 다음 쿼리를 수행하면 됩니다.

```
        select xapm_partition_create();
        select xapm_partition_function_create();Copy
```

참고

* select xapm\_partition\_create();\
  -> 테이블 생성
* select xapm\_partition\_function\_create();\
  -> data가 날짜 별로 들어갈 수 있도록 트리거 만들어 주는 역할

#### 2) Oracle

sql develop 접속해서 아래 쿼리 실행

```
    exec xapm_partition_create;Copy
```

기타 tool (exe : DBeaver)에서는 아래 쿼리 실행

```
    begin xapm_partition_create; 
    end;
```



## 5. 파티션 수동 삭제

#### 1) PG

psql또는 pgadmin으로 PG접속 후 다음 쿼리를 수행하면 됩니다.

```
    select * from xapm_partition_drop();Copy
```

#### 2) Oracle

sql develop 접속해서 아래 쿼리 실행

```
    exec xapm_partition_drop;Copy
```

기타 tool (exe : DBeaver)에서는 아래 쿼리 실행

```
    begin xapm_partition_drop; 
    end;
```

</details>
