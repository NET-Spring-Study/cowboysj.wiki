## 1. 요구사항 분석

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/42245824-64ea-431f-b22f-4fd0d86af5a9/609d03ca-8863-4d9c-b5f0-e6fd93dc4ba6/Untitled.png)

## 2. 도메인 모델과 테이블 설계

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/42245824-64ea-431f-b22f-4fd0d86af5a9/5963ab79-d8f1-48b6-8565-7a644775a36e/Untitled.png)

### 회원 엔티티 분석

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/42245824-64ea-431f-b22f-4fd0d86af5a9/767a178e-1ab8-4bd6-b6b9-d7bb295f030e/Untitled.png)

### 회원 테이블 분석

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/42245824-64ea-431f-b22f-4fd0d86af5a9/0dc9f674-7d5d-49d2-84bf-574348d4610b/Untitled.png)

## 3. 엔티티 클래스 개발

@Entity, @Getter, @Setter

실무에서는 가급적 Getter만 열어두고 Setter는 안 열어두는 게 좋음 

## 4. 엔티티 설계 시 주의점

### 엔티티에는 가급적 Setter를 사용하지 말자

### 모든 연관관계는 지연로딩으로 설정!

- 즉시로딩은 예측이 어렵고, 어떤 SQL이 실행될지 추적하기 어려움

⇒ 지연로딩(LAZY) 로 설정하기

OneToOne ManyToOne은 직접 지연로딩으로 설정해야함 

### 컬렉션은 필드에서 초기화하자.

- 컬렉션은 필드에서 바로 초기화해야 null 문제에서 안전함

### 테이블, 칼럼명 생성 전략

- 언더스코어, 소문자
- 명시적으로 칼럼, 테이블명 직접 적지 않으면 ImplicitNamingStrategy 사용

# 섹션3

## 1. 구현 요구사항

- 회원 기능
- 회원 등록
- 회원 조회
- 상품 기능
- 상품 등록
- 상품 수정
    
    -상품 조회
    
- 주문 기능
- 상품 주문
- 주문 내역 조회
- 주문 취소

## 2. 애플리케이션 아키텍처

 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/42245824-64ea-431f-b22f-4fd0d86af5a9/34b9ded7-f18b-4d07-8082-3d678b14cb38/Untitled.png)

- Controller, web : 웹 계층
- Service : 비즈니스 로직, 트랜잭션 처리
- repository : JPA를 직접 사용하는 계층, 엔티티 매니저 사용
- domain:엔티티가 모여있는 계층, 모든 계층에서 사용함

⇒ `Service`, `Repository` 계층을 먼저 개발하고 TestCase로 검증 후 마지막에 `웹 계층`을 적용!