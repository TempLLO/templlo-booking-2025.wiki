### 1. 문제상황

```java
The bean 'templeRepository', defined in `com.templlo.service.temple.repository.TempleRepository` 
defined in `**@EnableJpaRepositories**` declared on `JpaRepositoriesRegistrar.EnableJpaRepositoriesConfiguration`, 
could not be registered. A bean with that name has already been defined in 
`**@EnableElasticsearchRepositories**` declared on `ElasticsearchRepositoriesRegistrar.EnableElasticsearchRepositoriesConfiguration` 
and overriding is disabled.
```

이는 @EnableJpaRepositories와 @EnableElasticsearchRepositories가 동일한 TempleRepository를 스캔하면서 Bean 중복 등록 문제가 발생한다는 오류였습니다. 그래서 리포지토리를 명확히 분리하고 충돌을 방지하기 위해, 각 리포지토리의 패키지 스캔 경로를 분리도 해보고 여러 방법을 시도해봤지만 해결 되지 않았는데요 문제는 다음과 같았습니다.
![elastic 1](https://github.com/user-attachments/assets/8901772f-522b-48d4-b82d-519b8e34a379)


@Entity(JPA)와 @Document (ElasticSearch) 가 같이 사용되고 있었기 때문입니다.  

### 2.  해결 방법

- JPA와 Elasticsearch는 각각 다른 데이터 저장소를 다루는 기술이기 때문에, 동일한 엔티티를 두 기술에서 사용하는 경우에는 다음 사진과 같이 별도로 정의해야 합니다.

![elastic 2](https://github.com/user-attachments/assets/646c6ccc-daa8-4034-bc4e-677f14a09b8f)
![elastic 3](https://github.com/user-attachments/assets/07a69200-d588-4ced-94bd-b0902ec94e32)


한마디로 한 클래스에 @Entity(JPA)와 @Document (ElasticSearch) 이 어노테이션들을 동시에 쓸 수 없다는 뜻입니다. 

- 이는 JPA와 Elasticsearch가 데이터를 다루는 방식과 저장소의 특성이 다르기 때문인데요
    - JPA: 관계형 데이터베이스(RDBMS)를 대상으로 동작하며, 데이터베이스 스키마와 연동됩니다. @Entity, @Table, @Column 등의 어노테이션은 데이터베이스 테이블과의 매핑을 설정합니다.
    - Elasticsearch: NoSQL 기반의 검색 엔진으로, 문서(document) 형태의 데이터를 다룹니다. 여기서는 @Document와 같은 어노테이션을 사용해 인덱스를 정의하며, RDBMS의 테이블 개념과는 다릅니다.