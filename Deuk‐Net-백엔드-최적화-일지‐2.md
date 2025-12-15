> 전 게시물에서 자료가 없어서 아쉽다는 피드백을 받아 자료도 함께 준비했습니다!
## 배경
* '최적화 일지-1' 이후에 **다양한 기능이 추가됨**
  * 검색 창 자동완성 기능
  * 다양한 쿼리에 따라 동적인 script가 추가됨(가중치 계산)
## 문제 상황
(tomcat 스레드 풀 확장 전 수치화 사진)
* 요청 전체가 느리지만 특히 **ElasticSearch를 사용하는 부분**의 API의 지연시간이 가장 높게 관찰됨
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
(tomcat 쓰레드 풀 확장 후 사진)
* 전체적인 요청의 응답시간 향상
* 하지만 ElasticSearch 부분의 병목은 여전히 존재
### 결과 해설
* tomcat의 쓰레드 풀 확장으로 대기를 지속적으로 하지 않고 처리할 수 있어서 전체적인 응답 속도 증가(수치화 꼭 추가할 것)
* 응답 속도는 증가 했지만 대규모 쓰레드로 인한 메모리 오버헤드 우려
* 결론적으로 ElasticSearch 부분의 병목을 해결하지 못함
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
## 진짜 문제
* ElasticSearch에서 역인덱싱을 