## ● Project

SOPT 23rd Appjam 기다릴개 서버 프로젝트



## ● Project spec 정보

Springboot Project

자바 버전 : JAVA 8
ORM 기술 : Hibernate JPA


## ● 서버 정보

|             | 역할                  | 도메인                                            |
| ----------- | --------------------- | ------------------------------------------------- |
| **aws ec2** | API 애플리케이션 서버 | 13.124.201.59                                     |
| **aws rds** | DB 서버               | rsh.cpcceaqwm3sy.ap-northeast-2.rds.amazonaws.com |


## ● 배포 단계 (1차 스펙)

### 1. ec2 접속

```cmd
ssh -i "keyfile" ec2-user@13.124.201.59
```



### 2. 파일전송

```cmd
scp -i "keyfile" "전송할 파일" ec2-user@13.124.201.59:~/
```



### 3. jar 실행

```cmd
java -jar "파일명"
```



## ● Log 설정

### logback 사용

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <include resource="org/springframework/boot/logging/logback/base.xml"/>

    <appender name="dailyRollingFileAppender" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <prudent>true</prudent>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>./log/dowadog.%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>DEBUG</level>
        </filter>

        <encoder>
            <pattern>%d{yyyy:MM:dd HH:mm:ss.SSS} %-5level --- [%thread] %logger{35} : %msg %n</pattern>
        </encoder>
    </appender>

    <logger name="org.springframework.web" level="INFO"/>
    <logger name="com.sopt.dowadog" level="INFO"/>
    <logger name="org.hibernate.sql" level="ERROR"/>

    <root level="INFO">
        <appender-ref ref="dailyRollingFileAppender" />
    </root>
</configuration>
```

- maxHistory : 30일
- Logging 수준 : Debug 이상만 세팅(전역), 각 패키지별 Logging 수준 별도 세팅





## ● Ehcache

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="ehcache.xsd"
         updateCheck="true" monitoring="autodetect"
         dynamicConfig="true">

    <defaultCache
            maxElementsInMemory="10000"
            eternal="false"
            timeToIdleSeconds="120"
            timeToLiveSeconds="120"
            memoryStoreEvictionPolicy="LRU"
            overflowToDisk="false"/>

    <cache name="snapshotData"
           maxElementsInMemory="10000"
           eternal="false"
           maxEntriesLocalHeap="10000"
           maxEntriesLocalDisk="10000"
           diskSpoolBufferSizeMB="20"
           timeToLiveSeconds="600"
           memoryStoreEvictionPolicy="LRU"
           overflowToDisk="false"
           transactionalMode="off">
    </cache>
</ehcache>
```

- defaultCache : 기본 캐시설정 (@Cacheable만 사용시) 
- snapshotData : 공공데이터 조회의 경우 스케줄러를 이용한 스냅샷 데이터이므로 매번 조회하는데 연산을 쓰지 않아도 됨. 이러한 부분에 리소스를 줄이기 위해 ehCache 적용
- 공공데이터 갱신에는 10000건 이하정도의 데이터 객체가 delete/insert 되므로 메모리에저장하는 객체 수 제한을 10000으로 정하였고, 5분의 갱신주기를 가지게끔 하였음. ( delete/insert 사이 과정에 의한 데이터 불일치 가능성때문에 큰 폭으로 설정하지 않음 )

## ● 어노테이션 추가적 사용 설명

### 1. @Scheduled
### 2. @Asyn

- 스프링내에서 별도의 쓰레드에서 실행되면서 비동기로 실행하도록 한다.
- 이 프로젝트 내에서는 fcm을 사용하기 위해서 사용되었다.
조건
1. public 메소드에서 적용
2. 같은 클래스 안에서 async 메소드를 호출하는 셀프 호출의 경우 작동하지 않는다.
3. 기본적으로 리턴 타입이 없는 메소드의 경우 void 로 처리하지만 리턴타입이 있는 경우 Future 객체에 실체 리턴값 넣어서 리턴타입이 있는 메소드로 적용함
4. Application 클래스에 @EnableAsync를 추가해준다.
### 3. @OneToMany 와 @ManyToOne의 어노테이션 사용으로 인한 무한참조
-해결방법
도메인 클래스 상단에 다음과 같은 어노테이션 붙이기
1) @JsonIdentityInfo(generator= ObjectIdGenerators.IntSequenceGenerator.class, property="@id")

이 결과는 @id 프로퍼티를 갖은 1씩 증가된 아이디가 생성된다. 그 이유는 Jackson이 자동으로 증가는 아이디를 형성하였기 때문이다. 이 결과 값은 클라이언트에 쓸모 없는 값임으로 이거 없이 데이터를 가져오는 방법은 밑 해결방법을 이용했더니 해결되었다.

도메인 클래스 상단에 다음과 같은 어노테이션 붙이기
2) @JsonIdentityInfo(generator = ObjectIdGenerators.PropertyGenerator.class, property = "id", scope=Animal.class
다음과 같은 방법은 Jackson이 기존의 id 값을 속성으로 잡고 독립적인 scope를 정해서 데이터를 가져올 수 있도록 하였다.

### 4. ec2에 spring 내장 톰캣을 이용해서 jar파일로 실행되는 프로젝트에 letsencrypt로 https 설정하기
#### 문제 발생

문제 1 : Self-Certificated된 인증서의 문제 

문제 2 : 스프링의 내장 톰캣에 적용하는 방법

#### 해결방안

문제 1에 대한 해답 : 최초에 시도했던 방법으로, local에 직접 trust-group을 만들고 keytool을 이용해서 나 스스로 인증된 certification파일을 만들어서 이를 통해 스스로 인증된 https 통신을 시도하는 방식이다. 이 방식의 경우 spring의 내장 톰캣에 직접 붙일 수 있었고, application.properties 파일에 ssl관련 설정을 넣어주면 작동하는 방식이었기 때문에 굉장히 편리했지만 외부에서 접근하지 못했다. 그래서 우선 Self-Certification 문제를 해결하기 위해 무료 ssl인증서를 발급해주는 letsencrypt를 이용해서 인증서를 발급받아서 처리하는 것을 시도했다. 공인 인증된 trust-group을 통해 발급받은 인증서이기 때문에 외부에서도 접근할 수 있었다.

문제 2에 대한 해답 : letsencrypt를 통해 발급받은 인증서를 spring의 내장톰캣에 붙여보려는 시도를 해봤으나 성공하지 못해서 찾아낸 방법이 앞에 외장proxy서버를 두고 외장 proxy서버 뒤에 우리의 WAS서버를 위치하게 해서 요청을 redirect받는 방식을 이용했다. nginx 서버에 ssl 설정을 해두고 443포트를 열어두었다. 그리고 80포트로 오는 요청을 443포트로 전환해서 오게만들고, 443포트로 받은 요청을 뒤에 위치해잇는 WAS서버의 8080포트로 redirect하는 방식으로 https를 우리의 WAS서버에 적용하는 것에 성공했다.
## ● 패키지 설명

| 패키지 명                    | 간략한 설명                                                  |
| ---------------------------- | ------------------------------------------------------------ |
| com.sopt.dowadog.annotation  | 사용자 인증을 위한 어노테이션                                |
| com.sopt.dowadog.aop         | - 사용자 인증을 위한 어노테이션의 포인트컷 적용 시점(CRUD 중 R을 뺀 나머지에 적용하기 위해 사용) <br/>-보호소 웹 인증에 대한 포인트 컷 적용<br/>-푸시 알람및 신청서에 대한 시스템 사용 히스토리(추후 구현 예정) |
| com.sopt.dowadog.config      | -jpa 설정 <br/>- restTemplate 사용을 위해 설정<br />-캐시 사용 위한 설정 |
| com.sopt.dowadog.controller  | 컨트롤러 관련 클래스                                         |
| com.sopt.dowadog.enumeration | 우편함 종류와 토큰에 대한 expired 기간 지정                  |
| com.sopt.dowadog.model       | dto, 도메인 관련 클래스                                      |
| com.sopt.dowadog.repository  | Repository 관련한 클래스                                     |
| com.sopt.dowadog.scheduler   | 푸시알람과 공공데이터 업뎃을 위한 스케듈러 관련 클래스       |
| com.sopt.dowadog.service     | 서비스 관련 클래스                                           |
| com.sopt.dowadog.specifation | 필터와 검색을 위한 criteria 적용 클래스                      |
| com.sopt.dowadog.util        | fcm 사용을 위한 async 적용한 클래스,단방향/양방향 암호화를 위한 클래스,S3 주소를 위한 클래스, responsemessage와 statuscode를 위한 클래스 |
## ● BASE URL
https://waitforudog.ml

## ● 보호소용 웹사이트
https://waitforudog.ml/care/login.html


## ● 기다릴개 서버 API


- 회원가입
     - [ID 중복검사](https://github.com/DowaDog/Server/wiki/ID-%EC%A4%91%EB%B3%B5-%EA%B2%80%EC%82%AC#wiki-pages-box)
     - [Email 중복검사](https://github.com/DowaDog/Server/wiki/Email-%EC%A4%91%EB%B3%B5-%EA%B2%80%EC%82%AC)
     - [회원가입](https://github.com/DowaDog/Server/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
- 로그인
     - [로그인](https://github.com/DowaDog/Server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)
     - [JWT 토큰 리프레쉬](https://github.com/DowaDog/Server/wiki/JWT-%ED%86%A0%ED%81%B0-%EB%A6%AC%ED%94%84%EB%A0%88%EC%89%AC)
- 컨텐츠
     - [카드뉴스 상식 리스트 조회](https://github.com/DowaDog/Server/wiki/%EC%B9%B4%EB%93%9C%EB%89%B4%EC%8A%A4-%EC%83%81%EC%8B%9D-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
     - [카드뉴스 교육 리스트 조회](https://github.com/DowaDog/Server/wiki/%EC%B9%B4%EB%93%9C%EB%89%B4%EC%8A%A4-%EA%B5%90%EC%9C%A1-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
     - [카드뉴스 컨텐츠 상세 조회](https://github.com/DowaDog/Server/wiki/%EC%B9%B4%EB%93%9C%EB%89%B4%EC%8A%A4-%EC%BB%A8%ED%85%90%EC%B8%A0-%EC%83%81%EC%84%B8%EC%A1%B0%ED%9A%8C)
     - [카드뉴스 스크랩](https://github.com/DowaDog/Server/wiki/%EC%B9%B4%EB%93%9C%EB%89%B4%EC%8A%A4-%EC%8A%A4%ED%81%AC%EB%9E%A9)
     - [카드뉴스 교육이수 여부 등록](https://github.com/DowaDog/Server/wiki/%EC%B9%B4%EB%93%9C%EB%89%B4%EC%8A%A4-%EA%B5%90%EC%9C%A1%EC%9D%B4%EC%88%98-%EC%97%AC%EB%B6%80-%EB%93%B1%EB%A1%9D)
- 커뮤니티
     - [커뮤니티 글 리스트 조회](https://github.com/DowaDog/Server/wiki/%EC%BB%A4%EB%AE%A4%EB%8B%88%ED%8B%B0-%EA%B8%80-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
     - [커뮤니티 글 상세조회](https://github.com/DowaDog/Server/wiki/%EC%BB%A4%EB%AE%A4%EB%8B%88%ED%8B%B0-%EA%B8%80-%EC%83%81%EC%84%B8%EC%A1%B0%ED%9A%8C)
     - [커뮤니티 글 생성](https://github.com/DowaDog/Server/wiki/%EC%BB%A4%EB%AE%A4%EB%8B%88%ED%8B%B0-%EA%B8%80-%EC%83%9D%EC%84%B1)
     - [커뮤니티 글 수정](https://github.com/DowaDog/Server/wiki/%EC%BB%A4%EB%AE%A4%EB%8B%88%ED%8B%B0-%EA%B8%80-%EC%88%98%EC%A0%95)
     - [커뮤니티 글 삭제](https://github.com/DowaDog/Server/wiki/%EC%BB%A4%EB%AE%A4%EB%8B%88%ED%8B%B0-%EA%B8%80-%EC%82%AD%EC%A0%9C)
     - [특정 커뮤니티 글의 댓글 작성](https://github.com/DowaDog/Server/wiki/%ED%8A%B9%EC%A0%95-%EC%BB%A4%EB%AE%A4%EB%8B%88%ED%8B%B0-%EA%B8%80%EC%9D%98-%EB%8C%93%EA%B8%80-%EC%9E%91%EC%84%B1)
     - [특정 커뮤니티 글의 댓글 리스트 조회](https://github.com/DowaDog/Server/wiki/%ED%8A%B9%EC%A0%95-%EC%BB%A4%EB%AE%A4%EB%8B%88%ED%8B%B0-%EA%B8%80%EC%9D%98-%EB%8C%93%EA%B8%80-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
     - [댓글 수정](https://github.com/DowaDog/Server/wiki/%EB%8C%93%EA%B8%80-%EC%88%98%EC%A0%95)
     - [댓글 삭제](https://github.com/DowaDog/Server/wiki/%EB%8C%93%EA%B8%80-%EC%82%AD%EC%A0%9C)
- A안_공공API 유기동물
     - [공공API 긴급 유기동물 리스트 조회](https://github.com/DowaDog/Server/wiki/%EA%B3%B5%EA%B3%B5API-%EA%B8%B4%EA%B8%89-%EC%9C%A0%EA%B8%B0%EB%8F%99%EB%AC%BC-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
     - [공공API 유기동물 조건별 검색](https://github.com/DowaDog/Server/wiki/%EA%B3%B5%EA%B3%B5API-%EC%9C%A0%EA%B8%B0%EB%8F%99%EB%AC%BC-%EC%A1%B0%EA%B1%B4%EB%B3%84-%EA%B2%80%EC%83%89)
     - [공공API 유기동물 상세 조회](https://github.com/DowaDog/Server/wiki/%EA%B3%B5%EA%B3%B5API-%EC%9C%A0%EA%B8%B0%EB%8F%99%EB%AC%BC-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)
- 유기동물
     - [(검색,스토리,필터)유기 동물 리스트 조회](https://github.com/DowaDog/Server/wiki/%5B%EA%B2%80%EC%83%89,%EC%8A%A4%ED%86%A0%EB%A6%AC,%ED%95%84%ED%84%B0%5D%EC%9C%A0%EA%B8%B0-%EB%8F%99%EB%AC%BC-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
     - [긴급 유기동물 조회](https://github.com/DowaDog/Server/wiki/%EA%B8%B4%EA%B8%89%EC%9C%A0%EA%B8%B0%EB%8F%99%EB%AC%BC-%EC%A1%B0%ED%9A%8C)
     - [유기동물 상세정보 조회](https://github.com/DowaDog/Server/wiki/%EC%9C%A0%EA%B8%B0%EB%8F%99%EB%AC%BC-%EC%83%81%EC%84%B8%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)
     - [유기동물 해시태그 검색](https://github.com/DowaDog/Server/wiki/%EC%9C%A0%EA%B8%B0%EB%8F%99%EB%AC%BC-%ED%95%B4%EC%8B%9C%ED%83%9C%EA%B7%B8-%EA%B2%80%EC%83%89)
     - [유기동물 좋아요 추가/취소](https://github.com/DowaDog/Server/wiki/%EC%9C%A0%EA%B8%B0%EB%8F%99%EB%AC%BC-%EC%A2%8B%EC%95%84%EC%9A%94-%EC%B6%94%EA%B0%80---%EC%A2%8B%EC%95%84%EC%9A%94-%EC%B7%A8%EC%86%8C)
- 신청서
     - [직접신청](https://github.com/DowaDog/Server/wiki/%EC%A7%81%EC%A0%91%EC%8B%A0%EC%B2%AD)
     - [온라인신청](https://github.com/DowaDog/Server/wiki/%EC%98%A8%EB%9D%BC%EC%9D%B8-%EC%8B%A0%EC%B2%AD)
- 마이페이지
     - [마이페이지 조회](https://github.com/DowaDog/Server/wiki/%EB%A9%94%EC%9D%B8%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%A1%B0%ED%9A%8C)
     - [사용자 정보 조회](https://github.com/DowaDog/Server/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)
     - [사용자 정보 수정](https://github.com/DowaDog/Server/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95)
     - [사용자 입양동물 리스트 조회](https://github.com/DowaDog/Server/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9E%85%EC%96%91%EB%8F%99%EB%AC%BC-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
     - [사용자 입양동물 정보 상세 조회](https://github.com/DowaDog/Server/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9E%85%EC%96%91%EB%8F%99%EB%AC%BC-%EC%A0%95%EB%B3%B4-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)
     - [사용자 입양동물 수정](https://github.com/DowaDog/Server/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9E%85%EC%96%91%EB%8F%99%EB%AC%BC-%EC%88%98%EC%A0%95)
     - [사용자 좋아요 리스트 조회](https://github.com/DowaDog/Server/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A2%8B%EC%95%84%EC%9A%94-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
     - [사용자 스크랩 리스트 조회](https://github.com/DowaDog/Server/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%8A%A4%ED%81%AC%EB%9E%A9-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
     - [사용자 쓴 글 리스트 조회](https://github.com/DowaDog/Server/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%93%B4-%EA%B8%80-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
     - [사용자 우체통 조회](https://github.com/DowaDog/Server/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9A%B0%EC%B2%B4%ED%86%B5-%EC%A1%B0%ED%9A%8C)
     - [사용자 우체통 읽음 처리](https://github.com/DowaDog/Server/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9A%B0%EC%B2%B4%ED%86%B5-%EC%9D%BD%EC%9D%8C%EC%B2%98%EB%A6%AC)
- 메인페이지
     - [메인페이지 조회](https://github.com/DowaDog/Server/wiki/%EB%A9%94%EC%9D%B8%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%A1%B0%ED%9A%8C)
     - [메인페이지 조회 후 통신](https://github.com/DowaDog/Server/wiki/%EB%A9%94%EC%9D%B8-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%A1%B0%ED%9A%8C-%ED%9B%84-%ED%86%B5%EC%8B%A0)
