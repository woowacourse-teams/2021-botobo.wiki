## Redis란?

## Docker에서 Redis 실행하기
```
// 이미지 풀
docker pull redis:alpine

// 네트워크 생성
docker network create redis-net

// 레디스 실행 (앞서 만든 네트워크로 실행)
docker run --name my-redis -p 6379:6379 --network redis-net -v my/folder:/data -d redis:alpine redis-server --appendonly yes

// 레디스 CLI로 레디스 서버에 접속
docker run -it --network redis-net --rm redis:alpine redis-cli -h my-redis
```

## Spring에서 Redis 실행하기
* build.gradle에 의존성 추가
```
implementation 'org.springframework.boot:spring-boot-starter-data-redis'
RedisTemplate vs Repository
```
데이터를 레디스에서 CRUD할 때 두가지 방식이 있다.
* RedisTemplate: 비교적 Low한 방식으로 직접 키값으로 밸류를 set, get하는 방식. 자유도가 높지만 코드가 지저분해지고 통제가 안될 수 있음, Transaction 활용 가능
* Repository: 비교적 추상화된 방식. JPA를 쓰는 것과 비슷한 방식으로 클래스를 엔티티로 만들고 객체를 저장, 관리할 수 있음, Transaction 기능 없음.


### @RedisHash
클래스를 선언하고 @RedisHash를 붙이면 해당 클래스는 인스턴스를 레디스에 저장할 수 있게 됨. 
프로퍼티는 value, timeToLive가 있다.  

value(String): 엔티티가 레디스에 저장될 때의 키값(KeySpace)를 지정. 보통 클래스이름을 쓴다.  
timeToLive(long): TTL(time to live: 데이터가 레디스에 얼만큼의 시간동안 저장되어 있을지)를 지정. -1로 지정하면 지워지지 않는다. default는 -1. 단위는 초. (10으로 설정하면 객체가 저장된 후 10초 뒤 자동으로 삭제된다.)  

@TimeToLive어노테이션도 TTL을 지정하는 기능인데, @TimeToLive와 timeToLive를 둘 다 지정하면 @TimeToLive의 값으로 실제 TTL이 적용된다.   

### @Id  
Id로 지정할 필드에 붙인다. 보통 String으로 선언하지만 다른 타입도 가능.
Id타입이 String타입일때 엔티티의 id를 null로 주면 레디스에서 UUID값을 만들어서 넣어줌.
Long으로 선언하면 랜덤 정수를 넣어주는 듯. 만약 id라는 필드가 있으면 @Id어노테이션을 생략해도 해당 필드가 Id로 인식이 됨. 

### @TimeToLive  
레디스 데이터의 파기시간을 지정하는 TimeToLive(TTL이라고 흔히 부름)을 지정하는 필드에 붙이는 어노테이션.
@RedisHash의 timeToLive 옵션을 통해서도 TTL을 지정할 수 있지만 클래스에 붙이기 때문에 해당 클래스의 모든 인스턴스가 동일한 TTL을 가질 수 밖에 없는 단점이 있다.
@TimeToLive는 필드로 설정하기 때문에 인스턴스마다 TTL값을 다르게 줄 수 있다.  

### Configuration
* cachingConfigurerSupport
```
@Configuration
@EnableCaching
public class CacheConfig extends CachingConfigurerSupport {

    RedisConnectionFactory redisConnectionFactory;

    public CacheConfig(RedisConnectionFactory redisConnectionFactory) {
        this.redisConnectionFactory = redisConnectionFactory;
    }
•••
```

### 참고 자료
* https://www.baeldung.com/spring-multiple-cache-managers  
* https://www.baeldung.com/spring-boot-redis-cache  

## EmbeddedRedis 관련 M1 Mac Issue
이와 관련된 문서는 개인 블로그에 정리하였습니다.
* https://joanne.tistory.com/273

## Redis 관련 명령어
참고 
* https://jhhwang4195.tistory.com/187
* https://freeblogger.tistory.com/10

