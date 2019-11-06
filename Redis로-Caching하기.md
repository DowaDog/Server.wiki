## Redis 로 caching 하기
### 도입 배경
서비스의 핵심 기능 중 하나인 입찰(Bid)은 특정 시간 (마감 시간) 에 요청이 집중될 수 있는 특징이 있다. MySQL에 입찰과 관련된 별도의 테이블을 만들어 관리를 하려고 했지만 입찰 때마다 DB에 쿼리를 날리는 것이 비효율적이라는 생각이 들었다. 최종 낙찰된 상태를 DB에 반영하기 전까지 경매 별 입찰 최고가를 caching 하기 위해 Redis를 사용했다.
Redis는 다음과 같은 자료형들을 제공한다.
1. String
2. List
3. Set
4. Sorted Set
5. Hash
이 중 경매의 id 별로 현재 최고 입찰가 정보를 관리하기 위해 Hash를 사용했다.
추가로 증감 연산의 경우, GET과 SET 연산을 통해 수행할 수도 있지만, 여러 클라이언트가 같은 key에 대해 작업을 수행할 경우 integrity 가 깨질 수 있다. Redis에서는 이런 상황을 방지하기 위해 자료형 별로 atomic한 연산을 보장하는 INCR 을 제공한다.
Spring boot 에서 Redis를 사용하기 위해
org.springframework.boot:spring-boot-starter-data-redis
group: 'it.ozimov', name: 'embedded-redis', version: '0.7.2'
위 두 dependency를 build.gradle에 추가해 주었다.
Redis에서 사용하는 쿼리를 RedisTemplate 이라는 클래스를 사용해서 그대로 사용할 수도 있지만 학습 비용을 최대한 없애고 기존에 JpaRepository를 사용하는 것처럼 Redis 서버와 통신하기 위해 @EnableRedisRepository 와 @RedisHash 애너테이션을 사용했다.
Redis 서버와 정상적으로 connection이 수립되고, 기능이 동작하는 것을 확인하기 위해 별도의 test를 작성했다.
<br />

![image](https://obosa.s3.ap-northeast-2.amazonaws.com/obosa/readme/redis_test.PNG(21 kB)
https://obosa.s3.ap-northeast-2.amazonaws.com/obosa/readme/redis_test.PNG
)
- **어려웠던 점**
Redis와 연동되는 repository가 CrudRepository를 extends 해야 하는데, field 값을 기준으로 sorting 해서 결과를 받을 수 있는 findAllByOrderByBidCount() 와 같은 메서드의 경우 JpaRepository에서 제공하기 때문에 사용할 수 없었다.
---
<br />