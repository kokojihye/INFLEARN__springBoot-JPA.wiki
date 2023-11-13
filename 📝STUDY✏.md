# JPA활용 1

## 1.어노테이션
### 1-1.`@ManyToONe`과 `@OneToMany`

@ManyToOne, @OneToMany는 엔티티를 정의하고 매핑할 때 사용하는 어노테이션이다.<br>
![image](https://github.com/kokojihye/INFLEARN__springBoot-JPA/assets/95533614/a614e19d-12af-4c84-90ed-c2826b4c22ca)<br>
위 사진은 수업 자료 중 일부이다.`ORDER`는 `MEMBER`에게 1, `MEMBER`는 `ORDER`에게 n의 관계를 갖는다.<br>
이때, **`ORDER`엔티티의 member는 `@ManyToOne`어노테이션을 쓴다.** <br><br>

또한, 이 어노테이션은 연관관계의 주인이 필요하다.
주인은 가만히 두고 관계의 주인이 아닌 쪽에 `(mappedBy="")`를 어노테이션에 붙여 써주면 된다.

### 1-2.`@Inheritance`
(strategy = InheritanceType.SINGLE_TABLE)
(strategy = InheritanceType.JOIN)
(strategy = InheritanceType.TABLE_PER_CLASS)

### 1-3.`@Enumerated`
(EnumType.ORDINAL)
(EnumType.STRING)


