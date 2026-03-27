# JSPD

<details>

<summary><strong>Apache Tomcat 버전별 지원하는 JDK 리스트 (24년 5/14일 기준)</strong></summary>



Apache Tomcat 버전별 지원하는 JDK가 각각 상이하여 Apache 공식 홈페이지에 공지된 내용 공유.

*   (2024-05-14 일 기준)

    <div align="left"><figure><img src="../.gitbook/assets/image (364).png" alt=""><figcaption></figcaption></figure></div>
* 참고 링크\
  [https://tomcat.apache.org/whichversion.html](https://tomcat.apache.org/whichversion.html)

</details>

<details>

<summary><strong>JSPD와 IMX모듈 로그 파일 권한 변경 방법</strong></summary>



## **▶ File Permission**

***

#### IMX\_FILE\_PERMISSION

* 지원 버전 : `24.10.02.06` 이상
* 타입: int
* 설명:
  * jspd가 생성하는 파일의 group의 read/write 권한을 제어한다.
  * 입력하지 않을 경우 660으로 생성한다.
  * 기존에 생성되어 있던 파일의 권한은 변하지 않으며, 옵션 적용 후 재 기동한 뒤에 생성하는 파일의 권한에만 적용된다.
  * OWNER 권한은 '6' 으로 고정이며, GROUP과 OTHERS는 EXECUTE 권한을 가질 수 없다.
  * 기동옵션 > 환경변수 순으로 우선순위를 가진다.
* ```
  -Dimx.file.permission=642
  export IMX_FILE_PERMISSION=642
  ```

#### _\[Deprecated]_~~**IMX\_REMOVE\_PERM\_GROUP**~~

* 지원 버전 : `22.11.01.01` 이상
* 타입: String\[]
* 설명:
  * jspd가 생성하는 파일의 group의 read/write 권한을 제거한다.
  * 기존에 생성되어 있던 파일의 권한은 변하지 않으며, 옵션 적용 후 재기동 시 생성하는 파일의 권한에만 적용된다.
* ```
  # group의 write 권한을 제거한다.
  export IMX_REMOVE_PERM_GROUP=write

  # group의 read, write 권한을 제거한다.
  export IMX_REMOVE_PERM_GROUP=read,write
  ```

#### _\[Deprecated]_~~IMX\_REMOVE\_PERM\_OTHER~~

* 지원 버전 : `22.11.01.01` 이상
* 타입: String\[]
* 설명:
  * jspd가 생성하는 파일의 other의 read/write 권한을 제거한다.
  * 기존에 생성되어 있던 파일의 권한은 변하지 않으며, 옵션 적용 후 재기동 시 생성하는 파일의 권한에만 적용된다.
* ```
  #other의 write권한을 제거한다.
  export IMX_REMOVE_PERM_OTHER=write

  #other의 read, write권한을 제거한다.
  export IMX_REMOVE_PERM_OTHER=read,write
  ```

#### _\[Deprecated]_~~IMX\_PERM\_FILE\_OTHER\_WR~~

* 지원 버전 : `20.12.01.09` 이상
* 타입: boolean
* 기본값 : true
* 설명:
  * jspd가 생성하는 파일의 other의 write 권한을 제거한다.
  * `IMX_PERM_FILE_OTHER_WR=true` 설정 시, other의 write 권한을 부여한다.
  * `IMX_REMOVE_PERM_GROUP`, `IMX_REMOVE_PERM_GROUP` 값을 모두 설정하지 않은 경우에만 동작한다.
    * `22.11.01.01` 버전부터 위 환경변수로 설정할 것을 권장한다. (deprecated)



## **▶ Log**

***

#### IMX\_JSPD\_CONSOLE\_LOG\_ACTIVATE

* 지원 버전 : `21.05.20.08` 이상
* 타입: boolean
* 설명:
  * `IMX_JSPD_CONSOLE_LOG_ACTIVATE=true` 설정 시, log를 console로 출력한다.
  * `LOG_PATH` 옵션보다 높은 우선순위를 가진다.

## **▶ etc.**

***

#### IMX\_RUN\_ON\_CONTAINER

* 지원 버전 : `23.05.11.01` 이상 버전
* 값 타입 : boolean
* 기본값 : false
* 설명 :
  * 컨테이너 환경(imxchat) 지원 옵션
  * 활성화 시, `IMX_WID_PATH` 옵션에 설정된 경로에 imxwid 디렉토리를 생성하고 컨테이너 구분을 위한 key 이름의 파일을 생성한다.
  * jspd.prop.ini 파일에 설정한 옵션보다 우선순위가 높다.

#### IMX\_WID\_PATH

* 지원 버전 : `23.05.11.01` 이상 버전
* 값 타입 : boolean
* 기본값 : false
* 설명 :
  * 컨테이너 환경(imxchat) 지원 옵션
  * `IMX_RUN_ON_CONTAINER` 옵션 활성화 시, 옵션에 설정된 경로에 imxwid 디렉토리를 생성하고 컨테이너 구분을 위한 key 이름의 파일을 생성한다.
  * jspd.prop.ini 파일에 설정한 옵션보다 우선순위가 높다.

#### IMX\_TXN\_IP

* 지원 버전: `23.12.07.04` 이상
* 값 타입: String
* 기본 값: 127.0.0.1
* 설명:
  * 컨테이너 환경에서 txn을 remote로 이용시 txn ip를 입력 할 수 있는 옵션
  * 기동옵션으로도 추가가 가능하며 (`-Dimx.txn.ip`) 우선순위는 기동옵션 > 환경변수 > config file 순 이다.

#### IMX\_TXN\_PORT

* 지원 버전: `23.12.07.04` 이상
* 값 타입: String
* 기본 값: 2404
* 설명:
  * 컨테이너 환경에서 txn을 remote로 이용시 txn port를 입력 할 수 있는 옵션
  * 기동옵션으로도 추가가 가능하며 (`-Dimx.txn.port`) 우선순위는 기동옵션 > 환경변수 > config file 순 이다.



***





■ 주의사항

* 아래의 설정 후 WAS 재기동 시에 동일한 이름의 로그파일이 있으면 설정한 퍼미션대로 변하지 않음
* 기존에 있던 로그 파일 삭제 또는 백업 후 재기동 해야지만 설정한 퍼미션 값대로 로그파일 생성

✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅

로그파일 권한 변경 가능 버전

환경변수 설정 : 23년 03월 패키지\
노드매니저 기동 옵션 설정 : 23년 12월 패키지

### ✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅

■ 터미널을 이용한 WAS 기동

* JSPD 23.03 버전 부터 사용 가능
* JSPD 22.11.01.01 버전도 사용 가능하나 imxosm 모듈의 로그 권한 변경 안되는 이슈 존재

◆ 환경 변수 등록을 통해 권한 부여 값 변경

* 해당 작업 시 jspd, imx 로그 퍼미션 둘 다 변경이 가능

1. other 권한 변경: export IMX\_REMOVE\_PERM\_OTHER=\[read or write or read,write] 입력
2. group 권한 변경: export IMX\_REMOVE\_PERM\_GROUP=\[read or write or read,write] 입력

◆ imx쪽 로그만 변경하고 싶을 때 (IMXAgent.sh 의 내용 수정)

1. $JSPD/jspd/lib 폴더의 IMXAgent.sh의 내용에 환경변수 추가
2. other 권한 변경: export IMX\_REMOVE\_PERM\_OTHER=\[read or write or read,write]
3. group 권한 변경: export IMX\_REMOVE\_PERM\_GROUP=\[read or write or read,write]

***

■ Node Manager를 이용한 WAS 기동

* JSPD 23.12 버전 부터 적용

◆ jvm\_option을 통해 권한 부여 값 변경

* jspd 로그 변경 방법: 아래의 설정을 jvm\_option에 추가

1. group 권한 변경: -Dimx\_remove\_perm\_group=read,write || READ,WRITE
2. other 권한 변경: -Dimx\_remove\_perm\_other=read,write || READ,WRITE

※ 우선 순위는 환경 변수로 설정한 것이 우선 순위를 가짐

***

■ 기타 사항

* JSPD의 23.12 이전 버전의 경우에는 umask에 추가로 other 권한에 w가 추가되어 생성 ex) umask 022 라면 644 + 002 로 646 권한의 log 파일 생성 해당 기능의 경우에 IMX\_PERM\_FILE\_OTHER\_WR옵션이 기본 값이 true로 되어 있어서 umask 설정을 따라가고 싶으면 해당 값을 false 로한다
* IMX의 로그 파일은 umask 설정을 따르지 않으며, 최초생성시 rw- rw- rw- (666) 권한으로 생성
* NodeManager로 기동시에는 NodeManager가 기본적으로 파일 권한에 r-- r-- rw- (446) 권한을 가져오고 해당 내용에 JSPD가 user 권한에 write 를 추가하여 최종적으로 JSPD로그는 646 권한을 가진 로그가 생성
* IMX\_REMOVE\_PERM\_OTHER,GROUP 의 변수 설정은 버전 JSPD 버전 22.11.01.01 이후 부터 사용 가능 ❌(JSPD 22.12.01.01 에서는 IMXOSM 로그파일 권한 변경이 되지 않는 이슈 있음) - (imxosm version: 22.11.23)❌
* 22.08버전의 JSPD에서 22.12.05 버전의 imxwsm.jar 와 23.03버전의 JSPD의 jspd\*.jar, imxosm, imxtxn 교체 시 로그 퍼미션 변경 확인

</details>

<details>

<summary><strong>JDK 버전별 JSPD 지원 버전</strong></summary>

## JSPD 버전별 구분

*   ## 16년\~23년 3월

    <table><thead><tr><th width="133">JDK 버전</th><th align="center">VM Option</th></tr></thead><tbody><tr><td>JDK 1.5</td><td align="center"><ol><li>자바옵션 예시</li></ol><p><mark style="color:red;"><strong><code>-Djspd.wasid={WAS_ID} -javaagent:%JSPD_HOME%\lib\jspd.jar</code></strong></mark><br></p></td></tr><tr><td>JDK 1.6<br>JDK 1.7</td><td align="center"><ol><li>자바옵션 예시</li></ol><p><mark style="color:red;"><strong><code>-noverify -Djspd.wasid={WAS_ID} -javaagent:%JSPD_HOME%\lib\jspd.jar</code></strong></mark></p><ol start="2"><li>-noverify(또는 -Xverify:none) 옵션 적용 시, JVM의 클래스 검증 과정이 생략되어 core 발생 위험이 있어 권고 하지 않음.</li><li>-noverify 옵션 없이 구동 및 정상 위빙이 가능하도록 하게 하는 JSPD 옵션 USE_JAVA_VERYFY가 추가됨.</li><li>-noveify 옵션을 제거하고, USE_JAVA_VERIFY 옵션을 활성화(true)하여 agent를 구동한다. 단, 아래 명시 된 버전 이상의 안정화 버전을 사용할 것을 권장. ⇒ JSPD.20.01.02.30 JSPD.20.12.01.10 이상 (포함)</li></ol></td></tr><tr><td>JDK 1.8</td><td align="center"><ol><li>자바옵션 예시</li></ol><p><mark style="color:red;"><strong><code>XX : MaxMetaspaceSize=&#x3C;size></code></strong></mark></p><ol start="2"><li>JDK 1.8 이상 버전에서 기존 Permanent Generation 메모리 영역이 없어지고 Metaspace 영역이 생김.</li><li>Permanent Generation 영역은 기본적으로 제한된 사이즈를 가지고 있었으나 Metaspace 영역은 제한된 크기가 없으므로 ps 값이 -1로 수집되며 이는 정상.</li><li>위 VM option으로 Metaspace의 Max Size를 지정하여 기동한 환경에서는 지정한 Max 값으로 ps 값이 수집 되는 것을 확인할 수 있음.</li></ol></td></tr></tbody></table>
*   ## 20년 1월 \~ 23년 3월

    <table><thead><tr><th width="133">JDK 버전</th><th align="center">VM Option</th></tr></thead><tbody><tr><td>JDK 1.9<br>JDK 10<br></td><td align="center"><ol><li>자바옵션 예시</li></ol><p><mark style="color:red;"><strong><code>--add-exports=</code></strong></mark><a href="http://jdk.management/com.sun.management.internal=ALL-UNNAMED"><mark style="color:red;"><strong><code>jdk.management/com.sun.management.internal=ALL-UNNAMED</code></strong></mark></a></p><p>설정하지 않은 경우, <mark style="color:red;"><strong><code>TXN_MEMORY</code></strong></mark> 또는 <mark style="color:red;"><strong><code>TRACE_METHOD_MEMOR</code></strong></mark><strong><code>Y</code></strong> 옵션 활성화 시 메모리 사용량 수집에 실패하여 0으로 수집 되며, 디버그 로그에 에러 내용이 출력 된다.</p><ol start="2"><li>JDK 1.9 이상 버전부터 기본 GC가 G1으로 변경되었다. G1 GC는 Young 영역를 동적으로 조절하기 때문에 지정된 크기가 없으므로 s0s, es 값이 -1로 수집되며 이는 정상. (<mark style="color:red;"><strong><code>-XX:+UseG1GC</code></strong></mark>)</li><li>JDK 1.9 미만 버전에서도 아래 VM option으로 GC 방식으로 G1을 설정하면 동일하게 s0s, es 값이 -1로 수집되는 것을 확인할 수 있음. <br>(<mark style="color:red;"><strong><code>-XX:+UseParallelGC, -XX:+UseSerialGC</code></strong></mark>)</li></ol></td></tr><tr><td>JDK 11 이상</td><td align="center"><ol><li>자바옵션 예시:</li></ol><p><mark style="color:red;"><strong><code>--add-opens=java.base/sun.net.www.http=ALL-UNNAMED</code></strong></mark></p><p><mark style="color:red;"><strong><code>--add-opens=java.base/sun.net.www.protocol.http=ALL-UNNAMED</code></strong></mark></p><p><mark style="color:red;"><strong><code>--add-exports=java.base/sun.net.www=ALL-UNNAMED</code></strong></mark></p><ol start="2"><li>JDK 11 이상 버전부터 Java 모듈화로 인해 Java 기본 패키지를 이용한 HTTP call 관련 데이터 수집 시(USE_RUNTIME_REDEFINE_HTTP_REMOTE) VM option을 추가해야 한다.</li><li>설정하지 않은 경우, remote call 데이터가 수집되지 않음.</li><li>Java 기본 패키지가 아닌 별도 라이브러리를 이용한 HTTP call 의 경우는 해당하지 않는다. (위 기동 옵션 불필요)</li></ol></td></tr></tbody></table>
*   ## 22년 8월 \~

    <table><thead><tr><th width="133">JDK 버전</th><th align="center">VM Option</th></tr></thead><tbody><tr><td>JDK 16~<br>JDK 19</td><td align="center"><ol><li>자바옵션 예시:</li></ol><p><mark style="color:red;"><strong><code>--add-opens=java.base/sun.net.www.http=ALL-UNNAMED</code></strong></mark></p><p><mark style="color:red;"><strong><code>--add-opens=java.base/sun.net.www.protocol.http=ALL-UNNAMED</code></strong></mark></p><p><mark style="color:red;"><strong><code>--add-exports=java.base/sun.net.www=ALL-UNNAMED</code></strong></mark></p><ol start="2"><li>JDK 11 이상 버전부터 Java 모듈화로 인해 Java 기본 패키지를 이용한 HTTP call 관련 데이터 수집 시(USE_RUNTIME_REDEFINE_HTTP_REMOTE) VM option을 추가해야 한다.</li><li>설정하지 않은 경우, remote call 데이터가 수집되지 않음.</li><li>Java 기본 패키지가 아닌 별도 라이브러리를 이용한 HTTP call 의 경우는 해당하지 않는다. (위 기동 옵션 불필요)</li></ol></td></tr></tbody></table>
*   ## 23년 12월(2312.07.tar.gz \~) \~

    <table><thead><tr><th width="133">JDK 버전</th><th align="center">VM Option</th></tr></thead><tbody><tr><td>JDK 21</td><td align="center"><ol><li>자바옵션 예시:</li></ol><p><mark style="color:red;"><strong><code>--add-opens=java.base/sun.net.www.http=ALL-UNNAMED</code></strong></mark></p><p><mark style="color:red;"><strong><code>--add-opens=java.base/sun.net.www.protocol.http=ALL-UNNAMED</code></strong></mark></p><p><mark style="color:red;"><strong><code>--add-exports=java.base/sun.net.www=ALL-UNNAMED</code></strong></mark></p><ol start="2"><li>JDK 11 이상 버전부터 Java 모듈화로 인해 Java 기본 패키지를 이용한 HTTP call 관련 데이터 수집 시(USE_RUNTIME_REDEFINE_HTTP_REMOTE) VM option을 추가해야 한다.</li><li>설정하지 않은 경우, remote call 데이터가 수집되지 않음.</li><li>Java 기본 패키지가 아닌 별도 라이브러리를 이용한 HTTP call 의 경우는 해당하지 않는다. (위 기동 옵션 불필요)</li></ol></td></tr></tbody></table>

</details>

<details>

<summary><strong>CPU100의 옵션 설명</strong></summary>

imx.prop

·값 타입: number

·기본값: 0

·동적 적용여부: 불가능

·설명 : 해당 옵션을 통해 여러 OS에서 imxosm이 oslib를 통해 수집하는 CPU 정보의 기준을 설정한다.

_CPU100_

*   ### LINUX

    <figure><img src="../.gitbook/assets/image (106).png" alt=""><figcaption></figcaption></figure>
*   ### SUN

    <figure><img src="../.gitbook/assets/image (107).png" alt=""><figcaption></figcaption></figure>
*   ### AIX

    <figure><img src="../.gitbook/assets/image (109).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../.gitbook/assets/image (110).png" alt=""><figcaption></figcaption></figure>
*   ### HP

    <figure><img src="../.gitbook/assets/image (112).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary><strong>PLC 설정</strong></summary>

1. (JSPD\_HOME)/cfg/agent/jspd.prop.ini\
   **PLC\_MESSAGE** 또는 **REDIRECT\_URL** 설정 필요
2.  (JSPD\_HOME)/cfg/jspd.plc.list 에 아래 예시 참고하여 설정

    <div align="left"><figure><img src="../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure></div>

*   ### \[테스트 내용]

    <div align="left"><figure><img src="../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure></div>

    <figure><img src="../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary><strong>jspd.local.advice설정 예시</strong></summary>

\# \*를 접미사로 사용했기 때문에 startWith 연산 수행 (com/exemtest/m 으로 시작하는 모든 패키지 weave)

com/exemtest/demo\*



\# -를 접두사로 사용했기 때문에 해당 이름으로 시작하는 클래스들(패키지) 제외

-com/exemtest/demo/noweave\*



\# !를 접두사로 사용했기 때문에 해당 이름으로 시작하는 클래스들(패키지) 강제 포함 (com/exemtest/demo/noweave 패키지에 포함되는 클래스 중 include 패키지에 포함된 클래스만 weave)

!com/exemtest/demo/noweave/include\*



\# .이 포함되었기 때문에 method name까지 정확히 일치해야 함.

com/exemtest/demo2/RunTest.run\*

*

    | 콜트리 수집 설정                                                  | 확인여부                                     | 수집 |
    | ---------------------------------------------------------- | ---------------------------------------- | -- |
    | impkg\*                                                    | impkg/Dml, Util                          | o  |
    | impkg.\*                                                   | -                                        | x  |
    | impkg/\*                                                   | impkg/Dml, Util                          | o  |
    | impkg/Dml\*                                                | impkg/Dml                                | o  |
    | impkg/Dml.\*                                               | impkg/Dml                                | o  |
    | impkg/Dml/\*                                               | -                                        | o  |
    | aa/bb/cc.d                                                 | -                                        | x  |
    | aa/bb/cc.d\*                                               | -                                        | o  |
    | /Dml/\*                                                    | -                                        | x  |
    | \*/Dml/_\*_                                                | -                                        | x  |
    | \*/Dml.\*                                                  | -                                        | x  |
    | \*.Dml/_\*_                                                | -                                        | x  |
    | \*.Dml.\*                                                  | -                                        | x  |
    | \*Dml/\*                                                   | -                                        | x  |
    | \*Dml.\*                                                   | -                                        | x  |
    | \*Dml\*                                                    | impkg/Dml                                | o  |
    | impkg/Util\*                                               | impkg/Util                               | o  |
    | impkg/Util.\*                                              | impkg/Util                               | o  |
    | impkg/Util/\*                                              | -                                        | o  |
    | javax/naming/\*/NamingManage&#x72;_.\*_                    | -                                        | x  |
    | javax/naming/\*/NamingManager\*                            | -                                        | x  |
    | javax/naming/spi/\*.\*                                     | javax/naming/spi/NamingManager           | o  |
    | javax/servlet/http/HttpServlet.service()V                  | javax/servlet/http/HttpServlet.service() | o  |
    | org/_/_/_/_.doFilter\*                                     | -                                        | x  |
    | org/_/_/_/_.doFilter()                                     | -                                        | x  |
    | org/apache/catalina/core/ApplicationFilterChain.doFilter() | -                                        | x  |
    | org/apache/catalina/core/\*.doFilter()                     | -                                        | x  |
    | org/apache/catalina/core/ApplicationFilterChain.doFilter\* | \~/ApplicationFilterChain.doFilter()     | o  |
    | org/apache/catalina/core/\*.doFilter\*                     | org/apache/catalina/core/\*.doFilter()   | o  |
*

    | 콜트리 수집 제외                                                  | 확인여부                                     | 제외 |
    | ---------------------------------------------------------- | ---------------------------------------- | -- |
    | impkg\*                                                    | impkg/Dml, Util 제외                       | o  |
    | impkg.\*                                                   | -                                        | x  |
    | impkg/\*                                                   | impkg/Dml, Util 제외                       | o  |
    | impkg/Dml\*                                                | impkg/Dml 제외                             | o  |
    | impkg/Dml.\*                                               | impkg/Dml 제외                             | o  |
    | impkg/Dml/\*                                               | -                                        | x  |
    | /Dml/\*                                                    | -                                        | x  |
    | \*/Dml/_\*_                                                | -                                        | x  |
    | \*/Dml.\*                                                  | -                                        | x  |
    | \*.Dml/_\*_                                                | -                                        | x  |
    | \*.Dml.\*                                                  | -                                        | x  |
    | \*Dml/\*                                                   | -                                        | x  |
    | \*Dml.\*                                                   | -                                        | x  |
    | \*Dml\*                                                    | impkg/Dml 제외                             | o  |
    | impkg/Util\*                                               | impkg/Util 제외                            | o  |
    | impkg/Util.\*                                              | impkg/Util 제외                            | o  |
    | impkg/Util/\*                                              | -                                        | x  |
    | javax/naming/\*/NamingManage&#x72;_.\*_                    | -                                        | x  |
    | javax/naming/\*/NamingManager\*                            | javax/naming/spi/NamingManager 제외        | o  |
    | javax/naming/spi/\*.\*                                     | javax/naming/spi/NamingManager 제외        | o  |
    | javax/servlet/http/HttpServlet.service()V                  | javax/servlet/http/HttpServlet.service() | o  |
    | org/_/_/_/_.doFilter\*                                     | -                                        | x  |
    | org/_/_/_/_.doFilter()                                     | -                                        | x  |
    | org/apache/catalina/core/ApplicationFilterChain.doFilter() | \~/ApplicationFilterChain.doFilter() 제외  | o  |
    | org/apache/catalina/core/\*.doFilter()                     | -                                        | x  |
    | org/apache/catalina/core/ApplicationFilterChain.doFilter\* | \~/ApplicationFilterChain.doFilter메로드 제외 | o  |
    | org/apache/catalina/core/\*.doFilter\*                     | org/apache/catalina/core/_.doFilter_ 제외  | o  |

</details>

<details>

<summary><strong>InterMax 설치 시 OS 사용자 그룹에 따른 동작</strong></summary>



<mark style="background-color:red;">**WAS와 INTERMAX사용자가 동일 그룹인 경우 775 권한 부여 시 정상동작 WAS와 INTERMAX사용자 가 다른 그룹인 경우 777 권한 부여 또는 intermax 그룹에 WAS 사용자 추가 (775권한)**</mark>

### &#x20;조건2 : WAS사용자와 intermax사용자는 다른 그룹

* ### **조건1 : WAS사용자와 intermax사용자는 동일 그룹**
  * **CASE 1)** WAS 그룹에 intermax 사용자 추가 / intermax설치 폴더 775 권한 부여 : 정상 동작
  *   **CASE 2)** WAS 그룹에 intermax 사용자 추가 / intermax설치 폴더 755 권한 부여 : 에러 발생

      <figure><img src="../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>


  * **CASE 3)** intermax 그룹에 WAS 사용자 추가 / intermax설치 폴더 775 권한 부여 : 정상 동작&#x20;
  * **CASE 4)** intermax 그룹에 WAS 사용자 추가 / intermax설치 폴더 755 권한 부여 : 에러 발생 (에러 내용 은 위 화면 참조)
* ### 조건2 : WAS사용자와 intermax사용자는 다른 그룹
  * **CASE 1)** /etc/group 수정 없음. / intermax설치 폴더 775 권한 부여 : 에러 발생 (에러 내용은 위 화면 참 조)&#x20;
  * **CASE 2)** /etc/group 수정 없음. / intermax설치 폴더 777 권한 부여 : 정상 동작&#x20;
  * **CASE 3)** WAS 그룹에 intermax 사용자 추가 / intermax설치 폴더 775 권한 부여 : 에러 발생 (에러 내용 은 위 화면 참조)
  * **CASE 4)** WAS 그룹에 intermax 사용자 추가 / intermax설치 폴더 777 권한 부여 : 정상 동작&#x20;
  * **CASE 5)** intermax 그룹에 WAS 사용자 추가 / intermax설치 폴더 775 권한 부여 : 정상 동작&#x20;
  * **CASE 6)** intermax 그룹에 WAS 사용자 추가 / intermax설치 폴더 755 권한 부여 : 에러 발생 (에러 내용 은 위 화면 참조)

</details>







