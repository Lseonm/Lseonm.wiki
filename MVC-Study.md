### 호출 과정
* JSP -> web -> service -> impl ->  dao(Mapper)

(JSP -> Controller -> service ->serviceImpl -> dao(Mapper) -> DB)

***


### 데이터 형식
* DTO (or VO, or Bean)

각 layer에서 데이터를 주고 받을 때 사용하는 객체

* DTO : Data Transfer Object (getter/setter)
* VO : Value Object (getter만 존재)


***

### 기본 구조 / 개념
* Controller

클라이언트 요청을 받아 service를 호출


@Controller : 이 클래스가 Controller class 임을 명시 


@RequestMapping(" ") : @Controller 선언된 클래스에서 사용 가능
ex) @RequestMapping("/api/post") 인 경우 baseURL/api/post를 호출할 때 이 파일을 확인


* Service

Controller가 요청을 받으면 적절한 Service와 연결해주고, 전달 받은 Service는 DB에 접근하는 DAO(or Mapper)를 이용하여 비즈니스 로직 수행함
 
Service는 interface와 구현 클래스 2개의 파일을 구현해야 함 (ex) service, serviceImpl)

@Service : 이 클래스가 Service 클래스임을 명시


* DAO, Data Access Object (or Mapper)

비즈니스 로직 실행에 필요한 DB 쿼리를 호출하는 파트

DB의 효율적인 커넥션 관리를 위해 비즈니스 로직과 분리해둔 것

* DAO 대신 Mapper를 사용하기도 함

Mybatis에서 Mapper 인터페이스를 제공하고, 이 mapper를 사용하면 일일이 DAO를 만들지 않고 인터페이스만을 이용해서 편하게 개발 가능

SQL문은 *.xml형식으로 저장되어 편리하게 관리할 수 있음

@Mapper : 이 클래스가 Mapper 인터페이스임을 명시

```
namespace : Mapper의 전체 경로

id : Mapper interface의 method 이름과 xml 파일의 id 동일하게 작성

parameterType : 파라미터 타입

resultType : 결과값 반환 타입
``` 
