> 전 게시물에서 자료가 없어서 아쉽다는 피드백을 받아 자료도 함께 준비했습니다!
## 배경
* '최적화 일지-1' 이후에 **다양한 기능이 추가됨**
  * 검색 창 자동완성 기능
  * 다양한 쿼리에 따라 동적인 script가 추가됨(가중치 계산)
## 문제 상황
<img width="1098" height="412" alt="스크린샷 2025-12-18 11-01-39" src="https://github.com/user-attachments/assets/0b971a76-1170-4730-be17-3eadd98ee5d4" />
<img width="1114" height="402" alt="스크린샷 2025-12-18 11-01-47" src="https://github.com/user-attachments/assets/36a899c8-f028-4cfc-924f-1443ab32d920" />


* ElasticSearch를 사용하여 조회 하는 부분의 api를 테스트했을 때 **평균 1.2초 최대 7.1초라는 매우 느린 속도**가 관찰되었습니다.
* 현재 상황에서 병목지점이 있음을 예상하고 최적화를 진행했습니다.

## 1차 해결
* Tomcat의 쓰레드 풀의 개수를 확장
```server:
  tomcat:
    threads:
      max: 300        # 최대 스레드 수
      min-spare: 50   # 최소 대기 스레드
    accept-count: 100 # 큐 대기 요청 수 
```

### 결과
<img width="1087" height="607" alt="스크린샷 2025-12-18 11-06-15" src="https://github.com/user-attachments/assets/ea5169e2-3b18-4733-8956-b95165e61c0d" />
<img width="1036" height="377" alt="스크린샷 2025-12-18 11-06-27" src="https://github.com/user-attachments/assets/47db2291-873d-4604-9b97-e926be2c4a54" />

* 전체적인 요청의 50th pct 부분의 **응답 속도는** 향상했습니다. **(986ms -> 381ms)**
* 하지만 max가 여전히 7초대로 **병목**은 여전히 존재한다고 생각했습니다.
### 결과 해설
* tomcat의 쓰레드 풀 확장으로 대기를 지속적으로 하지 않고 처리할 수 있어서 전체적인 응답 속도 증가**(약2.6배)
* 응답 속도는 증가 했지만 대규모 쓰레드로 인한 메모리 오버헤드 우려
* 결론적으로 **병목을 해결하지 못함**

## ElasticSearch 부분 커넥션, 쓰레드 풀의 병목??
* 이부분에서 ElasticSearch의 **커넥션 또는 내부 쓰레드 풀의 병목을 예상하였습니다.**
### 시도
* `ElasticSearchConfig` 확인
``` RestClient restClient = RestClient.builder(host)
.setRequestConfigCallback(requestConfigBuilder ->
            requestConfigBuilder
           .setConnectTimeout(10000)
           .setSocketTimeout(60000)
)
.setHttpClientConfigCallback(httpClientBuilder ->
             httpClientBuilder
            .setMaxConnTotal(100)  // 최대 연결 수
            .setMaxConnPerRoute(100)  // 라우트당 최대 연결 수
)
.build();
```
* 이부분은 Connection 수가 100으로 문제가 없었습니다.

* ElasticSearch 내부의 쓰레드 풀 확인
```
kkm06100@kkm06100-550XED:~/frontend$ curl -X GET "http://localhost:9200/_cat/thread_pool/search?v"
node_name    name   active queue rejected
e2feb59eb8f1 search      0     0        0
```
* 이부분도 역시 문제가 없었습니다.

## 2차 해결
* ElasticSearch에서 content에 edge-ngram인덱싱 제거
* 게시물 검색 시 컨텐츠 제외
### 결과
<img width="1034" height="375" alt="스크린샷 2025-12-18 22-30-39" src="https://github.com/user-attachments/assets/7a8192c9-ab34-4b66-b073-6c883c128dc6" />
<img width="1045" height="584" alt="스크린샷 2025-12-18 22-30-26" src="https://github.com/user-attachments/assets/663f48f2-d636-478c-8350-9238da5101d7" />

* **전체 요청의 평균 응답시간이 1202ms ->  137ms로 총 8.8배 향상 했습니다.**
* 50th pct의 **응답 속도 14ms로** 캐시 없이 매우 빠른 조회를 했습니다.

### 개선여지
<img width="1552" height="134" alt="image" src="https://github.com/user-attachments/assets/44df7ebd-f1af-4aff-b01c-2e328b549c64" />

* 50th pct는 14인데에 반해 max는 3초 가까이 되는 모습을 볼 수 있습니다.
* 또한 응답시간의 표준 편차는 308로 매우 높습니다. 

> 이러한 사실로 미루어보아 **MajorGC의 STW(StopTheWorld)로 인한 병목**으로 예상되며, 이를 해결하기 위해 **GC 튜닝**을 해야할 것으로 예상됩니다.
 

## 배운점
* **ElasticSearch에서 인덱싱을 컨텐츠같이 큰 필드에다 두 개 씩** 넣는 것은 시스템을 느리게 하고 병목지점이 될 수 있다는 것을 알았습니다.
* **톰캣의 블로킹 IO구조와 제한된 스레드에서 발생하는 블로킹**이 응답시간에 주는 영향을 알았습니다.
* 스레드 수를 cpu코어 수 보다 훨씬 높히는 것은 컨텍스트 스위칭 때문에 성능이 저하된다고 들었는데 **요청이 정말 많은 경우에는 오히려 응답률을 높힐 수 있다는 사실을 알게되었습니다.**
* tomcat 최대 쓰레드 수 조정을 통해 평소 관심없었던 js의 논블로킹 모델을 찾아보게 되었고 이를 **통해 동기, 비동기 처리의 장단점을 학습했습니다.**
* 전체 에러의 60% ~ 90%는 **휴먼 에러**라는 글을 본적이 있는데 이번에 최적화를 하면서 제가 잘못 설계한 부분을 알게 되었습니다.
* 단일 조회를 할때는 정말 빠르게 결과가 나와서 병목을 눈치채지 못했는데 부하테스트를 함으로써 **잠재적인 문제를 해결하는 방법을 배웠습니다.**

--- 
## P.S
* 최적화의 결과를 위주로 설명하다보니 기술에 대한 설명을 하지 않은 부분이 많은데 이 부분은 따로 블로그를 통해 작성하도록 하겠습니다!(tomcat, edge-ngram 인덱싱 등)
* 부하테스트는 정확한 성능을 관측하기 위해서 서버에서 **별도의 캐시 없이** 똑같은 조건에서 실행했습니다. **(60초 동안 60000 요청, 단일 노드)**
* 잘못된 정보, 기록이 있다면 얼마든지 **지적해주세요.**