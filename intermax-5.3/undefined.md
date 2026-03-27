# 공통



<details>

<summary><strong>imxtpm.bin 실행이 안되는 문제</strong></summary>

* 모듈 버전 : setup\_imxtpm\_tmax\_230601.11\_shinha.bin

HP-UX 서버에서 ./setup\_imxtpm\_tmax\_230601.11\_shinha.bin 을 실행 시에setup\_imxtpm\_tmax\_230601.11\_shinha.bin\[6] : 잘못된 다중 바이트 문자입니다. 에러 발생하며 실행이 안됨.

**⇒ locale값의 LANG값과 LC\_ALL값을 UTF-8에서 빈 공란으로 변경 후 실행됨을 확인**

</details>

<details>

<summary><strong>5.3 legacy last 패키지 버전 호환성 및 다운로드 링크</strong></summary>

### 마지막 배포 버전 기준으로 모듈별 호환 버전

* **Client Version** : 5.3.2311.07
* **PlatformJS Version** : 5.3.231227.02
* **InterMax DataGather** : (Build 231212.01) \[867782c] (- sms.jar, api.jar, mail.jar Version : 231122.01 )
* **poot-printer** : 3.1.24, Release: 2023-11-02

([다운로드링크](http://10.10.49.101:8081/repository/package/package/InterMax/5.3/23%EB%85%84%2012%EC%9B%94%20%ED%8C%A8%ED%82%A4%EC%A7%80/InterMax_v5.3_202312_2.linux.tar.gz)) [http://10.10.49.101:8081/repository/package/package/InterMax/5.3/23%EB%85%84%2012%EC%9B%94%20%ED%8C%A8%ED%82%A4%EC%A7%80/InterMax\_v5.3\_202312\_2.linux.tar.gz](http://10.10.49.101:8081/repository/package/package/InterMax/5.3/23%EB%85%84%2012%EC%9B%94%20%ED%8C%A8%ED%82%A4%EC%A7%80/InterMax_v5.3_202312_2.linux.tar.gz)



**ID: apm\_user PW : dlsxjaortmekdns12 (인터맥스다운12)**

※ 패키지 파일은 회사내에서만 다운로드 가능합니다.

</details>

<details>

<summary><strong>동시사용자 수 2가지 수집 방식이 가능한지에 대한 여부 확인</strong></summary>

## \[문의 내용]&#x20;

5.2를 사용하던 고객사인데 5.3으로 업그레이드를 하면서 동시사용자수를 기존 쿠키값으로 수집에서 패치 후 버전에 스펙인 클라이언트 ip방식과 같이 수집하고 싶어하여 관련하여 확인 요청

## \[처리 내용]&#x20;

에이전트를 DG 슬레이브별로 visitor\_criteria의 cookie와 client\_ip로 설정하고, \
에이전트에는 DISABLE\_WEBID=fasle, ENABLE\_WEB\_ID\_WHEN\_NO\_USERAGENT=true \[20.01.02.07이후 버전] \
수집은 가능하나, DG 마스터에 부하가 있을것이고 권고는 하지 않는 방식이라고 전달드렸음.

</details>

<details>

<summary><strong>트랜잭션 모니터에 점 차트가 찍히지 않는 증상</strong></summary>

## ■ 증상:

1. 트랜잭션 모니터에 점 차트는 그려지지 않으나 xapm\_txn\_detail 테이블에 데이터 로깅은 정상적으로 되는 경우
2. 화면 상에서 Activity 모니터 프레임 상에서는 정상적으로 총알 뷰가 보이는 경우

## ■ 확인 해야 할 내용&#x20;

#### 1번 부터 순차적으로 확인

1. DG\_M의 설정파일에서 xview\_skip\_elapse 옵션 확인 (해당 옵션 값 이하의 트랜잭션은 점차트로 표시 하지 않음 / 단위:ms)
2. 패킷 중 mfj\&Activity에서 199번 패킷 조회 \
   -> request\_header의 datatype이 1이면 총알 뷰, 2가 오면 트랜잭션 모니터 점에 대한 패킷 \
   -> result 14번의 End\_TXN\_Cnt 값 확인
3. DataGahter Master의 로그 레벨 변경 후 end\_count 확인\
   \<logger name="jdg.server.tcp.send.web.TcpSendActivityCount" level="trace"/>를 $DGM/conf/logback.xml에 넣어준 뒤 log 파일을 tail 명령어를 통해 \
   조회 또는 end\_count를 필터링 하여 값이 들어오는지 확인

\#트랜잭션모니터 #monitor #transaction #transaction monitor #점 #점차트 #점 차트

</details>

<details>

<summary><strong>sql_summary 테이블에 elapsed_time_min 값이 elapsed_time_max 값보다 큰 현상</strong></summary>

## \[증상]&#x20;

* xapm\_sql\_summary 테이블의 elapsed\_time\_min 컬럼의 값이 elapsed\_time\_max의 값보다 큰 현상

## \[원인]&#x20;

* xapm\_sql\_summary 테이블은 10분 마다 xapm\_txn\_sql\_detail의 테이블의 데이터를 수집하게 된다. (was\_id, txn\_id, db\_id, sql\_id 별 수집) - insert\_txn\_summary 프로시저 참조
* 이 때 sql\_summary 테이블의 elapsed\_time\_min 값은 xapm\_txn\_sql\_detail 테이블의 elapsed\_time 컬럼의 min 값을 가져오게 된다. \
  해당 elapsed\_time 컬럼은 동일한 cursor\_id, sid의 수행시간 합계를 가져오기에, 동일한 조건의 sql 발생시에 elapsed\_time값이 elapsed\_time\_max 값보다 커지는 현상이 발생
*

    <figure><img src="../.gitbook/assets/image (376).png" alt=""><figcaption></figcaption></figure>

## \[해결]

* JSPD 속성 설정에서 "USE\_SQL\_SEQ" 라는 옵션을 true 값으로 변경 해당 값을 true로 하게되면 동일한 sid, cursor\_id 여도 execute\_count 가 상승 되지 않고 나누어져서 데이터가 로깅된다

\#sql수집 #수행시간

</details>

<details>

<summary><strong>Agent의 라이센스 에러코드</strong></summary>



**\* -9** : key file 이 존재하지 않음.

**\* -5** : ip address 맞지 않음.

**\* -4** : key file 의 cpu 갯수보다 cpu 가 많이 설치됨.

**\* -3** : 해당 module에 대한 license 가 정의되지 않음.

**\* -2** : hostid 가 key에 정의된 것과 틀림.

**\* -1** : key 유효 기간이 만료됨<br>

**\* -100** : (InterMax) memory leak check license error



**\* 1** : Trial 라이센스 잘 적용 됨

**\* 2** : 라이센스 잘 적용 됨

</details>
