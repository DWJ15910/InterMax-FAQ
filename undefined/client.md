# Client



<details>

<summary><strong>RTM - 알람발생내역 알람발생 후 자동으로 삭제 안되는 알람 리스트</strong></summary>

* 모듈 버전 : ALL
* 알람발생내역에 알람이 발생 후에 알람옵션에 설정을 해도 지워지지 않는 경우 리스트
  1. Disconnected
  2. Server Down
  3. TP Down
  4. API Down
  5. Server Hang
  6. XM\_JVM\_OUTOFMEMORYERROR
  7. Gather Disconnected (코드상에는 해당 알람이 발생 하면 알람 발생내역에 삭제가 되지 않음을 확인.)

단, Disconnected, Server Down 알람이 발생한 상태에서 해당하는 에이전트가 기동이되었을 경우에는 알람발생 내역에 알람이 삭제 됨.

</details>

<details>

<summary><strong>서브 그룹 설정 페이지 확인 방법</strong></summary>

1. 화면 접속
2. 메뉴 및 옵션 설정 페이지 이동 (Ctrl + Shift + Alt + M 동시입력 후 exem 입력)
3. 옵션 페이지로 이동
4. 옵션ID 컬럼 중 "isUseSubGroup" 검색
5. 옵션 값 "true"로 변경 (기본 값: false)
6. 적용 후 새로고침
7. 환경 설정 - 그룹 설정 페이지의 우측 UI에 추가된 것을 확인 가능

</details>
