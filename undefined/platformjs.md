# PlatformJS

<details>

<summary><strong>서버 시간이 현재 시간과 30분 이상 차이가 납니다</strong></summary>

### \[이슈 내용]

*   Intermax 우측 상단 화면에 '서버시간과 현재 시간이 30분 이상 차이가 난다' 알람 발생

    <figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

***

### \[현상 파악]

* 어떤 WAS ID의 에이전트가 발생하는지 확인
* xapm\_server\_time 테이블의 데이터 확인 필요

***

### **\[원인 분석]**

* xapm\_was\_info테이블의 timezone 과 서버 xapm\_server\_time 테이블의 timezone 비교
* xapm\_server\_time 테이블의 해당 was\_id의 server\_time과 logging\_time 데이터 확인



* xapm\_was\_info 테이블의 timezone 데이터를 실제 GMT 0으로 시간을 돌려서 server\_time 시간값 확인
* xapm\_server\_time 테이블의 timezone 데이터를 실제 GMT 0으로 시간을 돌려서 loggin\_time 시간값 확인
*

    <figure><img src="../.gitbook/assets/image (347).png" alt=""><figcaption></figcaption></figure>

_<mark style="background-color:green;">1번의 경우 server\_time이 17시 35분, timezone이 '540'임으로 GMT +9 한 값임을 확인. (540은 60\*9의 수치) 17시 35분을 GMT 0의 시간은 -9시간을 빼주면</mark> <mark style="background-color:green;"></mark><mark style="background-color:green;">**08시 35분**</mark>_\
_<mark style="background-color:green;">logging\_time이 16:36분, logging\_timezone이 '60'임으로 GMT +1 한 값임을 확인. 실제 16시 36분에서 의 GMT 0의 시간은 -1시간을 빼주면</mark> <mark style="background-color:green;"></mark><mark style="background-color:green;">**15:35분**</mark>_\
_<mark style="background-color:green;">08시 35분과 15:35분의 시간 차이가 30분이상 남으로 화면에 알람이 발생하는 상황</mark>_

\
&#xNAN;_<mark style="background-color:orange;">2번의 경우 server\_time이 17시 35분, timezone이 '540'임으로 GMT +9 한 값임을 확인. 실제 17시 35분에서 GMT 0의 시간은 -9시간을 빼주면 08시 35분 logging\_time이 16시 35분, logging\_timezone이 '540'임으로 GMT +9 한값을 확인. 실제 16시 35분에서 GMT 0의 시간은 -9 시간을 뺴주면 09시 35분 08시 35분과 09시 35분 시간 차이가 30분 이상 남으로 화면에 알람이 발생하는 상황</mark>_

***

### **\[조치 사항]**

* xapm\_was\_info 테이블의 로깅된 timezone 기준으로 xapm\_server\_time 테이블의 server\_time의 컬럼의 데이터를 GMT 0으로 맞춘 시간과 xapm\_server\_time 테이블의 로깅된 timezone 기준으로 xapm\_server\_time 테이블의 logging\_time의 컬럼의 데이터를 GMT 0으로 맞춘시간이 일치 하게끔 데이터 수정





### **\[조치 후 결과]**

*   시간 변경 후 조치 됨을 확인

    <figure><img src="../.gitbook/assets/image (348).png" alt=""><figcaption></figcaption></figure>

_<mark style="background-color:red;">server\_time의 시간을 GMT 0시간 기준으로 9시간 돌리면 08시 17분</mark>_\
_<mark style="background-color:red;">logging\_time의 시간을 GMT 0시간 기준으로 8시간 돌리면 08시 18분</mark>_\
_<mark style="background-color:red;">2개의 시간차이는 1분으로 알람 발생 해소됨</mark>_

</details>

<details>

<summary><strong>PJS설정 HTTPS로 변경 방법</strong></summary>

1.  Configuration 실행하여 SSL 설정을 Enable 시킨다.

    1\) 2 :SSL Setting 선택

    <figure><img src="../.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>

    2\) 설정 Enable

    <figure><img src="../.gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure>

    3\) 변경 적용 확인

    <figure><img src="../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>


2.  PlatformJS\_Home\svc\start.d 폴더에 있는 ssl.ini 파일을 편집

    <figure><img src="../.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>


3. PlatformJS\_Home\svc\start.d 폴더에 있는 http.ini 파일명을 변경 (ex: http.ini -> http.ini\_bak)
4. PlatformJS 기동 (이미 실행 중이었다면 재기동)
5.  접속 확인

    <figure><img src="../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary><strong>platformjs 실행 옵션</strong></summary>

## **릴리즈 모드**

start "" "%JAVA\_HOME%\bin\javaw.exe" ^

-d64 ^

-Duser.debug.console=false ^

-Duser.debug.wasstatsave=true ^

-Duser.debug.sqlbindproc=true ^

-Duser.protocol.type=notdashboard ^

-Duser.protocol.is\_single\_p\_save=true ^

-Duser.protocol.coercion\_addr\_save=true ^

-Dwebsocket.permessage-deflate=false ^

-Duser.log.wasstatlogging=false ^

-Duser.log.wasstatstatisticslogging=false ^

-XX:MaxMetaspaceSize=256M ^

-Xms%xms%m ^

-Xmx%xmx%m ^

-XX:NewRatio=4 -verbose:gc -XX:+PrintGCDetails ^

-XX:+PrintGCTimeStamps -Xloggc:"%work\_dir%log/gc.log" ^

-XX:+HeapDumpOnOutOfMemoryError ^

-XX:HeapDumpPath=%work\_dir%log/dump/ ^

-XX:+UseParNewGC ^

-XX:+UseConcMarkSweepGC ^

-XX:CMSInitiatingOccupancyFraction=45 ^

-DPJS%service\_port% -Duser.product=MFJ -Djava.util.Arrays.useLegacyMergeSort=true -DSTOP.PORT=%stop\_port% -DSTOP.KEY=secret -Djetty.port=%service\_port% -Dwebsocket.permessage-deflate=false -Duser.region=US -Duser.language=en -Duser.country=US -Dfile.encoding=UTF-8  -Djava.io.tmpdir=%work\_dir%jetty\_tmp -Djetty.home=%work\_dir%bin/jetty -Djetty.base=%work\_dir%svc -Duser.tmp.local=%work\_dir%tmp -Duser.tmp.www=%work\_dir%svc/www/download -Duser.log.path=%work\_dir%log -Duser.dir=%work\_dir%svc -jar %work\_dir%bin/jetty/start.jar

*

    <table><thead><tr><th width="260">배치 명령어</th><th width="281">설명</th><th>비고</th></tr></thead><tbody><tr><td>start ""</td><td>title이 “”인 배치 프로그램 실행</td><td><a href="https://ss64.com/nt/start.html">https://ss64.com/nt/start.html</a></td></tr><tr><td>"%JAVA_HOME%\bin\javaw.exe"</td><td>프로그램 실행 중 출력되는 내용을 명령프롬프트에 출력하지 않음</td><td><a href="https://stackoverflow.com/questions/8194713/difference-between-java-javawv-and-javaws">https://stackoverflow.com/questions/8194713/difference-between-java-javawv-and-javaws</a></td></tr><tr><td>-d64</td><td>64비트 환경으로 실행하도록 설정</td><td><a href="https://stackoverflow.com/questions/31078803/usage-of-d32-and-d64-while-launching-java">https://stackoverflow.com/questions/31078803/usage-of-d32-and-d64-while-launching-java</a></td></tr><tr><td><p>-Duser.debug.console</p><p>=false</p></td><td>pjs 실행중 출력되는 로그 메시지를 명령프롬프트에 출력하는지 여부</td><td><p>true : 출력 O</p><p>false : 출력 X</p></td></tr><tr><td><p>-Duser.debug.wasstatsave</p><p>=true</p></td><td>203, 212, 240 패킷정보를 메모리DB 저장하는지 여부</td><td><p>true : 저장 O</p><p>false : 저장 X</p></td></tr><tr><td>-Duser.debug.sqlbindproc<br>=true</td><td>sql bind 여부를 설정</td><td><p>true : sql bind 사용</p><p>false : sql bind 해제</p></td></tr><tr><td>-Duser.protocol.type<br>=notdashboard</td><td>pjs 실행환경이 대시보드용인지 여부</td><td><p>dashboard : 대시보드용 pjs</p><p>그 외의 값 : maxgauge, intermax용 pjs</p></td></tr><tr><td>-Duser.protocol.is_single_p_save=true</td><td>XAPM_WAS_DB_INFO 테이블에서 DB item을 추출해서 토폴로지에 넣어줄 지 여부</td><td><p>true : 넣음</p><p>false : 안넣음</p></td></tr><tr><td>-Duser.protocol.coercion_addr_save=true</td><td></td><td><p>true : </p><p>false : </p></td></tr><tr><td>-Dwebsocket.permessage-deflate=false</td><td>Jetty(WAS)에서 제공하는 메시지 압축 옵션 사용 여부</td><td><p>true : 압축 적용</p><p>false : 압축 해제</p><p><a href="https://stackoverflow.com/questions/60402050/jetty-9-4-26-gzip-compression-for-websocket-byte-messages">https://stackoverflow.com/questions/60402050/jetty-9-4-26-gzip-compression-for-websocket-byte-messages</a></p></td></tr><tr><td>-Duser.log.wasstatlogging=false</td><td>스탯 데이터를 로그파일로 저장할지 여부</td><td><p>true : 저장 O</p><p>false : 저장 X</p></td></tr><tr><td>-Duser.log.wasstatstatisticslogging=false</td><td>스탯 통계 계산 실행 여부</td><td><p>true : 계산 O</p><p>false : 계산 X</p></td></tr><tr><td>-XX:MaxMetaspaceSize=256M</td><td>JVM metaspace 설정</td><td>JDK 11도 사용 가능</td></tr><tr><td>-Xms%xms%m</td><td>JVM의 기본 메모리 사이즈</td><td>config.json에서 값을 읽어온다. </td></tr><tr><td>-Xmx%xmx%m</td><td>JVM의 최대 메모리 사이즈</td><td>config.json에서 값을 읽어온다.</td></tr><tr><td>-XX:NewRatio=4</td><td>JVM의 New영역과 Old 영역의 비율</td><td></td></tr><tr><td>-verbose:gc</td><td>GC 기록을 남기는 설정</td><td><p>-verbose:gc</p><p>-XX:+PrintGCDetails, -XX:+PrintGCTimeStamps,</p><p>-Xloggc:"%work_dir%log/gc.log"</p><p>위의 네 가지 설정이 같이 사용된다.</p></td></tr><tr><td>-XX:+PrintGCDetails</td><td>GC 수행 상세 정보를 출력</td><td><p>-verbose:gc</p><p>-XX:+PrintGCDetails, -XX:+PrintGCTimeStamps,</p><p>-Xloggc:"%work_dir%log/gc.log"</p><p>위의 네 가지 설정이 같이 사용된다.</p></td></tr><tr><td>-XX:+PrintGCTimeStamps</td><td>GC 발생 시간 정보를 출력</td><td><p>-verbose:gc</p><p>-XX:+PrintGCDetails, -XX:+PrintGCTimeStamps,</p><p>-Xloggc:"%work_dir%log/gc.log"</p><p>위의 네 가지 설정이 같이 사용된다.</p></td></tr><tr><td>-Xloggc:"%work_dir%log/gc.log"</td><td>gc 로그 출력 내용 저장 파일 경로</td><td><p>-verbose:gc</p><p>-XX:+PrintGCDetails, -XX:+PrintGCTimeStamps,</p><p>-Xloggc:"%work_dir%log/gc.log"</p><p>위의 네 가지 설정이 같이 사용된다.</p></td></tr><tr><td>-XX:+HeapDumpOnOutOfMemoryError</td><td>OutOfMemoryError가 발생할 때 힙 덤프를 자동 생성하는 옵션</td><td></td></tr><tr><td>-XX:HeapDumpPath=%work_dir%log/dump/</td><td>힙 덤프를 저장하는 경로</td><td></td></tr><tr><td>-XX:+UseParNewGC</td><td>Minor GC에서 Parallel Collector를 활성화하기 위한 옵</td><td>이 옵션은 ‘-XX:+UseParallelGC’ 옵션과 함께 사용해서는 안된다.</td></tr><tr><td>-XX:+UseConcMarkSweepGC</td><td>CMS Collector GC(JDK 1.4)를 사용하기 위한 옵션</td><td>Oracle JDK에서 사용 가능</td></tr><tr><td>-XX:CMSInitiatingOccupancyFraction=45</td><td>CMS에서 HeapSize 차지하는 비율</td><td><p>값이 낮을수록 STW(Stop The World) GC 작업 발생 확률이 줄어든다.</p><p><a href="https://kyhoon.tistory.com/entry/XXCMSInitiatingOccupancyFraction">https://kyhoon.tistory.com/entry/XXCMSInitiatingOccupancyFraction</a></p></td></tr><tr><td>-DPJS%service_port%</td><td>pjs 실행 포트</td><td>config.json에 service_port로 정의되어 있음</td></tr><tr><td>-Duser.product=MFJ</td><td>제품종류</td><td>MFJ, MFA, MFO, MFD, MFT, MONGODB</td></tr><tr><td>-Djava.util.Arrays.useLegacyMergeSort=true</td><td>제품 코드에서 array.sort() 사용 시 기본 알고리즘을 Tim Sort가 아닌 Merge Sort 알고리즘으로 설정</td><td><p>true : merge sort 사용</p><p>false : tim sort 사용</p></td></tr><tr><td>-DSTOP.PORT=%stop_port%</td><td></td><td></td></tr><tr><td>-DSTOP.KEY=secret</td><td></td><td></td></tr><tr><td>-Djetty.port=%service_port%</td><td></td><td></td></tr><tr><td>-Dwebsocket.permessage-deflate=false</td><td></td><td></td></tr><tr><td>-Duser.region=US</td><td></td><td></td></tr><tr><td>-Duser.language=en</td><td></td><td></td></tr><tr><td>-Duser.country=US</td><td></td><td></td></tr><tr><td>-Dfile.encoding=UTF-8-Djava.io.tmpdir=%work_dir%jetty_tmp</td><td></td><td></td></tr><tr><td>-Djetty.home<br>=%work_dir%bin/jetty</td><td></td><td></td></tr><tr><td>-Djetty.base<br>=%work_dir%svc</td><td></td><td></td></tr><tr><td>-Duser.tmp.loca<br>l=%work_dir%tmp</td><td></td><td></td></tr><tr><td>-Duser.tmp.www<br>=%work_dir%svc/www/download</td><td></td><td></td></tr><tr><td>-Duser.log.path<br>=%work_dir%log</td><td></td><td></td></tr><tr><td>-Duser.dir=%work_dir%svc</td><td></td><td></td></tr><tr><td>-jar %work_dir%bin/jetty/start.jar</td><td></td><td></td></tr></tbody></table>



</details>



