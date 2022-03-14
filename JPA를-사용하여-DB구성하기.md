## 목차
[0. JPA란](#JPA란)

[1. 환경설정](#1.-환경설정)

[2. 기본엔티티 만들기](#2.-기본엔티티-만들기)

[3. annotation 활용하기 - 1](#3.-annotation-활용하기---1) 

[4. 테이블 간 연관관계 매핑하기](#4.-테이블-간-연관관계-매핑하기) 

[5. annotation 활용하기 - 2](#annotation-활용하기--2)

[6. Builder 사용하기](#Builder-사용하기) 

[7. 상속](#상속) 

## 0. JPA란

-JPA소개
    - DB를 java의 collection 처럼 불러오고 받아올 수 있는 방법
    - JPA : JAVA Persistance API
    - 자바 진영의 ORM 기술 표준

- JPA 동작
    1. 저장
        - JPA는 JDBC API를 활용하여 DB와 통신
    2. 조회
        - JPA는 column 의 mapping 정보를 바탕으로 조회, ResultSet을 DB에서 얻음

- JPA의 장점
    - SQL중심적인 개발에서 객체 중심으로 개발
    - 생산성
    - 유지보수
    - 패러다임의 불일치 해결(방언 기능)
    - 성능
    - 데이터 접근 추상화와 벤더 독립성
    - 표준


## 1. 환경설정
1. GradleProject 생성
2. `Build.gradle` 의 `dependencies`에 추가
    ```java
        implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    ```
3. `src / main / resources / application.properties` 에 추가
    
    ```java
    spring.jpa.hibernate.naming.implicit-strategy=org.springframework.boot.orm.jpa.hibernate.SpringImplicitNamingStrategy
    spring.jpa.hibernate.naming.physical-strategy=org.springframework.boot.orm.jpa.hibernate.SpringPhysicalNamingStrategy

    spring.jpa.generate-ddl=true
    spring.jpa.hibernate.ddl-auto=update 
    // create -> 실행할때마다 테이블 drop & create , update -> 실행할 때 기존 table update

    spring.jpa.show-sql=true
    spring.jpa.properties.hibernate.format_sql=true
    logging.level.org.hibernate.type.descriptor.sql.BasicBinder=trace

    spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL57Dialect
    spring.data.web.pageable.one-indexed-parameters=true
    spring.datasource.url=jdbc:mysql://"본인 db입력"?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Seoul&zeroDateTimeBehavior=convertToNull&rewriteBatchedStatements=true
    spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
    spring.datasource.hikari.username="username입력"
    spring.datasource.hikari.password="db암호 입력"

    ```
## 2. 기본 Entity 만들기
- 만드는 방식은 기존 spring에서 dto만드는 방식과 동일 
- 
    ```java
    // db/entity/User.java

    package com.ssafy.mafiace.db.entity;

    import javax.persistence.*;

    * 유저 모델 정의.
    @Entity
    @Table(name="user")
    public class User {

        @Id @Column(name = "user_id")
        String userId;

        @Column(name ="password")
        String password;

        @Column(name = "email")
        String email;

        @Column(name = "nickname")
        String nickname;

        @Column(name = "is_deleted")
        boolean isDeleted;

    ```
    - `@Table` : 해당 class가 db의 table로 저장될 때 사용될 속성을 사용
    - `@Entity` : 해당 class가 db의 table로 저장될 것임을 명시
    - `@Id` : 해당 table의 기본키
    - `@Column` : 해당 멤버 변수가 db의 Column으로 될 것을 표시 (표시하지 않아도 자동으로 저장됨)
        - column에 속성값으로 `name = "??"` 을 넣어주게 되면 db에 해당 name의 column생성
    
## 3. annotation 활용하기 - 1
- Annotation을 통해서 테이블, 컬럼 제약사항을 쉽게 추가할 수 있고, Lombok을 통해서 getter, setter를 사용 가능
    ```java
    // db/entity/User.java

    package com.ssafy.mafiace.db.entity;

    import javax.persistence.*;
    import lombok.*;

    * 유저 모델 정의.
    @Entity
    @Getter
    @Setter
    @NoArgsConstructor
    @AllArgsConstructor
    public class User {

        @NotNull @Size(min = 5, max = 12)
        @Column(name = "user_id")
        String userId;

        @NotNull @Column(name ="password")
        String password;

        @Column(name = "email")
        String email;

        @NotNull @Column(name = "nickname", unique = true)
        @Column(name = "nickname")
        String nickname;

        @Column(name = "is_deleted")
        boolean isDeleted;
    }
    ```
    - `@Getter, @Setter, @NoArgsConstructor, @AllArgsConstructor` : getter, setter와 생성자를 만들어주는 lombok annotation
    - `@NotNull` : 해당 column을 Notnull 제약조건 생성
    - `@Column(unique = true)` : 해당 column은 unique 제약조건 생성 ( default = false )

## 4. 테이블 간 연관관계 매핑하기
- 1:1, 1:N, N:1, N:M 연관관계를 생성 가능
    ```java
    // db/entity/User.java

    package com.ssafy.mafiace.db.entity;

    import javax.persistence.*;
    import lombok.*;

    * 유저 모델 정의.
    @Entity
    @Getter
    @Setter
    @NoArgsConstructor
    @AllArgsConstructor
    public class User {

        @NotNull
        @Column(name = "user_id")
        String userId;

        @NotNull @Column(name ="password")
        String password;

        @Column(name = "email")
        String email;

        @NotNull @Column(name = "nickname", unique = true)
        @Column(name = "nickname")
        String nickname;

        @Column(name = "is_deleted")
        boolean isDeleted;

        @OneToMany(mappedBy = "user", fetch = FetchType.LAZY)
        private List<UserGameLog> userGameLogs = new ArrayList<>();

        @OneToMany(mappedBy = "user", fetch = FetchType.LAZY)
        private  List<UserHonor> userHonors = new ArrayList<>();

        @OneToOne(mappedBy = "user")
        @JoinColumn(name = "delete_account_id")
        private DeleteAccount deleteAccount ;


    // db/entity/UserGameLog.java

    public class UserGameLog {

        @NotNull @Column(name = "job")
        int job;


        @ManyToOne(fetch = FetchType.LAZY)
        @JoinColumn(name = "game_log_id")
        private GameLog gameLog;

        @ManyToOne(fetch = FetchType.LAZY)
        @JoinColumn(name = "user_unique_id")
        private User user;

    }

    // db/entity/DeleteAccount.java
    public class DeleteAccount extends BaseEntity{

        @NotNull
        @Column(name = "request_date")
        LocalDate requestDate;
        @NotNull
        @Column(name = "finish_date")
        LocalDate finishDate;

        @OneToOne(fetch = FetchType.LAZY)
        private User user;

    }
    ```
    - `@OneToMany` : 1 : N 매핑으로, 외래키를 제공하는 테이블에서 사용
        - 속성 `mappedBy = "Entity"`를 사용하여 반환 테이블을 가져오고, List에 저장한다. 
        - 1:N 매핑을 즉시로딩하면, 한번 로딩할때 연관된 모든 엔티티를 가져오는 N+1문제를 일으키므로, `fetch = FetchType.Lazy`를 사용하여 데이터가 실질적으로 사용될 때 가져오는 전략 사용
    - `@ManyToOne` : N : 1 매핑으로, JPA에서는 대게 연관관계의 주인이 있는 테이블
        -항상 `@JoinColumn`과 함께사용하고, 속성에는 `name = "join할 컬럼 명"` 사용하여 매핑
    - `@OneToOne` : 1 : 1 매핑, 1:1 관계를 가지는 테이블에만 사용
        - 어느쪽에 `@JoinColumn`을 쓰던지 상관 없음
    - `@ManyToMany` : N : M 매핑, N:M 연결보다는 중간 테이블을 두어 N:1 - 1:M 방식으로 사용
## 5. annotation 활용하기 - 2
### - 테이블, 컬럼 제약 외에도 DB에 입력 전 유효성 검사를 할 수 있는 Annotation
- 
    ```java
        // db/entity/User.java

        package com.ssafy.mafiace.db.entity;

        import javax.persistence.*;
        import lombok.*;

        * 유저 모델 정의.
        @Entity
        @Getter
        @Setter
        @NoArgsConstructor
        @AllArgsConstructor
        public class User {

            @NotNull @Size(min = 5, max = 12)
            @Pattern(regexp = "[a-zA-Z0-9]{5,12}")
            @Column(name = "user_id")
            String userId;

            @NotNull @Column(name ="password")
            String password;

            @Column(name = "email")
            String email;

            @Pattern(regexp = "[a-zA-Z1-9가-힣\\s]{2,10}")
            @NotNull @Column(name = "nickname", unique = true)
            @Column(name = "nickname")
            String nickname;

            @Column(name = "is_deleted")
            boolean isDeleted;

            @OneToMany(mappedBy = "user", fetch = FetchType.LAZY)
            private List<UserGameLog> userGameLogs = new ArrayList<>();

            @OneToMany(mappedBy = "user", fetch = FetchType.LAZY, cascade = CascadeType.ALL)
            private  List<UserHonor> userHonors = new ArrayList<>();

            @OneToOne(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
            @JoinColumn(name = "delete_account_id")
            private DeleteAccount deleteAccount ;

    ```
    - `@Pattern` : 정규식을 통해 입력 유효성 검사 
    - `@Size` : 입력 문자열 길이를 통해 유효성 검사
    - `cascade = CascadeType.ALL` : 해당 엔티티가 입력/삭제될 때 연결된 엔티티도 함께 삭제 (lifecycle을 공유함)
        - 주로 1:N, 1:1 매핑에 사용되며 `All, persist, remove` 세가지 사용
        - `ALL`은 단일엔티티에 대해 종속적일때만 사용
        - 편리성을 추구하는 것이지, 연관관계 매핑과는 관련 X
    - `orphanRemoval = true` : 고아객체(부모 엔티티와 관계가 끊어진 자식 엔티티)의 삭제 여부 결정 (default : false)
        - 참고하는 엔티티가 하나일때만 사용하기
        - 주로 1:N, 1:1 매핑에서 사용, 참고하는 엔티티가 하나일때만 사용
        - 1:1 인 경우는 `CascadeType.remove`와 비슷한 기능 수행


## 6. Builder 사용하기

- Builder는 Setter와 생성자의 보안 취약점? 을 보완하기 위하여 사용
- 메서드 위에 `@Builder` 선언 후 변수만 넣어주면 스스로 생성자를 만듬
    ```java
    // db/entity/user.java
    
    
    @Builder
    private User(String userId, String password, String email, String nickname){
        this.id = BaseEntity.shortUUID();
        this.userId = userId;
        this.password = password;
        this.email = email;
        this.nickname = nickname;
    }

    ```

## 7. 상속

- uuid를 통한 unique id와 같이 여러 테이블에 적용되는 컬럼을 만드는 경우 상속을 사용 가능
    ```java
    // db/entity/BaseEntity.java

    @Getter
    @Setter
    @MappedSuperclass
    public class BaseEntity {
        @Id @NotNull
        String id = shortUUID();

        public static String shortUUID() {
            UUID uuid = UUID.randomUUID();
            long l = ByteBuffer.wrap(uuid.toString().getBytes()).getLong();
            System.out.println(Long.toString(l,Character.MAX_RADIX));
            return Long.toString(l, Character.MAX_RADIX);
        }

    }

    //db/entity/User.java
    @Entity
    @Table(name="user")
    @AttributeOverride({
        name = "id",
        column = @Column(name = "user_unique_id", unique = true)
        })
    public class User {

        @NotNull @Size(min = 5, max = 12)
        @Column(name = "user_id")
        String userId;

        @NotNull @Column(name ="password")
        String password;

        @Column(name = "email")
        String email;

        @NotNull @Column(name = "nickname", unique = true)
        @Column(name = "nickname")
        String nickname;

        @Column(name = "is_deleted")
        boolean isDeleted;
    }
    ```
    - `@MappedSuperclass` : 부모 class임을 표시 , DB에 저장되지 않음
    - `@AttributeOverride` : 부모 클래스를 받아올 때 변경할 속성 값, 여기서는 BaseEntity의 id를 user_unique_id로 변경하고 unique 제약조건을 생성 후 db에 저장