> 전 게시물에서 자료가 없어서 아쉽다는 피드백을 받아 자료도 함께 준비했습니다!
## 배경
* '최적화 일지-1' 이후에 **다양한 기능이 추가됨**
  * 검색 창 자동완성 기능
  * 다양한 쿼리에 따라 동적인 script가 추가됨(가중치 계산)
## 문제 상황
<img width="1098" height="412" alt="스크린샷 2025-12-18 11-01-39" src="https://github.com/user-attachments/assets/0b971a76-1170-4730-be17-3eadd98ee5d4" />
<img width="1114" height="402" alt="스크린샷 2025-12-18 11-01-47" src="https://github.com/user-attachments/assets/36a899c8-f028-4cfc-924f-1443ab32d920" />


* ElasticSearch를 사용하여 조회 하는 부분의 api를 테스트했을 때 평균 1.2초 최대 7.1초라는 매우 느린 속도가 관찰되었습니다.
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