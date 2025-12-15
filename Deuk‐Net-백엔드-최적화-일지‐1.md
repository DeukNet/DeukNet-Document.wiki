## 1차 최적화
189ms -> 35ms 총 **5.4배 향상!**
> ### 병목 배경
* 빠른 개발 속도를 위해 N+1 쿼리를 허용
* PostSearch api 호출 시 -> **189ms**
> ### 해결
* N+1 유발 코드 제거 -> **35ms**

## 2차 최적화
1초당 244.6 요청 동안 50th pct 1281ms -> 33ms **(38.8배 향상)**

동일한 상황에서 95th pct 1902ms -> 148ms **(12.8배 향상)**
> ### 병목 배경
* 단일 요청에서는 문제가 없었으나
* Elastic의 max connection pool은 100이었으나
* 서비스 코드에서 조회 시 `@Transactional(readOnly=true)`에서 **hikari의 connectionPool(10개)** 을 참조하면서 API 전체에 병목이 발생
* 요청 시간 -> **1281ms**
> ### 해결
* `Transactional(readOnly=true)`제거 -> **33ms**

---
## 새로 배운 사실
* N+1 코드로 인한 네트워크 오버헤드로 인해 애플리케이션의 효율성이 저하 될 수 있다는 것을 알게 되었습니다.
* `@Transactional(readOnly=true)`를 쓰면 조회 부분에서 문제가 없을 것이라고 생각했는데 일반 `@Transactional` 뿐만이 아니라 `@Transactional(readOnly=true)`도 커넥션을 참조하여 병목 지점이 생길 수 있다는 사실을 깨달았습니다.
* `@Transactional(readOnly=true)`와 `@Transactional`의 차이점이 **더티체킹, 플러시 모드**를 통한 자동 쿼리 요청 방지라는 것을 알게 되었습니다.

## 링크
https://github.com/DeukNet/DeukNet-BE