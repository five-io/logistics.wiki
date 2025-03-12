### 프로젝트 개요 및 목적


### 주요기능 설명


###



### 링크
* [노션링크](https://teamsparta.notion.site/5-I-O-1b12dc3ef51480f392b7c224196b5cae) 
* [테이블명세서](https://teamsparta.notion.site/1b32dc3ef5148072bf4aeefb2f4e2ef0)
* [ERD 명세서](https://teamsparta.notion.site/ERD-1b12dc3ef5148146b9bed3b00a183fdf)
* [도메인 다이어그램](https://www.notion.so/teamsparta/1b32dc3ef51480de83efdaad2e78596f)
* [API명세서](https://teamsparta.notion.site/API-1b32dc3ef5148028916dca66201f9d35) 
* [인프라 설계서](https://teamsparta.notion.site/1b32dc3ef5148093946cc6c80de28ff3)
* [깃 컨벤션](https://www.notion.so/teamsparta/GIT-1b12dc3ef51481918953e64d003b0b2c)
* [역할분담](https://www.notion.so/teamsparta/1b32dc3ef5148001bc69ee4124f548cd)

### 코드 컨벤션 


### 브랜치 전략


### issue/Pull Request 작성 가이드

## 깃 컨벤션

<html>
<body>
<!--StartFragment--><ul>
<li>
<p><strong>Branch</strong></p>
<ol>
<li>release : 배포용 (main)</li>
<li>develop: develop 브랜치 (개발)</li>
<li>feature: 기능 개발 브랜치 (feat/도메인명-기능)</li>
</ol>
</li>
<li>
<p>이슈</p>
</li>
</ul>
<p><img src="attachment:e4e698bc-7c58-414e-88ec-9b8c871ec391:image.png" alt="image.png"></p>
<p><img src="attachment:32a94f7b-a79a-4419-885d-55912d57ac7d:image.png" alt="image.png"></p>
<p>Feature</p>
<p><img src="attachment:63e1c30c-300a-4815-adab-34a5bbd4aee3:image.png" alt="image.png"></p>
<p>Bug</p>
<p><img src="attachment:f6ba1d1d-fcb5-4628-a04f-279c40d9adfe:image.png" alt="image.png"></p>
<ul>
<li>PR</li>
</ul>
<p><img src="attachment:3289518e-262a-42dc-8b6b-f0cbfc4cb3f6:image.png" alt="image.png"></p>
<hr>
<h2>코드 컨벤션</h2>
<p>구글 자바코드 컨벤션 - <a href="https://google.github.io/styleguide/javaguide.html">https://google.github.io/styleguide/javaguide.html</a></p>
<p>IntelliJ 일괄 적용 ( <a href="https://anywaydevlog.tistory.com/110">https://anywaydevlog.tistory.com/110</a>)</p>

구분 | JAVA
-- | --
PascalCase | 클래스,Exception
camelCase | 변수,함수,메소드
UPPER_CASE | 상수변수


<hr>
<hr>
<h2>기타</h2>
<ul>
<li>
<p><strong>기타 공통 사항</strong></p>
<ul>
<li><strong>논리적 삭제 관리</strong>:
<ul>
<li>모든 엔티티에서 deleted_by, deleted_at 필드를 추가하여 논리적 삭제를 관리하며, deleted_at 필드가 null인 데이터만 조회 및 검색에서 사용되도록 로직을 구현합니다.</li>
</ul>
</li>
<li><strong>API 호출 기반 연동</strong>:
<ul>
<li>MSA 환경에서 API 호출을 통해 서비스 간 데이터 연관성을 유지하며, 데이터 변경 시 이를 반영하는 통신 구조를 설계합니다.</li>
</ul>
</li>
<li><strong>트랜잭션 관리</strong>:
<ul>
<li>여러 엔티티가 동시에 업데이트될 경우 트랜잭션을 사용하여 일관성을 유지하며, 실패 시 전체를 롤백 처리합니다.</li>
</ul>
</li>
</ul>
</li>
<li>
<p>개발 요구사항</p>
<ul>
<li>
<p><strong>MSA 기반 아키텍처:</strong></p>
<ul>
<li>모든 주요 기능은 독립적인 마이크로서비스로 개발되어, 각각의 서비스가 독립적으로 배포, 확장, 유지보수될 수 있도록 설계합니다. 다만, 모든 서비스를 MSA로 구성할 필요는 없습니다.</li>
</ul>
</li>
<li>
<p><strong>서비스 간 통신:</strong></p>
<ul>
<li>서비스 간의 통신은 주로 REST API를 통해 이루어집니다. FeignClient를 이용하는 걸 기본 구성으로 권장합니다.</li>
</ul>
</li>
<li>
<p><strong>인프라 확장:</strong></p>
<ul>
<li>시스템 설계는 간결하게 하며 각 MSA 애플리케이션은 수평 확장 될 수 있습니다.</li>
</ul>
</li>
<li>
<p>기술 스택</p>
<ul>
<li><strong>백엔드:</strong> Spring Boot 3.x</li>
<li><strong>데이터베이스:</strong> PostgreSQL 를 권고 드리나, 다른 데이터베이스를 이용하셔도 무방합니다.</li>
<li><strong>빌드 툴:</strong>  Gradle</li>
<li><strong>API 문서화:</strong> 프론트 엔드 개발자가 API 문서만 보고도 개발 할 수 있게 작성하고*,* Swagger 등의 API 문서 자동화 라이브러리를 이용하여 문서 관리를 진행합니다.</li>
<li><strong>API 게이트웨이:</strong> Spring Cloud Gateway를 사용하여 모든 외부 요청을 각 마이크로서비스로 라우팅 합니다.</li>
<li><strong>서비스 디스커버리:</strong> Spring Cloud Eureka를 사용하여 각 마이크로서비스의 위치를 자동으로 발견하고 관리하도록 합니다.</li>
<li><strong>버전 관리:</strong> Git을 이용한 버전 관리 (GitHub, GitLab, Bitbucket 등)</li>
</ul>
</li>
<li>
<p><strong>프로젝트 구조</strong></p>
<ul>
<li><strong>Layered Architecture:</strong> Controller, Service, Domain 계층으로 구성된 클린 아키텍처 권장드리며 DDD 적용을 위한 패키징 개념도 포함될 수 있습니다.</li>
</ul>
</li>
<li>
<p><em>(패키지 구조 샘플)</em></p>
<pre><code class="language-java">com.example.myapp
├── application
│   ├── service
│   │   ├── OrderService.java
│		│		├── UserService.java
│   │   └── OrderMessageService.java
│   ├── dto
│   │   └── OrderDTO.java
├── domain
│   ├── model
│   │   ├── Order.java
│   │   ├── Product.java
│   │   └── ValueObject.java
│   ├── repository
│   │   └── OrderRepository.java
│   └── service
│       └── OrderDomainService.java
├── infrastructure
│   ├── repository
│   │   ├── JpaOrderRepository.java
│   │   ├── OrderRepositoryImpl.java
│   │   └── OrderQueryDSLRepositoryImpl.java
│   ├── client
│   │   └── UserClient.java
│   ├── configuration
│   │   └── DatabaseConfig.java
│   └── messaging
│				├──	OrderMessageConsumer.java
│       └── OrderMessageProducer.java
│
└── presentation
    ├── controller
    │   └── OrderController.java
    └── request
        └── OrderRequest.java

</code></pre>
</li>
<li>
<p><strong>Entity 및 DTO:</strong> 각 기능별로 Entity와 DTO(Data Transfer Object)를 분리하여 관리</p>
</li>
<li>
<p><strong>API 설계:</strong> RESTful API 원칙에 따라 설계</p>
</li>
<li>
<p><strong>도메인 주도 설계(DDD)</strong>: 마이크로서비스는 보통 비즈니스 도메인에 맞춰 분리됩니다. 따라서 요구사항을 바탕으로 각 도메인과 마이크로서비스의 경계를 정의하는 것이 중요합니다.</p>
</li>
<li>
<p><strong>서비스 경계 결정</strong>: 각 마이크로서비스가 어떤 기능을 담당할지, 어떤 서비스 단위로 분리할지 고민해야 합니다.</p>
</li>
<li>
<p><code>OrderRepository</code> 와 <code>JpaOrderRepository</code> 가 왜 따로있나요 ?</p>
<h3><strong>도메인 계층은 비즈니스 로직을 담당하는 곳입니다.</strong></h3>
<p><code>JpaRepository</code>는 JPA의 QueryMethod, JPQL, NativeQuery 같은 특정 기술을 사용하기 때문에, DDD의 관점에서는 <strong>도메인을 벗어난 외부 환경 요소</strong>에 해당합니다.</p>
<p>만약 도메인 계층이 JPA에 직접 의존하면, 향후 JPA가 아닌 다른 기술을 도입할 경우 도메인 계층까지 변경해야 하는 문제가 발생할 수 있습니다.</p>
<p>따라서, 비즈니스 로직 내에서는 <code>JpaRepository</code>를 직접 사용하지 않고, 도메인 계층에서는 데이터 접근 방식만 정의하는 인터페이스(<code>OrderRepository</code>)를 두어 도메인의 독립성을 가져갈 수 있습니다.</p>
<p>그리고 JPA를 사용하는 구체적인 구현체(<code>JpaOrderRepository</code>)는 <strong>Infrastructure 계층</strong>으로 분리하여 관리하는 것이 올바른 설계 방식입니다.</p>
<p><img src="attachment:9aa32133-d1ea-48af-9d9b-a292b3d7184b:%E1%84%8C%E1%85%A6%E1%84%86%E1%85%A9%E1%86%A8_%E1%84%8B%E1%85%A5%E1%86%B9%E1%84%82%E1%85%B3%E1%86%AB_%E1%84%83%E1%85%A1%E1%84%8B%E1%85%B5%E1%84%8B%E1%85%A5%E1%84%80%E1%85%B3%E1%84%85%E1%85%A2%E1%86%B7.drawio_(1).png" alt="계층간 요소에 대한 예시 이미지"></p>
<p>계층간 요소에 대한 예시 이미지</p>
</li>
<li>
<p><code>UserService</code> 와 <code>UserClient</code> 의 차이는 무엇인가요 ?</p>
<p>MSA 환경에서 <code>Order</code> 서비스의 입장에서는 <code>User</code> 서비스는 비즈니스 내부가 아니라 외부 서비스로 간주되므로, <code>User</code>와 관련된 설정은 <code>Infrastructure</code> 계층에 두는 것이 적합합니다.</p>
<p>여기서 문제는, 만약 <code>OrderService</code>가 <code>Infrastructure</code>에 위치한 <code>UserService</code>를 직접 사용하게 되면 Layered Architecture 원칙에 위배된다는 점입니다.</p>
<p>이를 해결하기 위해, <code>UserService</code>는 인터페이스로 정의하고,
실제 FeignClient 와 관련된 로직은 <code>UserClient</code>라는 별도의 파일로 분리하는 것이 좋습니다.</p>
</li>
</ul>
</li>
<li>
<p>데이터베이스</p>
<ul>
<li><strong>테이블 명명 규칙:</strong> 모든 테이블에 p_ 접두사 사용</li>
<li><strong>UUID 사용:</strong> postgres의 경우, 모든 주요 엔티티의 식별자는 UUID를 사용 (유저는 예외) 그 외 데이터베이스는 자율로 구성</li>
<li><strong>분산 데이터베이스:</strong> 마이크로서비스별로 논리적 또는 물리적으로 독립된 데이터베이스를 사용하며, 필요한 경우 분산 데이터베이스 및 데이터 복제를 적용하여 가용성과 성능을 보장합니다.</li>
<li><strong>Audit 필드:</strong> 모든 테이블에 created_at, created_by, updated_at, updated_by, deleted_at, deleted_by 필드를 추가하여 데이터 감사 로그 기록</li>
</ul>
</li>
<li>
<p>보안</p>
<ul>
<li><strong>JWT 인증:</strong> Spring Security와 JWT(Json Web Token)를 이용한 인증 및 권한 관리</li>
<li><strong>권한 확인:</strong> 권한은 요청마다 저장되어 있는 권한 값과 동일한지 체크필요</li>
<li><strong>비밀번호 암호화:</strong> BCrypt 해시 알고리즘을 사용한 비밀번호 암호화</li>
<li><strong>데이터 유효성 검사:</strong> 서버 측 데이터 유효성 검사를 위해 Spring Validator 사용</li>
</ul>
</li>
<li>
<p><strong>기타 공통 사항</strong></p>
<ul>
<li>[ ]  서치에는 검색조건 및 정렬기능이 추가되어 있어야 합니다.
<ul>
<li>[ ]  정렬기능은 기본적으로 생성일순, 수정일순을 기준으로 합니다.</li>
</ul>
</li>
<li>[ ]  서치 기능에는 10건, 30건, 50건 기준으로 페이지에 노출 될수 있습니다. 이외의 건수는 제한하여 기본 10건씩으로 고정합니다.</li>
<li>[ ]  DELETE 호출이 발생하면 각 서비스에서 물리적인 삭제 대신 deleted_at, deleted_by 필드를 이용하여 데이터의 논리적 삭제(Soft delete)를 수행합니다.</li>
<li>[ ]  모든 엔티티에 deleted_at, deleted_by 필드를 추가하여 논리적 삭제를 관리하며, 해당 필드를 통해 삭제되지 않은 데이터만 조회 및 검색 할 수 있도록 로직을 구현합니다.</li>
<li>[ ]  트랜잭션 처리 시, 논리적 삭제에 대한 예외 상황도 고려하여 롤백 등의 처리를 구현합니다.</li>
<li>[ ]  MSA 환경에서 API 호출 기반으로 서비스 간 데이터 연관성을 유지하기 위해, 각 서비스 간에 필요한 연관 데이터를 처리하는 API를 제공하고, 데이터 변경 시 이를 즉시 반영할 수 있도록 서비스 간 통신을 설계해야 합니다.</li>
<li>[ ]  API 호출을 통해 서비스 간 데이터 동기화를 수행할 때, 실패 시 재시도 로직을 구현하여 통신의 신뢰성을 확보해야 합니다.</li>
<li>[ ]  서비스 간 데이터 일관성을 유지하기 위해 추가적인 로직을 구현해야 합니다.</li>
<li>[ ]  여러 개의 엔티티가 동시에 업데이트되거나 생성되는 경우 트랜잭션 처리를 구현해야 합니다. 예를 들어, 주문이 생성되면서 배송이 함께 관리될 때, 하나라도 실패하면 전체를 롤백하는 기능이 필요합니다.</li>
<li>[ ]  테이블 명세서를 작성해주세요.</li>
<li>[ ]  <a href="https://app.diagrams.net/">https://app.diagrams.net/</a> 또는 <a href="https://dbdiagram.io/%EC%9D%84">https://dbdiagram.io/을</a> 통해 ERD를 만들어주세요.</li>
<li>[ ]  <a href="https://app.diagrams.net/">https://app.diagrams.net/</a> 를 사용하여 인프라의 설계도를 작성해주세요.</li>
<li>[ ]  Swagger등의 API 문서 자동화 라이브러리를 적용하고 API 문서를 현행화 합니다.
<ul>
<li>마이크로 서비스별로 문서화 하는것이 기본입니다.</li>
<li>게이트웨이를 통해 각 마이크로서비스의 문서를 전부 볼 수 있게 해주시면 베스트입니다.</li>
</ul>
</li>
<li>[ ]  모든 서비스에 Zipkin을 사용하여 분산 추적을 가능하게 해주세요.</li>
</ul>
</li>
</ul>
<!-- notionvc: be96cdd6-c1ba-47bc-a1b1-132a32366fba --><!--EndFragment-->
</body>
</html>

## 역할 분담

![image (1)](https://github.com/user-attachments/assets/93009060-1634-43ec-9857-a08bab984121)

업체 및 상품: 신예나

배송관리: 문고은

허브, 주문: 김민경 

사용자 및 담당자 관리: 이태훈

슬랙, AI: 양수영
- **Branch**
    1. release : 배포용 (main)
    2. develop: develop 브랜치 (개발)
    3. feature: 기능 개발 브랜치 (feat/도메인명-기능) 

- 이슈

![image.png](attachment:e4e698bc-7c58-414e-88ec-9b8c871ec391:image.png)

![image.png](attachment:32a94f7b-a79a-4419-885d-55912d57ac7d:image.png)

Feature

![image.png](attachment:63e1c30c-300a-4815-adab-34a5bbd4aee3:image.png)

Bug

![image.png](attachment:f6ba1d1d-fcb5-4628-a04f-279c40d9adfe:image.png)

- PR

![image.png](attachment:3289518e-262a-42dc-8b6b-f0cbfc4cb3f6:image.png)

---

## 코드 컨벤션

구글 자바코드 컨벤션 - https://google.github.io/styleguide/javaguide.html

IntelliJ 일괄 적용 ( https://anywaydevlog.tistory.com/110)

| 구분 | JAVA |
| --- | --- |
| PascalCase | 클래스,Exception |
| camelCase | 변수,함수,메소드 |
| UPPER_CASE | 상수변수 |

---

---

## 기타

- **기타 공통 사항**
    - **논리적 삭제 관리**:
        - 모든 엔티티에서 deleted_by, deleted_at 필드를 추가하여 논리적 삭제를 관리하며, deleted_at 필드가 null인 데이터만 조회 및 검색에서 사용되도록 로직을 구현합니다.
    - **API 호출 기반 연동**:
        - MSA 환경에서 API 호출을 통해 서비스 간 데이터 연관성을 유지하며, 데이터 변경 시 이를 반영하는 통신 구조를 설계합니다.
    - **트랜잭션 관리**:
        - 여러 엔티티가 동시에 업데이트될 경우 트랜잭션을 사용하여 일관성을 유지하며, 실패 시 전체를 롤백 처리합니다.
- 개발 요구사항
    - **MSA 기반 아키텍처:**
        - 모든 주요 기능은 독립적인 마이크로서비스로 개발되어, 각각의 서비스가 독립적으로 배포, 확장, 유지보수될 수 있도록 설계합니다. 다만, 모든 서비스를 MSA로 구성할 필요는 없습니다.
    - **서비스 간 통신:**
        - 서비스 간의 통신은 주로 REST API를 통해 이루어집니다. FeignClient를 이용하는 걸 기본 구성으로 권장합니다.
    - **인프라 확장:**
        - 시스템 설계는 간결하게 하며 각 MSA 애플리케이션은 수평 확장 될 수 있습니다.
    - 기술 스택
        - **백엔드:** Spring Boot 3.x
        - **데이터베이스:** PostgreSQL 를 권고 드리나, 다른 데이터베이스를 이용하셔도 무방합니다.
        - **빌드 툴:**  Gradle
        - **API 문서화:** 프론트 엔드 개발자가 API 문서만 보고도 개발 할 수 있게 작성하고*,* Swagger 등의 API 문서 자동화 라이브러리를 이용하여 문서 관리를 진행합니다.
        - **API 게이트웨이:** Spring Cloud Gateway를 사용하여 모든 외부 요청을 각 마이크로서비스로 라우팅 합니다.
        - **서비스 디스커버리:** Spring Cloud Eureka를 사용하여 각 마이크로서비스의 위치를 자동으로 발견하고 관리하도록 합니다.
        - **버전 관리:** Git을 이용한 버전 관리 (GitHub, GitLab, Bitbucket 등)
    - **프로젝트 구조**
        - **Layered Architecture:** Controller, Service, Domain 계층으로 구성된 클린 아키텍처 권장드리며 DDD 적용을 위한 패키징 개념도 포함될 수 있습니다.
    - *(패키지 구조 샘플)*
        
        ```java
        com.example.myapp
        ├── application
        │   ├── service
        │   │   ├── OrderService.java
        │		│		├── UserService.java
        │   │   └── OrderMessageService.java
        │   ├── dto
        │   │   └── OrderDTO.java
        ├── domain
        │   ├── model
        │   │   ├── Order.java
        │   │   ├── Product.java
        │   │   └── ValueObject.java
        │   ├── repository
        │   │   └── OrderRepository.java
        │   └── service
        │       └── OrderDomainService.java
        ├── infrastructure
        │   ├── repository
        │   │   ├── JpaOrderRepository.java
        │   │   ├── OrderRepositoryImpl.java
        │   │   └── OrderQueryDSLRepositoryImpl.java
        │   ├── client
        │   │   └── UserClient.java
        │   ├── configuration
        │   │   └── DatabaseConfig.java
        │   └── messaging
        │				├──	OrderMessageConsumer.java
        │       └── OrderMessageProducer.java
        │
        └── presentation
            ├── controller
            │   └── OrderController.java
            └── request
                └── OrderRequest.java
        
        ```
        
    - **Entity 및 DTO:** 각 기능별로 Entity와 DTO(Data Transfer Object)를 분리하여 관리
    - **API 설계:** RESTful API 원칙에 따라 설계
    - **도메인 주도 설계(DDD)**: 마이크로서비스는 보통 비즈니스 도메인에 맞춰 분리됩니다. 따라서 요구사항을 바탕으로 각 도메인과 마이크로서비스의 경계를 정의하는 것이 중요합니다.
    - **서비스 경계 결정**: 각 마이크로서비스가 어떤 기능을 담당할지, 어떤 서비스 단위로 분리할지 고민해야 합니다.
    - `OrderRepository` 와 `JpaOrderRepository` 가 왜 따로있나요 ?
        
        ### **도메인 계층은 비즈니스 로직을 담당하는 곳입니다.**
        
        `JpaRepository`는 JPA의 QueryMethod, JPQL, NativeQuery 같은 특정 기술을 사용하기 때문에, DDD의 관점에서는 **도메인을 벗어난 외부 환경 요소**에 해당합니다.
        
        만약 도메인 계층이 JPA에 직접 의존하면, 향후 JPA가 아닌 다른 기술을 도입할 경우 도메인 계층까지 변경해야 하는 문제가 발생할 수 있습니다.
        
        따라서, 비즈니스 로직 내에서는 `JpaRepository`를 직접 사용하지 않고, 도메인 계층에서는 데이터 접근 방식만 정의하는 인터페이스(`OrderRepository`)를 두어 도메인의 독립성을 가져갈 수 있습니다.
        
        그리고 JPA를 사용하는 구체적인 구현체(`JpaOrderRepository`)는 **Infrastructure 계층**으로 분리하여 관리하는 것이 올바른 설계 방식입니다.
        
        ![계층간 요소에 대한 예시 이미지](attachment:9aa32133-d1ea-48af-9d9b-a292b3d7184b:제목_없는_다이어그램.drawio_(1).png)
        
        계층간 요소에 대한 예시 이미지
        
    - `UserService` 와 `UserClient` 의 차이는 무엇인가요 ?
        
        MSA 환경에서 `Order` 서비스의 입장에서는 `User` 서비스는 비즈니스 내부가 아니라 외부 서비스로 간주되므로, `User`와 관련된 설정은 `Infrastructure` 계층에 두는 것이 적합합니다.
        
        여기서 문제는, 만약 `OrderService`가 `Infrastructure`에 위치한 `UserService`를 직접 사용하게 되면 Layered Architecture 원칙에 위배된다는 점입니다. 
        
        이를 해결하기 위해, `UserService`는 인터페이스로 정의하고, 
        실제 FeignClient 와 관련된 로직은 `UserClient`라는 별도의 파일로 분리하는 것이 좋습니다. 
        
- 데이터베이스
    - **테이블 명명 규칙:** 모든 테이블에 p_ 접두사 사용
    - **UUID 사용:** postgres의 경우, 모든 주요 엔티티의 식별자는 UUID를 사용 (유저는 예외) 그 외 데이터베이스는 자율로 구성
    - **분산 데이터베이스:** 마이크로서비스별로 논리적 또는 물리적으로 독립된 데이터베이스를 사용하며, 필요한 경우 분산 데이터베이스 및 데이터 복제를 적용하여 가용성과 성능을 보장합니다.
    - **Audit 필드:** 모든 테이블에 created_at, created_by, updated_at, updated_by, deleted_at, deleted_by 필드를 추가하여 데이터 감사 로그 기록
- 보안
    - **JWT 인증:** Spring Security와 JWT(Json Web Token)를 이용한 인증 및 권한 관리
    - **권한 확인:** 권한은 요청마다 저장되어 있는 권한 값과 동일한지 체크필요
    - **비밀번호 암호화:** BCrypt 해시 알고리즘을 사용한 비밀번호 암호화
    - **데이터 유효성 검사:** 서버 측 데이터 유효성 검사를 위해 Spring Validator 사용

- **기타 공통 사항**
    - [ ]  서치에는 검색조건 및 정렬기능이 추가되어 있어야 합니다.
        - [ ]  정렬기능은 기본적으로 생성일순, 수정일순을 기준으로 합니다.
    - [ ]  서치 기능에는 10건, 30건, 50건 기준으로 페이지에 노출 될수 있습니다. 이외의 건수는 제한하여 기본 10건씩으로 고정합니다.
    - [ ]  DELETE 호출이 발생하면 각 서비스에서 물리적인 삭제 대신 deleted_at, deleted_by 필드를 이용하여 데이터의 논리적 삭제(Soft delete)를 수행합니다.
    - [ ]  모든 엔티티에 deleted_at, deleted_by 필드를 추가하여 논리적 삭제를 관리하며, 해당 필드를 통해 삭제되지 않은 데이터만 조회 및 검색 할 수 있도록 로직을 구현합니다.
    - [ ]  트랜잭션 처리 시, 논리적 삭제에 대한 예외 상황도 고려하여 롤백 등의 처리를 구현합니다.
    - [ ]  MSA 환경에서 API 호출 기반으로 서비스 간 데이터 연관성을 유지하기 위해, 각 서비스 간에 필요한 연관 데이터를 처리하는 API를 제공하고, 데이터 변경 시 이를 즉시 반영할 수 있도록 서비스 간 통신을 설계해야 합니다.
    - [ ]  API 호출을 통해 서비스 간 데이터 동기화를 수행할 때, 실패 시 재시도 로직을 구현하여 통신의 신뢰성을 확보해야 합니다.
    - [ ]  서비스 간 데이터 일관성을 유지하기 위해 추가적인 로직을 구현해야 합니다.
    - [ ]  여러 개의 엔티티가 동시에 업데이트되거나 생성되는 경우 트랜잭션 처리를 구현해야 합니다. 예를 들어, 주문이 생성되면서 배송이 함께 관리될 때, 하나라도 실패하면 전체를 롤백하는 기능이 필요합니다.
    - [ ]  테이블 명세서를 작성해주세요.
    - [ ]  https://app.diagrams.net/ 또는 [https://dbdiagram.io/을](https://dbdiagram.io/%EC%9D%84) 통해 ERD를 만들어주세요.
    - [ ]  https://app.diagrams.net/ 를 사용하여 인프라의 설계도를 작성해주세요.
    - [ ]  Swagger등의 API 문서 자동화 라이브러리를 적용하고 API 문서를 현행화 합니다.
        - 마이크로 서비스별로 문서화 하는것이 기본입니다.
        - 게이트웨이를 통해 각 마이크로서비스의 문서를 전부 볼 수 있게 해주시면 베스트입니다.
    - [ ]  모든 서비스에 Zipkin을 사용하여 분산 추적을 가능하게 해주세요.