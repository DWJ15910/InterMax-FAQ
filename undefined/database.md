# Database

<details>

<summary><strong>PG log에 could not open file "base/16384/10391575" No such file or directory 오류 발생 복구</strong></summary>

## \[이슈 내용]

* **"pg data/base/16384/10391575 No such file or directory" 로그 기록되면서 RTM 진입이 안되고 txn\_summary가 되지 않는 현상**

***



## \[현상 파악]

* repository 서버 접속 후 pg 로그에 기록된 경로에 파일 유무 확인
* pg\_data/base/16384/10391575 파일이 실제로 없는 걸로 확인됨

***



## **\[원인 분석]**

* pg\_class 쿼리를 실행하여 삭제된 파일의 DB 오브젝트 정보를 확인
  * <mark style="color:blue;">select relname, relfilenode, relkind ㅁㅋ FROM pg\_class where relfilenode=10391575</mark>
* **관련 데이터 파일이 없어서 RTM 진입 시 쿼리 에러가 발생하며 페이지가 정상처리 되지 않았던 것으로 확인.**\
  **※ 데이터 파일이 없어도 DB 오브젝트 정보는 PG\_CLASS에서 확인 가능**

***



## **\[조치 사항]**

* No Such file or directory 기록되는 파일들에 대해 touch로 파일을 생성 ( 0 KB)
  * touch 10391575
* 파일 생성 후 \[ERROR]pg error could not read block 0 in file "base/16384/10391883" : read only 0 of 8192 files 가 10분 간격으로 발생
* pg\_class 조회를 통해 10391883 파일의 오브젝트 타입은 INDEX 임을 확인
* 문제가 되는 인덱스에 대하여 REINDEX 실행\
  ※ REINDEX 명령어 추가

***



## **\[조치 후 결과]**

1. REINDEX 이후 로그인 및 SUMMARY 데이터 수집 및 조회 정상 동작

***



## **참고 사항**

### **PG\_CLASS VIEW**

* 카탈로그 <mark style="color:red;">**`pg_class`**</mark> 는 테이블과 열이 있거나 테이블과 유사한 다른 대부분의 것을 카탈로그화합니다. 여기에는 인덱스( [**`pg_index`**](https://runebook.dev/ko/docs/postgresql/catalog-pg-index)[ ](https://runebook.dev/ko/docs/postgresql/catalog-pg-index)참조 ), 시퀀스( [**`pg_sequence`**](https://runebook.dev/ko/docs/postgresql/catalog-pg-sequence)[ ](https://runebook.dev/ko/docs/postgresql/catalog-pg-sequence)참조 ), 뷰, 구체화된 뷰, 복합 유형 및 TOAST 테이블이 포함됩니다. <mark style="color:red;">**`relkind`**</mark> 를 참조하십시오 . 아래에서 이러한 모든 종류의 대상을 의미할 때 우리는 "관계"를 말합니다. 모든 열이 모든 관계 유형에 의미 있는 것은 아닙니다.
* <mark style="color:blue;">**relfilename**</mark> : 이 관계의 디스크에 있는 파일의 이름입니다. 0은 디스크 파일 이름이 저수준 상태에 의해 결정되는 "매핑된" 관계임을 의미합니다.
* <mark style="color:blue;">**relname**</mark>**&#x20;:** 테이블, 인덱스, 뷰 등의 이름
* <mark style="color:blue;">**relkind**</mark>**&#x20;:**
  * <mark style="color:red;">**`: r`**</mark> = 일반 테이블, <mark style="color:red;">**`i`**</mark> = 인덱스, <mark style="color:red;">**`S`**</mark> = 시퀀스, <mark style="color:red;">**`t`**</mark> = TOAST 테이블, <mark style="color:red;">**`v`**</mark> = 뷰, <mark style="color:red;">**`m`**</mark> = 구체화된 뷰, <mark style="color:red;">**`c`**</mark> = 복합 유형, <mark style="color:red;">**`f`**</mark> = 외부 테이블, <mark style="color:red;">**`p`**</mark> = 파티션된 테이블, <mark style="color:red;">**`I`**</mark> = 파티션된 인덱스

***



## \[요약]

1. pg\_data 폴더 내 특정 날짜의 데이터 파일들이 모두 삭제됨 (원인파악 불가)
2. 그로 인해 No such file or directory 에러 발생되면서 데이터 로깅 및 summary가 제대로 수행되지 않음
3. PG\_CLASS 정보를 조회를 통해 오브젝트 정보 확인
4. 삭제된 파일들만 touch 명령어로 생성 및 PG 재 기동하여 데이터 로깅은 해결
5. 인덱스 파일의 경우 파일 생성 후에도 "pg error could not read block 0 in file" 에러가 발생함
6. 대상 INDEX에 대해 REINDEX 실행
7. 로그인 정상 동작 및 summary 데이터 수집 및 정상 조회

</details>

<details>

<summary><strong>sql 수행 분석 데이터 확인</strong></summary>

### 1.\[트랜잭션SQL]탭은 xapm\_sql\_summay 테이블의 데이터를time, was\_id, txn\_id, db\_id, sql\_id 등등으로 그룹핑 해서 나온 결과

*   10분 구간의 동일 트랜잭션에 대해 SQL이 다르게 수행되었다면 각각 한 줄로 표시됨.

    그러나 \[트랜잭션SQL]탭에서 데이터 선택 시 \[SQL 트랜잭션 요약] 탭에 표시되는 데이터는

    트랜잭션 기준으로 선택된 트랜잭션에서 10분간 수행된 SQL 수행 시간/ 횟수 표시됨

    <figure><img src="../.gitbook/assets/image (458).png" alt=""><figcaption></figcaption></figure>



### 2. 트랜잭션 SQL탭의 SQL 최대 수행시간(초) 값을 SQL 트랜잭션 요약 탭에서 확인이 불가한 문제

*   ➝ 트랜잭션 SQL 탭의 데이터는 조회 조건 내 txn\_sql\_detail -> txn\_sql\_summary 데이터로 표시

    ➝ 트랜잭션 SQL 탭의 데이터는 해당 트랜잭션에서 수행되는 개별 SQL의 수행시간 값으로

    특정 SQL에 대한 수행시간 값을 나타냅니다.

    (트랜잭션 내 SQL 10건 수행 시 각각의 SQL ID 별로 수행시간 값을 저장)

    <figure><img src="../.gitbook/assets/image (460).png" alt=""><figcaption></figcaption></figure>

    ➝ SQL 트랜잭션 요약 탭 데이터는 조회 조건 내 txn\_detail -> txn\_summary 데이터로 표시됩니다.

    ➝ SQL 트랜잭션 요약 탭의 데이터는 해당 트랜잭션별 수행된 전체 SQL의 수행시간 값을 나타냅니다.

    (트랜잭션 내 SQL 10건 수행 시 모든 SQL의 수행시간 값을 더한 값을 저장)

    <figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>



### 3. xapm\_sql\_temporary 테이블의 elapsed\_time 컬럼 값과 xapm\_txn\_temporary 테이블의 sql\_elapse 컬럼 값의 차이점이 명확히 구분되지 않아 문의 (동일한 SQL\_ID 에 대해서)

*   ➝ 2번 답변 내용으로 대체가 가능할 것 같습니다.

    ➝ xapm\_sql\_temporary 테이블의 elapsed\_time : 트랜잭션에서 수행되는 개별 SQL의 수행시간 값

    ➝ xapm\_txn\_temporary 테이블의 sql\_elapse : 트랜잭션에서 수행된 전체 SQL의 수행시간 값을

</details>

<details>

<summary><strong>repoPG의 테이블 별 데이터 사용량 조회 쿼리</strong></summary>

```sql
SELECT nspname || '.' || relname AS "relation",
pg_size_pretty(pg_total_relation_size(C.oid)) AS "total_size"
FROM pg_class C
LEFT JOIN pg_namespace N ON (N.oid = C.relnamespace)
WHERE nspname NOT IN ('pg_catalog', 'information_schema')
AND C.relkind <> 'i'
AND nspname !~ '^pg_toast'
ORDER BY pg_total_relation_size(C.oid) DESC;
```

*

    <div align="left"><figure><img src="../.gitbook/assets/image (70).png" alt=""><figcaption></figcaption></figure></div>

</details>

<details>

<summary><strong>repo오라클 설치 시 권한 설정</strong></summary>

repo user 생성 후 아래 권한 부여해야 합니다. \
ex) 오라클 계정명 intemrax

* grant connect to intermax; -- DB에 connection 할 수 있는 권한
* grant resource to intermax; -- 각종 객체 변경권한 (테이블, 시퀀스, 프로시저 등등)
* grant select any dictionary to intermax; -- 데이터 딕셔너리 조회 권한
* grant create tablespace to intermax; -- tablespace 생성 권한
* grant alter tablespace to intermax; -- tablespace 용량 추가 권한
* grant execute on dbms\_lock to intermax; -- partition drop, create 프로시저 수행 시 필요
* grant create sequence to intermax; -- sequence 생성 권한
* grant alter session to intermax; -- 파라미터 변경 가능 권한
* grant unlimited tablespacce to intermax; -- 모든 테이블스페이스에 할당량을 줄수 있는 권한

</details>

