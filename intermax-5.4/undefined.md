# 공통



<details>

<summary><strong>Intermax 5.4 패키지에서 sms.jar test 실행 방법</strong></summary>



### ❗ intermax 5.3 패키지 경우 아래와 같은 순서로 sms.jar test를 호출하여 설정 동작 여부를 체크함

1. sms.xml 내 db 접속 정보 입력 및 sample\_sms.jar 및 sample\_sms.xml 각각 sms.jar, sms.xml로 변경
2. \~/intermax\_v53/DGServer\_M/lib/ 경로 이동
3. sms target db에 맞는 jdbc 드라이버를 \~/intermax\_v53/zulu8/jre/lib/ext 경로에 복사
4. \~/intermax\_v53/zulu8/bin/java -jar sms.jar test 실행
5. sms.jar test 호출되면서 설정 문제 없을 시 sms target db에 insert 확인

\======================================================

### ❗ intermax 5.4 패키지 경우 제공되는 jdk 버전이 jdk11로 업그레이드 되었고 jre가 미포함되어 배포됨&#x20;

### ❗ 또한 Java 9부터는 모듈 시스템이 도입되면서, ext 디렉토리와 같은 전역적인 확장 메커니즘이 제거되었음&#x20;

### ❗그로 인해 intermax 5.4 패키지 경우 아래와 같은 순서로 sms.jar test를 호출하여 설정 동작 여부를 체크해야 함

\======================================================

1. sms.xml 내 db 접속 정보 입력 및 sample\_sms.jar 및 sample\_sms.xml 각각 sms.jar, sms.xml로 변경
2. \~/InterMax5.4/zulu11/bin/java -cp \~/InterMax5.4/DGServer\_M/lib/${sms\_target\_db\_jdbc driver}:sms.jar ${sms.jar main class명} test 으로 입력

* ex1) \~/InterMax5.4/zulu11/bin/java -cp \~/InterMax5.4/DGServer\_M/lib/ojdbc6.jar:sms.jar com.exem.mfj.service.sms.XmAlarmMGR test
* ex2) \~/InterMax5.4/zulu11/bin/java -cp \~/InterMax5.4/DGServer\_M/lib/postgresql-42.5.1.jar:sms.jar com.exem.mfj.service.sms.XmAlarmMGR test

3. sms.jar test 호출되면서 설정 문제 없을 시 sms target db에 insert 확인&#x20;

\======================================================

\#sms #sms test #5.4 sms

</details>

<details>

<summary><strong>InterMax 5.4 모듈별 버전 정보 확인 방법</strong></summary>



$InterMax5.4는 패키지 폴더 경로 입니다.

### \[front]&#x20;

cat $InterMax5.4/PlatformJS/intermax/common/Envir.js |grep BuildNumber

### \[proc]&#x20;

$InterMax5.4/DGServer\_M/bin/script/clickhouse 폴더내 default\_nenu.sql, option\_value.sql 변경사항이 있을 경우 버전업 SQL 파일내에 내용 확인 필요



### \[datagather]&#x20;

#### DGM일 경우&#x20;

$InterMax5.4/DGServer\_M/lib/ 에서 java -jar datagather.jar -v

#### DGS일 경우&#x20;

$InterMax5.4/DGServer\_S1/lib/ 에서 java -jar datagather.jar -v



### \[PlatformJS]&#x20;

$InterMax5.4/PlatformJS/bin에서 java -jar PlatformJS.jar -v

### \[poot-printer]&#x20;

$InterMax5.4/pootprinter/lib 경로에서 java -cp "./\*" com.exem.pootprinter.PootPrinter -V

### \[kafka]&#x20;

$InterMax5.4/kafka/bin 에서 ./kafka-topics.sh --version

### \[clickhouse]&#x20;

$InterMax5.4/clickhouse 에서 ./clickhouse 커맨드 진입시 버전정보 표시됨

### \[redis]&#x20;

$InterMax5.4/redis/bin 에서 ./redis-server -v

</details>

<details>

<summary><strong>Tmax 옵션 중 동적 적용이 안되는 옵션</strong></summary>

### \[참고문서]

[https://app.clickup.com/25540965/v/dc/rbeb5-39565/rbeb5-237443](https://app.clickup.com/25540965/v/dc/rbeb5-39565/rbeb5-237443)



● 상세 내용

intermax/tpm\_tmax/bin 폴더내 xmadmin 을 사용하여 4번을 선택 시 \
tmax의 재기동 없이 config 정보 reload를 할 수 있다. \
intermax/tpm\_tmax/cfg 내에 대부분의 설정파일에 대하여 동적적용 반영이 가능하다. \
**다만 preload 관련 옵션의 경우 Tmax가 동작중 상태에서 추가 설정에 대하여 동적적용이 불가하며 재기동이 필요하다.**&#x20;



*   **include\_svrgroup, exclude\_process 2개 옵션** ※ 첨부그림 참조

    <figure><img src="../.gitbook/assets/image (362).png" alt=""><figcaption></figcaption></figure>

preload 상태를 확인 하는 방법 (https://app.clickup.com/25540965/v/dc/rbeb5-225342)

1. **mxtpl.log 를 통해 확인** "\[24 17:24:40 63667]\[INFO ] \[xm\_load\_mxtplM] \[etoequery3] library Loaded /home/Tmax/intermax/tpm\_tmax//lib/libmxtplM.so"
2. **maps를 통한 확인** \
   cat /proc/63665/maps |grep libmxtplM.so

</details>
