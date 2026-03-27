# 공통(1)

<details>

<summary><strong>Intermax 5.3 과 5.4 에 자동 발급 설정 스펙</strong></summary>

## ❗ intermax 5.3 에서 자동 발급 설정 동작

1. xapm\_auto\_scale\_cfg 테이블에서 range 값 설정을 위해 cfg\_key , cfg\_type , cfg\_value 수동으로 설정
2. scale in 시 was id 가 할당 되는데, 여러개의 agent 중 down 되어서 server 에서 삭제 된 에이전트부터 재할당 됨 ex) 101, 102, 103, 104 에이전트 중, 여기서 101, 102 pod가 down 되어서 server 에서 삭제 됨 그 상태에서 신규 pod 가 기동되면 range\_key 에서 빠진 숫자부터 할당해주기 때문에 101, 102 에이전트로 재할당&#x20;

\==========================================================

## ❗ intermax 5.4 에서 자동 발급 설정 동작

1. Select 메뉴 > 환경 설정 > 자동 발급 설정에서 키 이름, start Value, End Value 설정
2. 5.4 에서는 설정 시간 내 재연결 유지 시간값이 있는데 그 사이 동일한 설정값으로 붙지 않으면 항상 아이디를 마지막 발급한 값 + 1 로 하게 변경 ex) 101, 102, 103, 104 에이전트 중 101, 102 에이전트가 down 되어서 server 에서 삭제 된 후 신규 pod 기동 시 105, 1 06번 에이전트로 할당 됨
3. End Value 로 범위 끝까지 할당받고 신규로 할당 받을 시에는 다시 Start Value 로 지정한 범위의 숫자를 할당 받음 (여기서 기동되어 있던 숫자는 피해서 할당 받음) ex) 범위가 6000 \~ 6100 인데 End Value 6100 번까지 할당을 받았다면, 새로 pod 기동 시 6000 번으로 할당 받는데, 여기서 6002번 에이전트가 남아있었다면, 할당 시 6000, 6001 다음 6003 으로 할당  ========================================================

\#autoscale #오토스케일 #자동 발급 설정 #XAPM\_AUTO\_SCALE\_CFG

</details>

<details>

<summary><strong>timezone에 따른 모니터 시간 축 , 점 차트, txn_detail 로깅 기준</strong></summary>



### 1. 트랜잭션 모니터와 점 차트의 경우에는 에이전트가 설치된 서버의 timezone 값을 가지고 표현 하게 됨

### 2. 트랜잭션 모니터를 드래그 해서 출력되는 그리드 데이터는 txn\_detail 테이블을 참조하게 되는대 해당 테이블의 데이터 로깅은 수집서버가 설치된 서버의 timezone을 따라가게 됨



ex) 1개의 수집서버에 2개 이상의 타임존 에이전트가 존재할 경우 아래와 같이 가정&#x20;

* a서버 timezone: 300
* b서버 timezone: 540&#x20;
* gather서버 timezone: 540

1. 두 서버를 한 서비스에 구성시 : 트랜잭션 모니터는 b서버의 시간 축으로 이동되며, 점 차트는 모두 찍히나 a서버 쪽은 앞 쪽 시간대이기에 확인 불가, 드래그하여 데이터 확인 시에는 a,b 서버에서 보낸 트랜잭션 모두 확인 가능(a 서버의 트랜잭션은 수집서버 timezone 기준으로 로깅되어 있음)



2. agent의 timezone 별로 서비스 구성시 : a서버 에이전트 서비스의 경우 트랜잭션 모니터 시간 축, 점 차트는 a서버 기준으로 보여지며 드래그 했을 시에는 아무런 데이터가 나오지 않는다. (수집서버 timezone 시간대로 로깅되어 있음) b서버 에이전트 서비스의 경우 트랜잭션 모니터 시간축, 점 차트 모두 b서버 기준으로 보여지며, 드래그 했을 시 정상적으로 데이터가 출력된다.

***

* 해당 FAQ 작성 기준 ws\_info 테이블에는 timezone 컬럼에 값이 들어가지 않는 버그가 있어서 수동으로 update 처리시 임시 조치 가능
* 수집서버의 timezone 변경 시 gather 재기동이 필요

\#타임존 #server\_time #글로벌

</details>

<details>

<summary><strong>mod_imx 연동 설정 후 nginx 구동 안될때 'IMXWsmjIP'</strong></summary>

* 모듈 버전:  mod\_imx(공통)



1. include imx\_mod.conf 가 nginx.conf의 http 영역 안에 설정이 들어 갔는지 확인
2. load\_module ${MODULE\_DIR}/ngx\_http\_imxmod\_module.so; nginx.conf의 http영역밖에 설정이 들어 갔는지 확인

</details>

<details>

<summary><strong>tp 에이전트에서 SQLTEXT의 한글이 깨지는 문제 해결방법</strong></summary>

* 모듈 : Tpm\_23107001

#### tp 에이전트에서 쿼리의 한글이 깨질때 확인해봐야 할 명령어 및 옵션

1\.  tpm서버의 locale 명령어 확인&#x20;

1-1) EUC-KR일 경우 imx.prop의 SERVER\_CHARACTERSET\_USE=1 로 변경 \
1-2) ORACLE의 CHARACTERSET 확인 - KO16MSWIN949

2. 옵션 적용 후 SQLTEXT가 한글로 정상적으로 수집됨을 확인

(해당 옵션은 히든 옵션으로 수동으로 추가해줘야 하는 옵션임)

*

    <figure><img src=".gitbook/assets/image (203).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary><strong>nginx &#x3C;> tomcat 연동 설정</strong></summary>

* 모듈 버전 : nginx 1.25.3 <> tomcat9

nginx.conf 파일을 열어서 proxy\_pass http://(톰캣ip:port); 작성한다.

```
location / {
        proxy_pass http://localhost:8080;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
}
```

설정 후에 nginx를 재기동 해주고, nginx port로 웹브라우저에 접속 시 tomcat 접속화면이 나오게 되면 연동됨을 확인한다.

</details>

<details>

<summary><strong>RTM > Tmax 프레임 설명</strong></summary>

[https://doc.clickup.com/25540965/p/h/rbeb5-1114882/8743b6cb7c2285a](https://doc.clickup.com/25540965/p/h/rbeb5-1114882/8743b6cb7c2285a)

</details>

<details>

<summary><strong>RTM > WEB 프레임 설명</strong></summary>

[https://doc.clickup.com/25540965/p/h/rbeb5-1114782/a32d683e7b41114](https://doc.clickup.com/25540965/p/h/rbeb5-1114782/a32d683e7b41114)

</details>

<details>

<summary><strong>RTM > WAS 프레임 설명</strong></summary>

[https://doc.clickup.com/25540965/p/h/rbeb5-1114682/a0c70c39151db09](https://doc.clickup.com/25540965/p/h/rbeb5-1114682/a0c70c39151db09)

</details>

<details>

<summary><strong>[트랜잭션상세]프로시저 수동으로 실행</strong></summary>

## 1. 트랜잭션 경로 tid\_path\_etoe 구성

### 실행방법

* 트랜잭션 경로 tid\_path\_etoe 구성
*   실행방법 TID : 6689915098237173770&#x20;

    시작시간 : 2021-02-08 00:03:33

```
트랜잭션 경로 tid_path_etoe
구성


실행방법
TID  : 6689915098237173770
시작시간 : 2021-02-08 00:03:33
 BEGIN;
 
   SELECT tid_path_etoe(6689915098237173770, '2021-02-08 00:03:33', 'refcur', 'refcur2', 'refcur3', 'refcur4');
 
   FETCH ALL IN "refcur";
   FETCH ALL IN "refcur2";
   FETCH ALL IN "refcur3";  
   FETCH ALL IN "refcur4";
   COMMIT;
```

실행 예시

*

    <figure><img src=".gitbook/assets/image (197).png" alt=""><figcaption></figcaption></figure>
*

    <figure><img src=".gitbook/assets/image (201).png" alt=""><figcaption></figcaption></figure>

## 2. etoe 거래분석 etoe\_tid\_path&#x20;

구성 : etoe\_tid\_path(int8,varchar,recursor,refcursor)

### 실행방법

TID : 6689915098237173770&#x20;

시작시간 : 2022-11-04 13:53:00                                     \
종료시간 : 2022-11-04 13:53:20

```
begin;
select etoe_tid_path ('7277206110863491071',' 2022-11-04 13:53:00',' 2022-11-04
13:53:20','refcur', 'refcur2');

FETCH ALL IN "refcur";
FETCH ALL IN "refcur2";
COMMIT;
```

</details>

<details>

<summary><strong>업무 대시보드(그룹) 지표 설명</strong></summary>

*

    <figure><img src=".gitbook/assets/image (205).png" alt=""><figcaption></figcaption></figure>

### 1. 패킷 정보 (END\_BUSINESS\_VISITOR : 52202)

\[0] - time\
\[1] - visitor\_count \
\[2] - yesterday\_total\_txn\_count \
\[3] - today\_total\_txn\_count \
\[4] - total\_error\_count \
\[5] - total\_elapse\_time

### 2. data 수집 방식

1\) DG에서 수집

DGM 기동 시 아래 쿼리를 통해 거래 건수 집계 쿼리를 통해 어제값과 기동전 금일 수치를 메모리에 저장한 뒤 txn\_detail 패킷 기반으로 금일 수치와 예외 합산, 수행시간 합산

2\) 주의 사항

use\_business\_logic 옵션과 업무, 구간이 등록되어있지 않은 경우 \
합산 제외 DGS/DGM 재기동 시 수집 결과가 실제와 다르게 표시 될 수 있다.

3\) 쿼리

```
select to_char(time, 'YYYY-MM-DD') as time, count(*) as txn_end_count , sum("exception") as
sum_exception, sum(txn_elapse) as sum_txn_elapse , sum(txn_elapse_us) as
sum_txn_elapse_us from xapm_txn_detail
where time >= to_char(now() + cast('- 1 days' as interval) , 'YYYY-MM-DD')::timestamp
and time < now()
and business_id != 0
group by to_char(time, 'YYYY-MM-DD')
order by time
```

### 3. 지표 별 데이터 표현 방식

*   1\) 총 거래 건수(금일/어제)

    <div align="left"><figure><img src=".gitbook/assets/image (206).png" alt=""><figcaption></figcaption></figure></div>

받은 패킷 가공 없이 표시 (계산 X)&#x20;

data\[2] - yesterday\_total\_txn\_count data\[3] - today\_total\_txn\_count



*   2\) 방문자 수

    <div align="left"><figure><img src=".gitbook/assets/image (207).png" alt=""><figcaption></figcaption></figure></div>

받은 패킷 가공 없이 표시 (계산 X) data\[1] - visitor\_count

*   3\) 평균 처리시간(AVG)

    <div align="left"><figure><img src=".gitbook/assets/image (208).png" alt=""><figcaption></figcaption></figure></div>

받은 패킷을 아래 방식으로 계산&#x20;

data\[5]\_total\_elapse\_time / data\[3]\_today\_total\_txn\_count / 1000 소수점 2번째 자리까지 표기 / 단위 sec로 표현

*   4\) 가동률

    <div align="left"><figure><img src=".gitbook/assets/image (209).png" alt=""><figcaption></figcaption></figure></div>

WAS, TP, CD, TUX 전체 에이전트 개수 중 down 상태가 아닌 에이전트 개수의 비율connectCount / totalCount \* 100 소수점 2번째 자리까지 표기



<mark style="color:blue;">✔ 참고 down상태로 인지하는 항목들</mark> \ <mark style="color:blue;">downAlarms : \['Disconnected', 'Server Down', 'TP Down', 'API Down', 'Server Hang']</mark>

*   5\) 에러율

    <div align="left"><figure><img src=".gitbook/assets/image (210).png" alt=""><figcaption></figcaption></figure></div>

data\[4]\_total\_error\_count / data\[3]\_today\_total\_txn\_count 소수점 3번째 자리까지 표기



</details>

<details>

<summary><strong>TYPE_AUTOMATIC_WASID 옵션 사용한 type 3, 4 was_id 리스트 조회 쿼리</strong></summary>

*   xapm\_auto\_id\_info (autowasid 정보 테이블)

    <figure><img src=".gitbook/assets/image (211).png" alt=""><figcaption></figcaption></figure>
*   xapm\_option\_property (type 4의 WAS ID 범위설정)

    <figure><img src=".gitbook/assets/image (212).png" alt=""><figcaption></figcaption></figure>
*   xapm\_auto\_scale\_cfg (type 3의 WAS ID 범위설정)

    <div align="left"><figure><img src=".gitbook/assets/image (213).png" alt=""><figcaption></figcaption></figure></div>
* 조회 쿼리

<pre><code>select
    autowasid_type,was_id
from
<strong>    (
</strong>    select
        '3' as AUTOWASID_TYPE,
        server_id as was_id
    from
        xapm_auto_id_info
    where
        server_id >= (
        select
            cast(cfg_value as numeric)
        from
            xapm_auto_scale_cfg
        where
            cfg_type = 'start_id'
            and cfg_key =:id_cfg_text )
        and server_id &#x3C;= (
<strong>        select
</strong>            cast(cfg_value as numeric)
        from
            xapm_auto_scale_cfg
        where
            cfg_type = 'end_id'
            and cfg_key =:id_cfg_text)
        and platform_type = 3
<strong>    union all
</strong>        select
            '4' as AUTOWASID_TYPE,
            server_id as was_id
        from
            xapm_auto_id_info
        where
            server_id >= (
        select
            cast(option_value as numeric)
        from
            xapm_option_property
        where
            option_id = 'autoWasIDMin')
        and server_id &#x3C;= (
        select
            cast(option_value as numeric)
        from
            xapm_option_property
        where
<strong>            option_id = 'autoWasIDMax')
</strong>        and platform_type = 4
        and unm1 =:id_cfg_text ) auto_id
where
<strong>    cast(auto_id.AUTOWASID_TYPE as numeric)= cast(:id_type as numeric);
</strong></code></pre>

\[입력값]&#x20;

#### **id\_cfg\_text**&#x20;

type 3 일경우 xapm\_auto\_scale\_cfg의 cfg\_key 값 입력\
type 4 일경우 xapm\_auto\_id\_info 의 unm1 값 입력&#x20;

**id\_type**

id\_type 3,4 중에 선택하여 입력

*   쿼리 결과

    <figure><img src=".gitbook/assets/image (214).png" alt=""><figcaption></figcaption></figure>

※ 설정 필요 옵션 (JSPD)&#x20;

**TYPE\_AUTOMATIC\_WASID**

* 값 타입 : integer
* 기본값 : 0(미사용)
* 동적 적용여부 : 가능
* 설명&#x20;
  * 0 : 자동 발급 기능 비활성화
  * 1 : Kubernatis / OpenShift
  * 2 : AWS
  * 3 : On-premise(normal)
  * 4 : Auto Scale (지원 버전 : <mark style="color:red;">`21.05.20.08`</mark> 이상 버전)
*   이외의 값 설정 시 JSPD에 아래 로그 출력 후 동작하지 않는다.

    <figure><img src=".gitbook/assets/image (215).png" alt=""><figcaption></figcaption></figure>

**AUTOWASID\_DG\_KEY**

* 지원 버전 : <mark style="color:red;">`22.12.01.07`</mark> 이상 버전
* 값 타입 : string
* 기본값 : “”(미사용)
* 동적 적용여부 : 가능
* 설명 :&#x20;
  * 에이전트가 아닌 게더에서 WASID 발급 범위를 지정하기 위한 옵션이다.
  * <mark style="color:red;">`22.12.01.07`</mark> 이상 버전인 경우, <mark style="color:red;">`TYPE_AUTOMATIC_WASID`</mark> 옵션 3(normal) 설정 시에 동작한다.
  * xapm\_auto\_scale\_cfg 테이블에 key로 매핑되는 정보로 wasid를 발급받는다.
  * <mark style="color:red;">`23.03.07.09`</mark> 이상 버전인 경우, 기동 옵션으로 - <mark style="color:red;">`Dintermax.autowasid_dg_key=${DGKEY}`</mark> 로 설정 가능하다.
    * 설정 우선 순위는 기동옵션( <mark style="color:red;">`-Dintermax.autowasid_dg_key=${DGKEY}`</mark> ) > jspd.prop.ini 설정( <mark style="color:red;">`AUTOWASID_DG_KEY`</mark> ) 순이다.

</details>

<details>

<summary><strong>SVRGROUP 기준으로 hooking 대상 적용</strong></summary>

<mark style="color:red;">**Tmax Agent 230901.01 버전부터 지원**</mark>\
Tmax config 설정에서 SVRGROUP 에서 설정된 서버그룹명을 tmax 에이전트에서 설정함&#x20;

*   \[Tmax Config]

    <figure><img src=".gitbook/assets/image (216).png" alt=""><figcaption></figcaption></figure>



### **옵션 설정**&#x20;

**include\_svrgroup=**&#x20;

* include\_svrgroup=svg1 을 설정 후  기동하면 해당 1개 그룹만 모니터링
* include\_svrgroup=으로 빈값으로 설정 후 기동하면 서버 그룹 전체 모니터링&#x20;
* exclude\_process의 경우도 모니터링의 제외시킨 경우 다시 모니터링 하려면 재기동 했듯이 서버그 룹도 모니터링하다 제외 시킨 후 다시 모니터링하기 위해 추가하려면 재기동은 필요



*   **\[mxtpl.conf]**

    <div align="left"><figure><img src=".gitbook/assets/image (217).png" alt=""><figcaption></figcaption></figure></div>

### 후킹 적용 상태 확인 방법

#### 1. maps 정보를 통해서 확인

*   cat /proc/pid/maps |grep libmxtp

    <figure><img src=".gitbook/assets/image (218).png" alt=""><figcaption></figcaption></figure>

**※ include\_svrgroup에 설정이 되지 않아도 libmtpM.so는 할당이 됨**

#### 2. mxtpl.log를 통해서 확인

*

    <figure><img src=".gitbook/assets/image (219).png" alt=""><figcaption></figcaption></figure>

#### 3. xapm\_tp\_svr\_config 테이블에 해당되는 svrgroup에 포함되는 서버만 수집

*

    <div align="left"><figure><img src=".gitbook/assets/image (221).png" alt=""><figcaption></figcaption></figure></div>

xapm\_tp\_svr\_config

#### 4. 트랜잭션 발생 시 설정된 서버그룹내에 있는 서버의 서비스가 아닌 경우 트랜잭션 정보가 수집되지 않음 을 확인.

#### **1. 테스트 환경설정 \[Tmax Config] 설정**

*

    <figure><img src=".gitbook/assets/image (223).png" alt=""><figcaption></figcaption></figure>
*   svg1의 서버리스트

    <div align="left"><figure><img src=".gitbook/assets/image (224).png" alt=""><figcaption></figcaption></figure></div>
*   \[mxtpl.conf] 설정

    <div align="left"><figure><img src=".gitbook/assets/image (225).png" alt=""><figcaption></figcaption></figure></div>
*

    <div align="left"><figure><img src=".gitbook/assets/image (227).png" alt=""><figcaption></figcaption></figure></div>

**옵션 설명**

**include\_svrgroup =**

* include\_svrgroup=svg1 을 설정 후 • 기동하면 해당 1개 그룹만 모니터링
* include\_svrgroup=으로 빈값으로 설정 후 기동하면 서버 그룹 전체 모니터링
* exclude\_process의 경우도 모니터링의 제외시킨 경우 다시 모니터링 하려면 재기동 했듯이 서버그룹도 모니터링하다 제외 시킨 후 다시 모니터링하기 위해 추가하려면 재기동은 필요&#x20;

### **2. 후킹 적용 상태 확인**

#### 1. maps 정보를 통해서 확인

*   cat /proc/pid/maps |grep libmxtp

    <figure><img src=".gitbook/assets/image (228).png" alt=""><figcaption></figcaption></figure>

'**※ include\_svrgroup에 설정이 되지 않아도 libmtpM.so는 할당이 됨**

#### 2. xapm\_tp\_svr\_config 테이블에 해당되는 svrgroup에 대한 정보만 수집이 되는지 확인

*

    <div align="left"><figure><img src=".gitbook/assets/image (229).png" alt=""><figcaption></figcaption></figure></div>

3. 트랜잭션 발생 시 설정된 서버그룹내에 있는 서버의 서비스가 아닌 경우 트랜잭션 정보가 수집되지 않음 을 확인.



</details>

<details>

<summary><strong>종료된 process 트랜잭션의 수집</strong></summary>

<mark style="color:red;">**Tmax Agent 230601.03 버전부터 지원**</mark>

### 동작원리

*

    <figure><img src=".gitbook/assets/image (232).png" alt=""><figcaption></figcaption></figure>

1. tmax 트랜잭션이 발생 시 begin을 전송
2. 트랜잭션이 진행 중에 SQL 수집 정보 전송 (to TXN)
3. end 가 전송되어야 txn\_detail 정보가 생성됨
4. end 전송 전 프로세스가 종료 될 경우 GC(TXN 메모리 영역)에 위 1의 정보가 저장
5. 6분 간격으로 TXN의 GC(Garbage collection)을 실행하는데 이때 완료되지 못한 트랜잭션의 정보와 새 로운 기동된 프로세스의 pid를 비교하여 일치할 경우 해당 내용을 txn\_detail 정보로 전송 - 트랜잭션 조회 및 상세 화면에서 예외(에러) 정보를 확인 가능

</details>

<details>

<summary><strong>DB_ID 255 초과 시 초기화 방법</strong></summary>

### \[REPO : ORACLE]

1\. SELECT xapm\_db\_seq.NEXTVAL INTO v\_db\_id FROM DUAL;

SELECT xapm\_db\_seq.currval FROM dual

\-- 지금 시퀀스에서 만큼 빼기위해 설정 . ex> 현재 값이 10 이면 -10 해주기 위함.



만약 1번에서 에러 발생하는 경우 2번 부터 실행

maxvalue - minvalue 보다 작아야한다고 해서 아래 value -254값으로 변경



2\. alter sequence xapm\_db\_seq increment by -:value;

value -> 1에서 나온 결과.



\-- 위 설정 값 만큼 줄어 듬.

3\. select xapm\_db\_seq.nextval from dual



\-- 다시 시퀀스 증가값 1로 설정

4\. alter sequence xapm\_db\_seq increment by 1;

\-- 조회 결과 확인.

5\. select xapm\_db\_seq.currval from dual



6\. DG재기동



### \[REPO : PG]

1. 사전 작업\
   xapm\_was\_db\_info 테이블의 db\_id 컬럼의 데이터 확인
   1. &#x20;'0'인 경우\
      jspd가 db정보 못 읽어서 db\_addr을 0으로 주는 경우\
      -> 초기화로 해결되는 문제가 아님.
   2.  xapm\_was\_db\_info 테이블의 db\_id가 '-1'

       db\_id가 -1 : 255개 초과해서 DG에서 할당 못하는 경우

       -> 아래 절차 대로 수행

: 아래 절차 대로 수행

```
[주의사항]
19년 7월에 순차적으로 db_id따는 방식에서 빈값 찾아 넣는 방식으로 변경됐는데 
19년 7월 전에는 게더 시퀀스가 255를 넘어도 0,  jspd 가 db_addr 을 0으로 보내도 0Copy
```

1. xapm\_was\_db\_info에 was 정보들이 null 값인 데이터는 삭제
2. xapm\_db\_info의 max(db\_id)확인.
3. 시퀀스 초기화

예시 : 만약max(db\_id) 값이 16이면\
select setval('xapm\_db\_seq', 17); 17로 시퀀스 초기화를 해준다.

4. DG 재기동

</details>

<details>

<summary><strong>intermax 비밀번호 초기화 방법</strong></summary>

수집서버의 default 사용자인 intermax의 비밀번호를 잊어 버린 경우

화면에서 초기화 하는 방법은 현재 없기 때문에 repo 접속하여 직접 업데이트 해주어야 함.

{% code overflow="wrap" %}
```sql
UPDATE xapm_user_auth SET PASSWORD='5FC2CA6F085919F2F77626F1E280FAB9CC92B4EDC9EDC53AC6EEE3F72C5C508E869EE9D67A96D63986D14C1C2B82C35FF5F31494BEA831015424F59C96FFF664' 
WHERE LOGIN_ID='intermax'
```
{% endcode %}

</details>

<details>

<summary><strong>imxosm 미실행 또는 재기동 될 때</strong></summary>

### 1.  DG와접속이 되었는지 확인

DG와 접속이 안된 경우에는 imxosm이 재기동 된다.

### 2. 모니터링 대상 Process명을 확인

JAVA가 아닌 경우 별도 설정이 필요\
$JSPD\_HOME/cfg/agent의 imx.prop에서 WAS\_PROCESS\_NAME 옵션 설정 \
설정 예시 : 모니터링 대상 process명이 tomcat이 경우

*

    <div align="left"><figure><img src=".gitbook/assets/image (234).png" alt=""><figcaption></figcaption></figure></div>

### 3. $JSPD\_HOME/log/imx 폴더가 삭제되었는지 확인

간혹 log 파일을 삭제하다가 imx 폴더까지 삭제하는 경우가 있는데\
imx 폴더가 없으면 log 파일을 쓸 수 없어 osm이 실행되지 않음.\
<mark style="color:red;">**2019년 9월 이전 버전에서 발생 할 수 있다**</mark>



### 4. 다른 서버에 있던 파일을 복사해서 사용하는 경우 OS와 JDK bit가 달라 재기동 될 수 있습니다.

1. $JSPD\_HOME/data/agent 폴더의 common.immf 파일 삭제
2. $JSPD\_HOME/data/agent 폴더의 pid로 생성된 파일 삭제
3. $JSPD\_HOME/lib/imx 폴더의 imxosm, imxtxn, imxuts(있다면) 삭제

### 5. 쿠버네티스 POD 환경에서 모니터링 process 개수가 10개 미만일 경우 발생

InterMax\_Daemon\_2105.17 버전 부터 수정 \
고객사 : 삼성전자(GSBN)

### 6. SIGABRT 에러 발생하면서 imxosm 종료

레드마인 #2686 , #2716 \
20년 10월 이후 버전에서 수정\
문제로 의심되는 osm의 hostid 수집 로직을 기본으로 수집하지 않도록 설정을 추가하여 패치 전달

osm\_hostkey 는 중앙관리 sys\_hostkey + 옵션값으로 변경됩니다.

```
(imx.prop)
#default:0
#0: hostid 수집로직을 건너뜀, 1: 강제로 hostid 정보 수집
```

COLLECT\_OSM\_HOSTID=0

고객사 : SK하이닉스, 삼성전자



</details>

<details>

<summary><strong>sms 연계 안되는 경우 확인</strong></summary>

### 1. sms 연계 설정 확인

1. sms 수신자 (또는 그룹) 설정

*

    <figure><img src=".gitbook/assets/image (235).png" alt=""><figcaption></figcaption></figure>

2. sms 대상 설정 기본적으로 설정하지 않는다 \
   위 설정을 하는 경우 sms\_alert\_set 테이블에 데이터가 입력되고 \
   우선순위 적용 되므로 주의가 필요
3. sms 매핑 연동

*   sms 수신자와 앱 또는 Agent 목록 매핑이 되어 있는지 확인해야 한다

    <figure><img src=".gitbook/assets/image (237).png" alt=""><figcaption></figcaption></figure>

### 2. 스케쥴 매니저 확인

1. 등록된 sms 일정이 있는지 확인

*

    <div align="left"><figure><img src=".gitbook/assets/image (239).png" alt=""><figcaption></figcaption></figure></div>

2. sms 발송 스케줄 확인 (예 : 09:00 \~18:00 에만 sms 스케줄 설정 또는 전체 설정)

*

    <div align="left"><figure><img src=".gitbook/assets/image (240).png" alt=""><figcaption></figcaption></figure></div>

3. 알람 설정

*   알람 및 SMS 스케줄 설정이 되어 있는지 확인

    <figure><img src=".gitbook/assets/image (241).png" alt=""><figcaption></figcaption></figure>
* 알람이 발생해야 sms도 발송 됨

4. DG 설정

* DGServer\_M/svc 폴더에 sms.jar 파일이 있는지 확인
*   sms.xml 설정이 되어 있는지 확인

    <figure><img src=".gitbook/assets/image (242).png" alt=""><figcaption></figcaption></figure>

3. DG로그를 통한 확인

*   DGServer\_M/log 폴더에 smsjar\_날짜.log 파일 생성되고 내용 확인 가능

    <div align="left"><figure><img src=".gitbook/assets/image (243).png" alt=""><figcaption></figcaption></figure></div>

5. 발송 내용 확인

* 환경설정 > 이력확인 > 발송 이력

</details>

<details>

<summary><strong>Alert Level별 알람 설정 방법</strong></summary>

### \[이슈 내용]

*   api.jar 설정 후 알람 발생 시 호출은 정상적으로 되나, 메시지 내용 중 알람 레벨 구분이 "C" 또는 "W"로 구분되어 의미 파악이 어려움

    <div align="left"><figure><img src=".gitbook/assets/image (244).png" alt=""><figcaption></figcaption></figure></div>



### \[현상 파악]

* api.jar 제공 파라미터 중 "p$alert\_string\_level$"은 alert\_level에 대해 C, W로만 표기 되게끔 처리되어 있음
* "p$alert\_string\_level$" 파라미터 값을 "Critical", "Warning"으로 변경 변경하거나 대체할 방법이 있는지 문의함



### \[원인 분석]

* 개발쪽 문의 시 api.jar 수정을 통해서 배포는 가능하나 시간이 걸리 수 있다고 전달 받음
* 예전 개발팀에서 제공한 api 기능 명세 문서 참고

\--------------------------------------------------------------

* api.xml을 알람 레벨별로 나눠서 생성하여 관리 가능하다는 내용 확인
* ex) warning.api..xml, critical.api.xml 2개 설정 파일 생성하여 관리 가능
* api.jar에서 제공하는 파라미터말고 xml 파일 data 부분에 Alert\_level을 강제로 지정하여 메시지 가공이 가능한 부분 확인



### \[조치 사항]

* 내부 테스트 진행
  *   23년 5월 패키지 환경에 api.xml을 2개(warning.api..xml, critical.api.xml) 생성

      <div align="left"><figure><img src=".gitbook/assets/image (245).png" alt=""><figcaption></figcaption></figure></div>


  *   2개의 api.xml 파일에 api 호출 url 정보 및 파라미터 설정

      <figure><img src=".gitbook/assets/image (246).png" alt=""><figcaption></figcaption></figure>


  *   api.xml dada 블록에 Alert\_level에 맞는 text 입력

      <figure><img src=".gitbook/assets/image (247).png" alt=""><figcaption></figcaption></figure>


  * intermax 환경 설정에서 알람 추가 및 sms 스케쥴 설정



### \[조치 후 결과]

*   알람 레벨에 따라 직접 지정한 api.xml 파일의 설정을 읽어서 동작하는 부분 확인

    <figure><img src=".gitbook/assets/image (248).png" alt=""><figcaption></figcaption></figure>

### \[요약]

1. api.jar 설정 메시지 내용 중 알람 레벨이 "C" 또는 "W"로 구분되어 의미 파악이 어려움
2. api 알람 레벨을 "Critical", "Warning"으로 변경 변경하거나 대체할 방법이 있는지 문의
3. api.jar 기능 명세 문서에서 xml 파일 별 설정에 따라 가능한 부분 확인
4. xml 파일을 각각 생성 후 data 부분에 직접 알람 레벨을 입력 후 메시지 내용에 포함되게 설정
5. 실제 동작 여부 내부 테스트 후 결과 전달

</details>

<details>

<summary><strong>콜트리 클래스 뷰 오류 발생 문의</strong></summary>

### \[질문]

***

데모 환경에서 콜트리 클래스 뷰 수행시 오류 발생하는 경우가 있는데요  ( 첨부 클래스뷰오류.png 이미지 참조 )

정확히 어떤 CASE에 에러가 발생하는지 알 수 있을지요 ?

ext 에서 call tree 의 class method 명 변경시 안되는건 이해 하겠는데요..

정상적으로 call tree에 class method 표현이 된 것도 오류 발생하는 것이 있어 문의 드립니다.

정확한 수집 기준을 알려 주시면 자체적으로 테스트 해볼 수 있을 것 같습니다.

*

    <figure><img src=".gitbook/assets/image (249).png" alt=""><figcaption></figcaption></figure>

***

### \[연구소 답변]

클래스 뷰를 오픈했을 때의 동작 과정을 살펴보면&#x20;



클래스 뷰 오픈 시, 화면단에서 DG의 xapm\_class\_source 테이블의 class\_name 칼럼에서 클릭한 콜트리의 클래스 이름 (첨부한 이미지를 예로 들 경우, util/XmSleep.class)과 일치하는 칼럼의 컴파일 된 바이너리 코드를 decompile 과정을 거쳐 화면단에 소스코드로 보여줍니다. 해당 과정은 DG 와 화면단 사이에서 이루어지는 작업입니다.&#x20;

&#x20;     &#x20;

DG뿐만 아니라 JSPD와도 통신을 하는데, JSPD의 특정 메소드에서 콜트리의 클래스 이름(ex, util/XmSleep.class)을 넘겨받아 JSPD가 위빙 한 메소드 목록에서 검색하고 이에 해당하는 바이너리 코드, path를 포함한 여러 정보를 DG에게 보냅니다. 화면단에서는 JSPD가 DG에 보낸 데이터를 참조해 클래스뷰에 소스코드를 보여줍니다. &#x20;



만약, JSPD의 위빙 된 메소드 목록에 콜트리의 클래스 이름에 해당하는 클래스가 없거나 혹은 얻어낸 바이너리 소스코드(바이트 배열)의 길이가 0이거나  null 일 경우,  "Class does not exist" 라는 에러 로그가 출력됩니다.&#x20;



만일, JSPD의 이부분에 문제가 생겨 오류가 생긴거라면 추가적인 작업이 진행될 필요가 있으나 현재 보내주신 자료로는 이부분에 문제가 있음을 테스트하기에는 부족합니다.



화면단에서 DG 테이블 확인 ->  jspd와 DG간에 통신을 거친 후 -> 다시 DG의 테이블 확인을 거쳐 클래스뷰에 소스코드를 표시하는 작업은 화면단에서 블로킹되는 대기시간 동안 진행되어야 하므로 대기시간이 넘어갈 경우

첨부된 사진과 같은 오류 메시지가 출력됩니다.&#x20;



예를 들어, DG의 테이블에 해당하는 정보가 없을 경우, JSPD에서 DG로 데이터를 보내는 시간이 대기시간을 넘어갈 경우, 오류 메시지가 뜨지만 DG의 테이블에 클래스 정보가 입력되고 난후, 다시 클래스뷰를 오픈하면 소스코드가 보여집니다.

&#x20;

따라서,&#x20;

에러가 발생하는 CASE라고 생각되는 요소는  &#x20;

1\. DG의 xapm\_class\_source 테이블에 해당되는 콜트리 클래스명과 일치하는 데이터가 없음.&#x20;

2\. JSPD에서 위빙 된 클래스 목록에 해당하지 않는 클래스명(하지만 이럴 경우 콜트리에 표시되지 않음)이거나 바이너리 소스코드 바이트 배열을 못얻어 왔거나, 이런 문제가 발생할 경우, jspd에 에러 로그메시지를 남기게 됨.&#x20;

3\. 클래스뷰 오픈이 지체될 경우, 대기시간을 넘기는 경우. 대기시간이 넘어가게 되면 알아서 오류메시지가 표시됨. 하지만 시간이 지나서 DG에 해당하는 데이터가 들어오게되면 소스코드가 표시됨&#x20;

&#x20;

따라서, 자체적으로 테스트를 진행하실 경우, DG의 xapm\_class\_source 테이블의 정보 + 앞서 설명드린 jspd의 로그메시지를 참고하시면 좋을 것 같습니다.&#x20;

</details>

<details>

<summary><strong>interMax_Mobile_5.4 설치 가이드</strong></summary>



아래의 순서에 따라 순차적으로 진행

package-mobile\_v5.4.0.1.tar.gz

<br>

패키지 파일 압축해제 후 나오는 <mark style="color:red;">`InterMax_Mobile_5.4`</mark> 폴더 경로를

해당 가이드에서는 **$INTERMAX\_MOBILE**로 표시



***

## ■ Clickhouse 실행

### ● keeper 실행

1. $INTERMAX\_MOBILE/clickhouse/keeper/keeper\_config.xml 으로 이동

* log, errorlog, log\_storage\_path, snapshot\_storage\_path 4개의 경로 수정
*   하단 자료의 색칠된 1, 2번의 "CLICKHOUSE\_KEEPER" 부분을$INTERMAX\_MOBILE/clickhouse/keeper로 변경

    <figure><img src=".gitbook/assets/image (251).png" alt=""><figcaption></figcaption></figure>

2. $INTERMAX\_MOBILE/clickhouse/keeper/run.sh 수정

* 스크립트 파일 아래와 같이 수정

```
#export ClickHOUSE_HOME=$PWD 추가
#CLICKHOUSE_HOME 뒤의 경로 수정

export CLICKHOUSE_HOME=$PWD
$CLICKHOUSE_HOME/clickhouse-kee
per --daemon  --config-file=$CLICKHOUSE_HOME/keeper_config.xml
```

3. ./run.sh로 keeper 실행

***

### ● server 실행

1. config.xml 파일 수정
   1. $INTERMAX\_MOBILE/clickhouse/server/config.xml 으로 이동
   2. http\_port, interserver\_http\_host, path, tmp\_path, user\_file\_path, DB host, zookeeper host 수정

* CLICKHOUSE\_PORT의 경우 8123
* CLICKHOUSE\_IP의 경우에는 DB의 접속 정보
*   CLICKHOUSE\_SERVER의 경우에는

    $INTERMAX\_MOBILE/clickhouse/server <-- 변경

    <figure><img src=".gitbook/assets/image (252).png" alt=""><figcaption></figcaption></figure>

2. .run.sh 실행

***

## ■ Kafka 실행

### ● zookeeper 실행

1. $INTERMAX\_MOBILE/kafka/config/zookeeper.properties 파일 열기
2. 파일 수정

*   dataDir 경로 수정

    <figure><img src=".gitbook/assets/image (253).png" alt=""><figcaption></figcaption></figure>

3. $INTERMAX\_MOBILE/kafka/bin 으로 이동
4. 아래의 명령어 실행

```
./zookeeper-server-start.sh -daemon ../config/zookeeper.properties
```

### ● kafka 실행

1. $INTERMAX\_MOBILE/kafka/config/server.properties 파일 열기
2. 파일 수정

* listeners=PLAINTEXT://:9092 주석해제
*   advertised.listeners=PLAINTEXT://your.host.name:9092 주석해제

    ([your.host.name](http://your.host.name/) ➝ kafka IP 입력)
*   log.dirs 경로 수정

    <div align="left"><figure><img src=".gitbook/assets/image (254).png" alt=""><figcaption></figcaption></figure></div>

※ zookeeper의 포트 변경 시 zookeeper.connect의 포트도 변경해야 함

3. $INTERMAX\_MOBILE/kafka/bin 으로 이동
4. 아래의 명령어 실행

```
./kafka-server-start.sh -daemon ../config/server.properties
```

5. kafka 토픽 생성

* $INTERMAX\_MOBILE/kafka/bin 으로 이동 이후 아래의 명령어 실행

```
./kafka-topics.sh --create --bootstrap-server localhost:9092 --replication-factor 1 --partitions 
4 --topic intermax-mpm-events
```

6. 토픽생성 확인방법

* $INTERMAX\_MOBILE/kafka/bin 으로 이동 이후 아래의 명령어 실행

```
./kafka-topics.sh --list --bootstrap-server localhost:9092
```

***

## ■ mpm 모듈 실행

### ● mpmprocess

1. $INTERMAX\_MOBILE/mpmprocess/application.yml 파일 열기
2. 파일 수정

* mpm-server: Mobile쪽 DB 서버 정보 기입
* imx-server: Mobile과 연계할 Intermax의 DB 서버 정보 기입
*   kafka ip, port 기입 (kafka 에서 설정한 advertised.listeners 의 값과 동일 해야한다)

    <figure><img src=".gitbook/assets/image (184).png" alt=""><figcaption></figcaption></figure>

3. $INTERMAX\_MOBILE/mpmprocess/startup-mpmprocess.sh 수정

* 스크립트 내부 JAVA\_HOME과 PATH 추가
* JAVA\_HOME의 경우 $INTERMAX\_MOBILE/zulu8로 수정

```javascript
#!/bin/bash

#추가된 스크립트
export JAVA_HOME="/home/mpm/InterMax_Mobile_5.4/zulu8"(예시)
export PATH=${JAVA_HOME}/bin:$PATH

#기존 스크립트
JAVA_OPTION="-d64 -Xms512m -Xmx2048m"
JAVA_OPTION="$JAVA_OPTION -Dfile.encoding=UTF8"
JAVA_OPTION="$JAVA_OPTION -Dspring.profiles.active=EventSaveWorker,ImxServerSaveWorker"
JAVA_OPTION="$JAVA_OPTION -server"

JAVA_OPTION="$JAVA_OPTION -XX:+UnlockExperimentalVMOptions -XX:+UseG1GC -XX:G1HeapRegionSize=10m -XX:InitiatingHeapOccupancyPercent=45 -XX:MaxGCPauseMillis=2000 "
JAVA_OPTION="$JAVA_OPTION -XX:MaxTenuringThreshold=0 -XX:CMSInitiatingOccupancyFraction=60"
JAVA_OPTION="$JAVA_OPTION -XX:-HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=./java_pid<pid>.hprof"

java $JAVA_OPTION -Dmpm.id=1 -jar mpmprocess.jar &
java $JAVA_OPTION -Dmpm.id=2 -jar mpmprocess.jar &
java $JAVA_OPTION -Dmpm.id=3 -jar mpmprocess.jar &
java $JAVA_OPTION -Dmpm.id=4 -jar mpmprocess.jar &
```

* ./startup-mpp-mpmprocess.sh 실행 (실행 시 4개의 mpmprocess 실행)

### ● mpmstore

1. $INTERMAX\_MOBILE/mpmstore/application.yml 파일 열기
2. 파일 수정

* mpm DB주소 기입
* kafka ip, port 기입 (kafka 에서 설정한 advertised.listeners 의 값과 동일 해야한다)
*   app 정보 기입

    <figure><img src=".gitbook/assets/image (185).png" alt=""><figcaption></figcaption></figure>

3. $INTERMAX\_MOBILE/mpmstore/startup-mpmprocess.sh 수정\
   (mpmprocess와 똑같은 스크립트 추가)

* 스크립트 내부 JAVA\_HOME과 PATH 추가
* &#x20;JAVA\_HOME의 경우 $INTERMAX\_MOBILE/zulu8로 수정

```javascript
#!/bin/bash

#추가된 스크립트
export JAVA_HOME="/home/mpm/InterMax_Mobile_5.4/zulu8"
export PATH=${JAVA_HOME}/bin:$PATH

#기존 스크립트
JAVA_OPTION="-d64 -Xms512m -Xmx2048m"
JAVA_OPTION="$JAVA_OPTION -Dfile.encoding=UTF8"
JAVA_OPTION="$JAVA_OPTION -Dspring.profiles.active=default,config-store"
JAVA_OPTION="$JAVA_OPTION -server"

JAVA_OPTION="$JAVA_OPTION -XX:+UnlockExperimentalVMOptions -XX:+UseG1GC -XX:G1HeapRegionSize=10m -XX:InitiatingHeapOccupancyPercent=45 -XX:MaxGCPauseMillis=2000 "
JAVA_OPTION="$JAVA_OPTION -XX:MaxTenuringThreshold=0 -XX:CMSInitiatingOccupancyFraction=60"
JAVA_OPTION="$JAVA_OPTION -XX:-HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=./java_pid<pid>.hprof"


java $JAVA_OPTION -jar mpmstore.jar &
  
```

4. .startup-mpmstore.sh 실행

***

## ■ PJS, DG 실행

### ● mobile-gather

1. $INTERMAX\_MOBILE/mobile-gather/conf/application.properties 파일 열기
2. 파일 수정

*   선택된 부분에 DB 정보기입

    <figure><img src=".gitbook/assets/image (186).png" alt=""><figcaption></figcaption></figure>

3. DB에 테이블 설치

* DG\_HOME과 JAVA\_HOME export
* JAVA\_HOME은 zulu11로 경로 지정을 해야한다

```
export DG_HOME=$INTERMAX_MOBILE/mobile-gather
export JAVA_HOME=$INTERMAX_MOBILE/zulu11
```

* 이후 아래의 명령어 실행

```
$JAVA_HOME/bin/java -Dlogging.config=file:$DG_HOME/conf/logback.xml -jar $DG_HOME/bin/mobile-gather.jar install --spring.config.location=file:$DG_HOME/conf/application.properties
```

4. 테이블 설치 완료 후 아래의 명령어를 통해 mobile-gather 기동

```
$JAVA_HOME/bin/java -Dlogging.config=file:$DG_HOME/conf/logback.xml -jar $DG_HOME/bin/mobile-gather.jar --spring.config.location=file:$DG_HOME/conf/application.properties
```

***

### ● PlatformJS-Mobile

1. $INTERMAX\_MOBILE/PlatformJS-Mobile/conf/application.properties 파일 열기
2. 파일 수정

* server port와 pjs.home 기입
*   mfo.lin.url= <- 추가

    (현재 버전 기준 해당옵션이 없으면 에러발생하기에 추가하여서 사용 이후 삭제 예정)
*   Mobile DB정보 기입

    <figure><img src=".gitbook/assets/image (189).png" alt=""><figcaption></figcaption></figure>

3.  $INTERMAX\_MOBILE/PlatformJS-Mobile/bin/boot.sh 수정

    ▶PJS\_HOME과 JAVA\_HOME 정보 추가

    ▶JAVA\_HOME의 경우 zulu11을 사용

```
#PJS_HOME과 JAVA_HOME 기입
export PJS_HOME=$INTERMAX_MOBILE/PlatformJS-Mobile
export JAVA_HOME=$INTERMAX_MOBILE/zulu11
cd $PJS_HOME
$JAVA_HOME/bin/java -Dlogback.configurationFile=file:$PJS_HOME/conf/logback.xml -jar 
$PJS_HOME/bin/PlatformJS.jar --spring.config.location=file:$PJS_HOME/conf/application.properties

```

4. ./boot.sh 실행

</details>

<details>

<summary><strong>메뉴 및 옵션 설정 페이지에서 옵션 탭 한글 깨짐</strong></summary>



### **\[증상]**

1. 메뉴 및 옵션 설정 페이지에서 옵션 탭의 한글 깨짐
2. XAPM\_OPTION\_PROPERTY 테이블 조회 시 깨진 한글이 로깅 되어 있음

### \[원인]&#x20;

맞지 않은 locale 설정으로 인한 한글 깨짐

### \[해결]

1. locale 값을 ko\_KR.UTF-8로 변경 (해당 Lang이 설치되어 있지 않으면 설치 후 진행)
2. XAPM\_OPTION\_PROPERTY 테이블 삭제 후 재설치

</details>

<details>

<summary><strong>linux imxtpm_tuxedo 연동 방법</strong></summary>

1. tuxedo가 설치된 계정의 tuxedo 디렉토리로 이동

![](<.gitbook/assets/image (190).png>)

2. 설치파일 실행(./setup\_imxtpm\_tuxedo\_xxxxxxxx.bin)

*

    <div align="left"><figure><img src=".gitbook/assets/image (192).png" alt=""><figcaption></figcaption></figure></div>

3. 아래 사진대로 설치

*

    <div align="left"><figure><img src=".gitbook/assets/image (193).png" alt=""><figcaption></figcaption></figure></div>

4. 설치 config를 본인 서버에 현재 설치된 tuxedo 경로에 맞게 설정

*

    <figure><img src=".gitbook/assets/image (194).png" alt=""><figcaption></figcaption></figure>

```
Install Directory= 인터맥스 설치 위치 입력
(대괄호 안에 default값)
Tuxedo Directory=턱시도 설치 위치 입력
(대괄호 안에 default값)
TUXEDO ULog Directory= tuxedo의 Ulog 디렉토리 입력
(대괄호 안에 default값)
IMX Daemon log directory = Intermax 에이전트들의 로그 디렉토리 입력
(대괄호 안에 default값)

IMXTPM Log directory = imxtpm의 로그 디렉토리 입력
(대괄호 안에 default값)

Datagather IP = 게더 아이피 입력 (!!디폴트값 없음!!)
Datagather port =  게더 포트 입력
(대괄호 안에 default값)

IMXTXN Port = txn 포트 입력, (멀티 포트 시 콤마로 포트 추가)
(대괄호 안에 default값)

TPM ID : tpm id 입력 (!!디폴트값 없음!!)
(대괄호 안에 default값)

Shared Memory key: 공유 메모리 키값 입력
(대괄호 안에 default값)Copy
```

*   설치 완료 후 경로 (아래 경로가 $IMXTPM\_HOME)

    <div align="left"><figure><img src=".gitbook/assets/image (195).png" alt=""><figcaption></figcaption></figure></div>

5. $IMXTPM\_HOME/bin/mxgrc.sh 에서 tuxedo tmboot 하는 과정에 [**libmxtup.so**](http://libmxtup.so/) **LD\_preload 설정**

*

    <figure><img src=".gitbook/assets/image (255).png" alt=""><figcaption></figcaption></figure>

6. tpm 실행방법

![](<.gitbook/assets/image (257).png>)

<mark style="color:red;">`./mxgrc.sh`</mark> 로 실행 (tpm preload 이후 tmboot 하는 스크립트) ➝ 턱시도가 온전히 다 실행이 완료된 이후

./start\_imx.sh 실행

![](<.gitbook/assets/image (258).png>)

```
$INTERMAX_HOME/bin/start_imx.sh(xm_check_stat.sh 실행하는 스크립트)
```

*   설정한 tux 가 떠있음 에이전트 설정 후 서비스 연결 후

    <figure><img src=".gitbook/assets/image (260).png" alt=""><figcaption></figcaption></figure>
*   화면에서 아래와 같이 disconnent or down 표시가 안떠있다면 연결 성공

    <figure><img src=".gitbook/assets/image (261).png" alt=""><figcaption></figcaption></figure>

</details>
