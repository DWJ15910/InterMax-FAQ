# DataGather

## DataGather



<details>

<summary><strong>Intermax 5.2 간헐적 데이터 미수집 현상 확인 가이드</strong></summary>

* Client 버전: 5.2.200413.01 PJS 버전: 5.2.200413.06 DG 버전: 200401.07



### \[이슈 증상]

1. 실제 DB, DGM, DGS, PJS 프로세스가 죽지않음
2. OOM 발생 안함, 끊긴 시점 전후로 OS CPU 사용량 및 메모리 여유있음
3. DGM 로그에 다수의 에러 로그
4. Slave 로그에는 에러 로그 없음
5. 재기동 이후에는 정상 동작하다가, 이후 상황 반복

### \[확인 내용]&#x20;

#### 1-1. DGM log 에 connection 관련 Error 가 많은지 확인&#x20;

#### 1-2. 로그 파일에서 아래와 같이 검색 시 지속적으로 값이 나오는지 확인

\---------------------------------------------------------------------------------------------

```
[DGSERVER] [INFO] DB 100/100(100)
```

\=> **지속적으로 100/100 으로 찍히는지**

\---------------------------------------------------------------------------------------------

```
[SEND CLIENT WEBSOCKET] client disconnected 
[SEND CLIENT SLAVEDG] client disconnected
```

\=> **지속적으로 disconnected 라고 찍히는지**

\---------------------------------------------------------------------------------------------



#### 1-3. DGM log 에서 disconnected Error 발생 시 동 시간대에 Slave Log 에 뭐라고 찍히는지 확인

\---------------------------------------------------------------------------------------------

```
Got minus one from a read call
[SEND CLIENT MSTRDG] Removed Master Datagather
client disconnected
```

\=> **위와 같이 찍힌다면 Master 와 Slave 가 패킷을 주고받다가 끊어진게** **원인**

\---------------------------------------------------------------------------------------------

#### 2. 에이전트마다 알람이 걸려있는지 확인

#### 3. sms.jar 나 api.jar 사용중이라면 해당 sms log 나 api log 에 error 가 찍히는지 확인&#x20;

* sms.jar 나 api.jar 를 사용하지 않는다면 비활성화 후 재기동

#### 4. smsAdaptor.jar 에 파일명 확인

* sms\_adaptor.jar 라고 되어 있어야 함
  * connection을 가져다 쓰다가 conection을 안닫으면 누수가 생길 수 있음
    * 해당 파일이 있다면 백업해서 게더 재기동 후 기동해보고, 없다면 해당 파일을 넣고 게더 재기동

</details>

<details>

<summary><strong>DG의 too many channel 오류</strong></summary>

### \[에러로그]

\[2021-08-23 14:31:21]\[WARN ]\[jdg.server.transport.netty.NettyInternalLogger] Failed to register an accepted channel: \[id: 0xef9af0ec, L:0.0.0.0/0.0.0.0:1314 ! R:/110.45.222.65:52653] io.netty.channel.ChannelException: too many channels (max: 200) at io.netty.channel.ThreadPerChannelEventLoopGroup.nextChild()(Unknown Source) \[2021-08-23 14:31:21]\[INFO ]\[jdg.server.cs.data.SendData] 000000.10.31:63193 \[SEND SQL ID] Count:1 \[2021-08-23 14:31:22]\[WARN ]\[jdg.server.transport.netty.NettyInternalLogger] Failed to register an accepted channel: \[id: 0xa4d6df70, L:0.0.0.0/0.0.0.0:1314 ! R:/172.30.11.245:62465]

<br>

### \[조치방법]

\<transport\_worker\_count>500\</transport\_worker\_count>

Nio로 처리 할 수 있는 스레드 수.

1개의 DG에 붙어 있는Agent (JVM + imx + pp+ DG) 개수 + a



\[연관옵션]

thread size 늘려줄 때 같이 늘려줘야 함



\<ClientPool>

&#x20;    \<thread\_core\_size>100\</thread\_core\_size>

&#x20;    \<thread\_max\_size>200\</thread\_max\_size>

\</ClientPool>

</details>

<details>

<summary><strong>DG의 xview_data_summary_min 에러</strong></summary>



**xview\_data\_summary\_min 관련 에러는 etoe, Poot-printer 를 사용할 때 발생할 가능성이 있음.**



### **\[에러 로그]**

*   xview\_data\_summary\_min\_XX 이 생성되지 않아 발생하는 에러

    <div align="left"><figure><img src="../.gitbook/assets/image (345).png" alt=""><figcaption></figcaption></figure></div>

### **\[조치 방법]**

1. DG\_M, DG\_S/conf/DGServer.xml\
   \<etoe\_mode>true\</ete\_mode>
2. DGServer install



### **\[연관옵션]**

* <mark style="background-color:orange;">\<etoe\_mode> 옵션</mark>

기본 값 : false

적용 범위 : M / S

상세 : true 시 아래 동작을 수행한다.

* 1분 주기로 insert\_business\_txn\_summary 를 수행한다.
* xview\_data\_summary\_min\_XX 테이블을 생성 관리한다.

</details>

<details>

<summary><strong>DG의 logback 설정</strong></summary>



**Logback.xml**&#x20;

**Default**

***

{% code overflow="wrap" %}
```
<?xml version="1.0" encoding="UTF-8"?>
<!-- logback.xml 의 내용을 읽어갈 주기 -->
<configuration scan="true" scanPeriod="10 seconds">
<statusListener class="ch.qos.logback.core.status.NopStatusListener" />
<property name="LOG_DIR" value="../log" />
<property name="LOG_PATH_NAME" value="${LOG_DIR}/DGServer.log" />
<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
<encoder>
<pattern>
[%d{yyyy-MM-dd HH:mm:ss}][%-5p][%logger] %m%n </pattern>
</encoder>
</appender>
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
<file>${LOG_PATH_NAME}</file>
<append>true</append>
<rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
<fileNamePattern>${LOG_PATH_NAME}_%d{yyyyMMdd}_% </fileNamePattern>
<!-- 로그 보관일 -->
<maxHistory>10</maxHistory>
<!-- 압축할 파일 사이즈 -->
<maxFileSize>100MB</maxFileSize>
</rollingPolicy>
<encoder>
<pattern>[%d{yyyy-MM-dd HH:mm:ss}][%-5p][%logger] %m%n</pattern>
</encoder>
</appender>
<root level="info">
<appender-ref ref="FILE" />
<appender-ref ref="STDOUT" />
</root></configuration>
```
{% endcode %}



</details>

<details>

<summary><strong>SendMail로 보낼 경우 수집서버 설정</strong></summary>



1.  DGServer\_M/svc/mail.xml

    <div align="left"><figure><img src="../.gitbook/assets/image (523).png" alt=""><figcaption></figcaption></figure></div>


2.  DGServer\_M/svc/mail.unit 에서 EMAIL\_ADDRESS 변경

    <div align="left"><figure><img src="../.gitbook/assets/image (524).png" alt=""><figcaption></figcaption></figure></div>
3. DGServer\_M/svc/에서 test 메일 발송\
   \#java -jar mail.jar test

</details>

<details>

<summary><strong>SMS 알람 파일 로깅(shell)</strong></summary>

*

    <figure><img src="../.gitbook/assets/image (526).png" alt=""><figcaption></figcaption></figure>

쉘

\[intermax@osboxes log]$ cat [smslog.sh](http://smslog.sh/)

echo $2 $3 $8 $6  >> /home/intermax/intermax/DGServer\_S1/log/alert.log

<br>

로그

\[intermax@osboxes log]$ tail -10f alert.log

2019-10-17 05:40:57 FEP JVM Thread Count 53

2019-10-17 05:40:57 FEP OS CPU() 50

2019-10-17 05:41:06 FEP JVM Thread Count 57

2019-10-17 05:41:06 FEP OS CPU() 10



## <mark style="background-color:orange;">**23년 9월 15일 내용 업데이트**</mark>

* 확인 DG Version : InterMax DataGather (Build 230307.04) \[c736ca0]
*   DGS conf DGServer.xml <mark style="color:blue;">**sms\_type**</mark> 옵션을 통해 <mark style="color:red;">'shell'</mark> 또는 <mark style="color:red;">'file'</mark> 옵션을 지정할 수 있음

    <figure><img src="../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>
* <mark style="color:red;">**sms\_type을 shell로 설정 시 sms\_script 설정은 절대경로, 상대경로 모두 설정 가능함**</mark>
*   <mark style="color:red;">예시1) - 절대 경로 설정 시 동작 확인</mark>

    <div align="left"><figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure></div>

    <figure><img src="../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

    <div align="left"><figure><img src="../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure></div>
*   <mark style="color:red;">예시2) - 상대경로 설정 시 동작 확인</mark>

    <div align="left"><figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure></div>

    <div align="left"><figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure></div>

    <div align="left"><figure><img src="../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure></div>
* <mark style="color:red;">**sms\_type을 file로 설정 시 sms\_file\_name 설정뿐만 아니라 sms\_script에 내용이 있어야 동작함**</mark>
* <mark style="color:blue;">**위 내용은 결함으로 판단되어 별도 이슈 등록해 놓은 상태임**</mark>**&#x20;(**[Private](https://app.clickup.com/t/860rq4uwf)**)**
  *   예시1) - sms\_file\_name 설정은 있으나, sms\_script에 내용이 없어 동작 X

      <div align="left"><figure><img src="../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure></div>
  *   예시2) - sms\_file\_name 설정은 있으나, sms\_script에 값이 있으므로 정상 동작

      <div align="left"><figure><img src="../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure></div>

      <div align="left"><figure><img src="../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure></div>
* <mark style="color:red;">**주의!) sms\_type을 file로 설정 시 sms\_file\_name 설정은 상대 경로로만 설정해야 함**</mark>
  * <mark style="color:red;">**절대 경로 입력 시 동작하지 않음**</mark>

</details>

<details>

<summary><strong>RTM > Active Transaction프레임 3초 이하 데이터 표시 방법</strong></summary>

Slave Gather 옵션 확인.

아래 옵션을 '0'으로 설정 시 , 3초 스냅샷 시점의 모든 Active Transaction 표시.

'3'으로 설정 시 3초 이상 data 만 표시

\<rtm\_txn\_elapse>3\</rtm\_txn\_elapse>

*   **예시** \
    \<rtm\_txn\_elapse>0\</rtm\_txn\_elapse> 변경하면(수행 시간 단위 : ms)

    <figure><img src="../.gitbook/assets/image (59).png" alt=""><figcaption></figcaption></figure>


*   **\[참고사항]**

    JSPD에서는 3초 스냅샷으로 DG에 계속 보내고 xapm\_active\_txn 테이블에는 1초 이하 데이터도 저장.

    DGS의 \<rtm\_txn\_elapse>3\</rtm\_txn\_elapse> 옵션(디폴트:3)은 RTM의 액티브 리스트에 표시만 관련



*   xapm\_active\_txn 테이블에는 ms 단위로 elapsed\_time이 저장이 되는데 트랜잭션 상세> 액티브 내역에서는 초 단위로(반올림?) 표현

    <figure><img src="../.gitbook/assets/image (60).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary><strong>암호화 방법</strong></summary>

### **\[암호화 방식]**

* encryption
* 암호화 처리 부분은 특정 key값을 실제 값의 문자열 hash를 통해 처리 (별도 알고리즘 사용 X)
* 고정된 string 사용하여 실제 정보를 설정 파일에 보이지 않게 하기 위함.
* encrypt
* **현재 사용중이지 않음**

### **\[DG 암호화 설정 가능한 정보]**

dg\_port, conn\_ip, conn\_port, sid, user, passwordmulti\_conn\_ip, multi\_conn\_port, multi\_conn\_sid, multi\_conn\_user, multi\_conn\_pw

### **\[DG 암호화 적용 방법]**

1. (DGServer \_HOME)/bin 경로 이동
2.  java -jar DGServer.jar encryption 실행

    <div align="left"><figure><img src="../.gitbook/assets/image (86).png" alt=""><figcaption></figcaption></figure></div>


3.  DGSerer.xml 파일에 설정 변경

    <mark style="background-color:orange;">**\<encryption>true\</encryption>**</mark>

    <div align="left"><figure><img src="../.gitbook/assets/image (87).png" alt=""><figcaption></figcaption></figure></div>

    ※ encryption 옵션이 "true"라면 dg\_port, conn\_ip, conn\_port, sid, user, password를 \
    모두 암호문으로 변경하여 수정해야 함

### **\[PlatformJS 암호화 설정 가능한 정보]**

database\_user, database\_password

### **\[PlatformJS 암호화, 복호화 방법]**

* **암호화 ➝ 복호화**

1.  (PlatformJS\_HOME)/config/config.json 에서 암호화된 database\_user, database\_password 확인

    <figure><img src="../.gitbook/assets/image (88).png" alt=""><figcaption></figcaption></figure>
2.  (PlatformJS\_HOME)/app/platformjs\_configuration.jar -p 암호화된 텍스트

    <figure><img src="../.gitbook/assets/image (89).png" alt=""><figcaption></figcaption></figure>

* **복호화 ➝ 암호화**

1.  (PlatformJS\_HOME)/app/platformjs\_configuration.jar -p 텍스트

    <figure><img src="../.gitbook/assets/image (90).png" alt=""><figcaption></figcaption></figure>


2.  암호화된 내용을 (PlatformJS\_HOME)/config/config.json 에 기입

    <figure><img src="../.gitbook/assets/image (91).png" alt=""><figcaption></figcaption></figure>

</details>
