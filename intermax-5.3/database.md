# Database

<details>

<summary><strong>Apache Repository 서버의 SSH 접속하여 프로시저 추가 하는 방법</strong></summary>



* 고객사 지원시 외부 DB tool이 없을 경우 프로시저의 수정을 console로 하기가 어려워서, 해당 Repository 서버에 접속하여 프로시저를 수정 하는 방법 공유

***



1. 해당 Repository 서버에 SSH로 접속을 한다.
2. vi (수행될이름).sql 내용안의 수정된 프로시저의 내용을 넣어준다.
3. ./psql -h 127.0.0.1 -p 5430 -d intermax < (수행될이름).sql
4.  암호를 입력 후 'CREATE FUNCTION' 확인한다.

    <div align="left"><figure><img src="../.gitbook/assets/image (350).png" alt=""><figcaption></figcaption></figure></div>
5.  외부 DB tool이 없다면, console로 접속하여 하단의 쿼리를 입력 후 프로시저의 내용이 수정되었는지 확인한다.

    <figure><img src="../.gitbook/assets/image (351).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../.gitbook/assets/image (352).png" alt=""><figcaption></figcaption></figure>

```sql
SELECT prosrc 
FROM pg_proc 
WHERE proname = '(수정 프로시저이름)' AND pronamespace 
= (SELECT oid FROM pg_namespace WHERE nspname = 'public');
```

</details>
