# JSPD

<details>

<summary><strong>txn_id 데이터가00000000000으로 수집되며, 트랜잭션명이 null로 나옴.</strong></summary>



### \[이슈접수내용]&#x20;

txn\_id 데이터가00000000000으로 수집되며, 트랜잭션명이 null로 나옴.



### \[이슈확인내용]

1. JSPD로그에 \[RegistryTxn:getIndex] TXN\_REGISTRY\_SIZE(..) over 로그가 있는지 확인 요청
2. xapm\_txn\_name 테이블의 로우수가 21만건.
3. jspd.prop.ini 옵션인 TXN\_REGISTRY\_SIZE 가이드 드림. (재기동 필요하며 기본값 10000)

</details>

<details>

<summary><strong>바인드변수 짤리는 이슈 관련 확인</strong></summary>



### \[이슈접수내용]&#x20;

바인드 변수가 잘림 형태로 수집이 되어 관련하여 확인 요청



### \[이슈답변내용]&#x20;

바인드 변수의 설정을 변경하는 BIND\_SIZE에 대한 옵션 크기를 조절했지만 동일하게 짤리는 형태로 수집이 됨. \
확인결과, 바인드 변수 1개당 수집할 수 있는 최대 문자 개수는 255자 이며 (구조상 255이상 수집 불가) utf변환으로 인해 한글은 3byte 영어, 숫자는 1byte의 용량으로 계산되어 수집. \
**BIND\_SIZE 크기의 맥시멈은 8192 byte로 전체 바인드 수집의 영향을 미침.**

*

    <figure><img src="../.gitbook/assets/image (365).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../.gitbook/assets/image (366).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary><strong>성능추이분석 GC지표의 Metaspace usage 수치 변화 문의</strong></summary>

## **\[문의 내용]**&#x20;

metaspace 사용량이(4GB->0.1%) 뚝 떨어졌는데 실제 GC로그 상에 해당 변화는 따로 없어서 관련하여 실제 데이터와 GC로그상이 다를경우가 있는지 확인 요청.

## \[처리 내용]&#x20;

현재 메모리지표가 4바이트로 제한이 되어있어서, 4기가 넘고 확 떨어졌으면 오버플로우 때문에 4바이트 넘어가는 값이 잘려서 남는값만 표현될 수 있다고 답변. \
수정이 필요할경우에는 JSPD와 DG가 수정이 되어야함.

*

    <figure><img src="../.gitbook/assets/image (374).png" alt=""><figcaption></figcaption></figure>

</details>
