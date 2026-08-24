# C4 모델과 Structurizr AI 상세 학습 노트

> 조사 기준일: 2026-08-24  
> 주 자료: [C4 모델 공식 사이트](https://c4model.com/), [Structurizr AI + MCP 공식 문서](https://docs.structurizr.com/ai), 사용자 제공 Simon Brown 강연 정리  
> 목적: C4 모델을 **무엇을, 어떤 순서로, 어느 수준까지 그려야 하는지** 이해하고, Structurizr DSL과 AI를 사용해 검증 가능한 아키텍처 문서로 만드는 실전 지침

---

## 0. 먼저 기억할 핵심

C4 모델의 핵심은 예쁜 도형이나 특정 표기법이 아니라 다음 두 문장이다.

1. **추상화가 먼저이고 표기법은 그다음이다.**
2. **하나의 소프트웨어 구조를 지도처럼 여러 확대 수준에서 본다.**

C4라는 이름은 `Context`, `Container`, `Component`, `Code`에서 왔다. 그러나 네 종류의 다이어그램을 모두 의무적으로 작성한다는 뜻은 아니다. 실무에서 기본값은 다음과 같다.

| 다이어그램 | 기본 권고 | 이유 |
|---|---:|---|
| System Context | 권장 | 시스템의 범위, 사용자, 외부 의존성을 가장 빠르게 합의할 수 있다. |
| Container | 강력 권장 | 실행 단위·데이터 저장소·주요 기술·통신 구조라는 아키텍처의 핵심을 보여준다. |
| Component | 필요할 때만 | 코드와 자주 함께 변하므로 유지 비용이 크다. 복잡하거나 중요한 컨테이너에만 가치가 있다. |
| Code | 거의 작성하지 않음 | IDE나 분석 도구에서 필요할 때 자동 생성하는 편이 낫다. |
| System Landscape | 큰 조직에서 권장 | 여러 소프트웨어 시스템 전체의 관계를 보여준다. |
| Dynamic | 복잡한 흐름에만 | 정적 구조가 설명하지 못하는 런타임 상호작용 순서를 보여준다. |
| Deployment | 권장 | 논리 구조와 실제 실행 환경·인프라 배치를 분리해 보여준다. |

공식 사이트도 System Context와 Container 다이어그램은 모든 팀에 권장하지만, Component와 Code 다이어그램은 선택적으로 다루라고 명시한다. ([Context](https://c4model.com/diagrams/system-context), [Container](https://c4model.com/diagrams/container), [Component](https://c4model.com/diagrams/component), [Code](https://c4model.com/diagrams/code))

---

## 1. C4 모델이 해결하려는 문제

상자와 선만 자유롭게 그리면 다음 문제가 반복된다.

- 색, 모양, 선 종류의 뜻이 없거나 다이어그램마다 달라진다.
- 하나의 상자가 시스템인지, 애플리케이션인지, 클래스인지 알 수 없다.
- `Business Logic`, `Backend`, `Service`처럼 범위가 불분명한 이름을 쓴다.
- 관계가 빠지거나, 선은 있지만 설명이 없다.
- 약어와 내부 용어를 설명하지 않는다.
- 기술 선택이 보이지 않는다.
- 시스템·컨테이너·컴포넌트·클래스를 한 장에 섞는다.
- 여러 장에서 같은 요소의 이름과 의미가 달라진다.
- 어느 그림부터 읽고 다음에 어디로 확대해야 하는지 알 수 없다.

C4는 이 문제를 “더 엄격한 그림 문법”보다 **공통 추상화와 계층적인 확대 방식**으로 해결한다. 공식 설명은 이를 코드의 지도라고 부른다. System Context에서 세계 속 시스템을 찾고, Container에서 내부 실행 구조를 보고, 필요하면 Component와 Code로 확대한다. ([C4 소개](https://c4model.com/introduction))

### 좋은 C4 다이어그램의 판정 기준

좋은 그림은 발표자가 옆에 없어도 대부분 이해된다.

- 제목만 보고 다이어그램 종류와 범위를 알 수 있다.
- 각 상자의 이름, 유형, 책임, 필요 시 기술을 알 수 있다.
- 화살표의 방향과 설명이 일치한다.
- 선이 프로세스 간 통신이면 프로토콜 또는 기술을 알 수 있다.
- 범례를 통해 색·모양·선·아이콘의 의미를 알 수 있다.
- 한 장 안에서 추상화 수준이 일관된다.
- 실제 코드 또는 운영 환경과 대응된다.

---

## 2. C4의 기본 추상화

공식 계층은 다음과 같다.

```text
사람(Person)
  └─ 소프트웨어 시스템을 사용한다

Software System
  └─ 1개 이상의 Container
       └─ 1개 이상의 Component
            └─ 1개 이상의 Code element
```

공식 정의는 “소프트웨어 시스템은 컨테이너로, 컨테이너는 컴포넌트로, 컴포넌트는 코드 요소로 구성된다”고 설명한다. ([추상화 개요](https://c4model.com/abstractions))

### 2.1 Person

Person은 꼭 물리적인 한 사람만 뜻하지 않는다.

- 사용자 역할: 고객, 상담원, 관리자
- 액터: 외부 감사자, 배치 운영자
- 페르소나: 초보 판매자, 프리미엄 회원
- 필요하면 특정 개인

Person의 이름은 조직명보다 **시스템과 상호작용하는 역할**로 짓는 편이 좋다.

좋은 예:

- `온라인 고객 — 상품을 검색하고 주문을 제출한다.`
- `고객지원 담당자 — 환불 요청을 검토하고 처리한다.`

나쁜 예:

- `사용자` — 어떤 역할인지 불명확하다.
- `영업팀` — 시스템과 실제로 상호작용하는 역할이 무엇인지 불명확하다.

### 2.2 Software System

Software System은 사용자에게 가치를 제공하는 가장 높은 소프트웨어 추상화다. 대상 시스템뿐 아니라 대상 시스템이 의존하거나 대상 시스템에 의존하는 외부 시스템도 포함한다. ([Software System 정의](https://c4model.com/abstractions/software-system))

실무 판별 질문:

- 한 팀이 만들고 소유하며 책임지는가?
- 그 팀이 내부 구현을 볼 수 있고 변경할 권한이 있는가?
- 대체로 하나의 제품·애플리케이션·서비스로 인식되는가?
- 소스 저장소, 팀 경계, 배포 책임이 대체로 하나의 경계를 이루는가?

주의할 점:

- 도메인, bounded context, business capability, tribe, squad는 보통 그 자체로 C4 Software System이 아니다.
- 팀마다 독립적으로 소유·변경·배포하는 서비스 집합이면 각각을 Software System으로 볼 수도 있다.
- 용어보다 **소유권과 내부를 확대할 수 있는 경계**가 중요하다.

### 2.3 Container

C4의 Container는 Docker 컨테이너가 아니다. **코드가 실행되거나 데이터가 저장되는 런타임 경계**이며, 시스템이 동작하려면 실행 중이거나 사용 가능해야 하는 애플리케이션 또는 데이터 저장소다. ([Container 정의와 FAQ](https://c4model.com/abstractions/container))

대표 예:

- 서버 측 웹 애플리케이션
- 브라우저에서 실행되는 SPA
- 모바일 앱 또는 데스크톱 앱
- API 애플리케이션
- 배치 프로세스 또는 콘솔 앱
- 서버리스 함수
- 관계형 데이터베이스의 스키마
- 문서·그래프 데이터베이스
- S3 버킷이나 Blob Storage
- 파일 시스템 영역
- 메시지 큐 또는 토픽

Container 판별 질문:

1. 별도의 프로세스 공간에서 실행되는가?
2. 다른 요소와 네트워크 또는 프로세스 간 통신으로 연결되는가?
3. 독립된 데이터 저장 경계인가?
4. 시스템의 논리적 실행 구조를 설명할 때 별도 상자로 보여주는 것이 유용한가?

#### 자주 틀리는 분류

- Java JAR, DLL, 모듈, 패키지는 보통 Container가 아니다. 코드 조직 방식이다.
- Tomcat 서버는 보통 배포 노드이고, 그 안의 웹 애플리케이션이 C4 Container다.
- 서버 측 앱이 정적 HTML을 주로 생성하면 대개 하나의 Container다.
- 브라우저에 상당한 JavaScript SPA가 실행되고 서버와 JSON/HTTPS로 통신하면 클라이언트와 서버를 두 Container로 나누는 것이 명확하다.
- 소유한 S3 버킷이나 RDS 스키마는 외부 관리 서비스에 호스팅되어도 아키텍처상 자신의 Container로 볼 수 있다. 실제 호스팅 위치는 Deployment 다이어그램에서 표현한다.

### 2.4 Component

Component는 **잘 정의된 인터페이스 뒤에 캡슐화된 관련 기능 묶음**이다. 별도 배포 단위가 아니며, 같은 Container 안의 Component들은 같은 프로세스 공간에서 실행된다. ([Component 정의](https://c4model.com/abstractions/component))

언어별 예:

- Java/C#: 인터페이스와 그 뒤의 구현 클래스 묶음
- JavaScript/TypeScript: 관련 객체와 함수로 이뤄진 모듈
- 함수형 언어: 관련 함수·타입을 묶은 모듈
- C: 특정 책임을 수행하는 관련 소스 파일 묶음

좋은 Component 경계는 실제 코드에서 찾을 수 있어야 한다.

- 패키지 또는 namespace
- feature module
- 명확한 포트와 어댑터
- controller/service/repository 중 의미 있는 책임 단위
- 독립적인 테스트 경계

단순히 모든 클래스를 상자 하나씩 그리는 것은 Component 다이어그램이 아니라 Code 다이어그램에 가깝다.

### 2.5 Code

Code는 클래스, 인터페이스, 함수, 객체, enum, 데이터베이스 테이블 등 프로그래밍 언어와 구현의 기본 요소다. ([Code 추상화](https://c4model.com/abstractions/code))

Code 다이어그램은 가장 중요하거나 복잡한 Component를 설명할 때만 사용한다. 장기 문서로 손으로 유지하기보다 IDE나 정적 분석 도구로 필요할 때 생성한다.

---

## 3. 추상화 경계를 정하는 실전 방법

### 3.1 경계 결정 순서

다음 순서로 분류하면 혼합을 줄일 수 있다.

1. **책임 범위와 소유 팀을 찾는다.** → Software System 후보
2. **실행 프로세스와 데이터 저장 경계를 찾는다.** → Container 후보
3. **한 프로세스 안에서 명확한 인터페이스 뒤의 책임을 찾는다.** → Component 후보
4. **클래스·함수·테이블 등 구현 요소를 찾는다.** → Code
5. **실제로 어디에 몇 개가 배치되는지 찾는다.** → Deployment Node와 Instance

### 3.2 논리 구조와 배포 구조를 섞지 않는다

Container 다이어그램은 논리적 런타임 구조를 보여준다. 다음 내용은 별도 Deployment 다이어그램에 두는 편이 낫다.

- 운영·스테이징·개발 환경 차이
- 서버 대수와 복제본 수
- Kubernetes cluster/namespace/pod
- VM, Docker, Tomcat, IIS
- 로드 밸런서, 방화벽, DNS
- active-active, failover, region/AZ 구조

Container 다이어그램에서 `API 애플리케이션`은 하나의 논리 요소다. 운영 환경에서 그것이 12개 Pod로 실행되어도 Container가 12개가 되는 것은 아니다. Deployment 다이어그램에서 Container Instance를 여러 배포 노드에 배치한다.

### 3.3 용어를 바꿀 수는 있지만 명시해야 한다

조직이 `Application`, `Service`, `Module` 같은 기존 용어를 쓴다면 C4 용어를 조정할 수 있다. 단, 각 용어가 어느 추상화 수준을 뜻하는지 모든 사람이 명시적으로 합의해야 한다. ([추상화 FAQ](https://c4model.com/abstractions/faq))

---

## 4. 핵심 네 종류의 다이어그램

## 4.1 Level 1 — System Context Diagram

### 목적

대상 Software System이 세상 속 어디에 있으며, 누가 사용하고 어떤 외부 Software System과 연결되는지 보여준다.

### 범위와 대상

- 범위: 하나의 Software System
- 주요 요소: 대상 Software System
- 보조 요소: 직접 연결된 Person과 외부 Software System
- 독자: 기술·비기술 관계자 모두
- 변화 속도: 대체로 느림

### 그리는 순서

1. 중앙에 대상 Software System을 놓는다.
2. 시스템을 직접 사용하는 Person 역할을 놓는다.
3. 직접 연결된 외부 Software System만 놓는다.
4. 단방향 관계를 추가한다.
5. 각 관계에 구체적인 동사를 쓴다.
6. 제목과 범례를 넣는다.

### 넣어야 할 정보

- 시스템 이름
- 시스템 유형: `[Software System]`
- 한 문장 책임 설명
- 사용자와 외부 시스템의 이름·유형·책임
- 관계의 방향과 의도

### 보통 빼야 할 정보

- Java, Spring, React 같은 기술 스택
- REST, Kafka 같은 프로토콜
- 데이터베이스나 API 서버 같은 내부 Container
- 서버, Kubernetes, region 같은 배포 정보
- 클래스와 컴포넌트

### 검토 질문

- 대상 시스템의 경계가 분명한가?
- 모든 Person이 대상 시스템과 실제로 직접 상호작용하는가?
- 외부 시스템은 직접 관계가 있는 것만 보이는가?
- 비기술 관계자가 시스템의 목적을 설명할 수 있는가?

공식 설명도 Context 다이어그램에서는 기술·프로토콜보다 사람과 시스템의 큰 그림에 집중하라고 한다. ([System Context 공식 가이드](https://c4model.com/diagrams/system-context))

---

## 4.2 Level 2 — Container Diagram

### 목적

대상 Software System의 내부 실행 구조를 확대해 다음을 보여준다.

- 책임이 어떤 애플리케이션과 데이터 저장소에 분배되는가?
- 주요 기술 선택은 무엇인가?
- Container들이 어떻게 통신하는가?

### 범위와 대상

- 범위: 하나의 Software System
- 주요 요소: 그 안의 모든 중요한 Container
- 보조 요소: Container와 직접 연결된 Person 및 외부 Software System
- 독자: 아키텍트, 개발자, 운영·지원 인력
- 변화 속도: 대체로 Context보다 빠르고 Component보다 느림

### 그리는 순서

1. 대상 Software System 경계를 그린다.
2. 안에 실행 애플리케이션과 데이터 저장소를 나열한다.
3. 각 Container에 책임과 기술을 쓴다.
4. 외부 Person/System 중 Container와 직접 연결된 것만 넣는다.
5. 프로세스 간 관계를 단방향 화살표로 그린다.
6. 관계마다 동작과 프로토콜/기술을 쓴다.
7. 배포 세부사항은 제거하고 Deployment 뷰로 옮긴다.

### Container 상자의 권장 텍스트

```text
주문 API
[Container: Kotlin + Spring Boot]
주문 생성·조회 API를 제공하고 주문 처리 흐름을 조정한다.
```

### 관계의 권장 텍스트

좋음:

- `주문 생성·조회 요청을 보낸다 [JSON/HTTPS]`
- `주문 데이터를 읽고 쓴다 [JDBC/PostgreSQL]`
- `OrderPlaced 이벤트를 발행한다 [Kafka]`

피해야 할 표현:

- `Uses`
- `Calls`
- `Data`
- 방향과 맞지 않는 명사만 표기

### 빼야 할 것

- 내부 클래스와 함수
- Container 내부의 세부 Component 전체
- pod 수, VM, region, load balancer 등 환경별 배포 정보

공식 Container 가이드는 이 다이어그램을 고수준 기술 중심 다이어그램으로 정의하며, 클러스터링·복제·failover는 Deployment 다이어그램으로 분리하라고 한다. ([Container 공식 가이드](https://c4model.com/diagrams/container))

---

## 4.3 Level 3 — Component Diagram

### 목적

특정 Container 하나를 확대하여 내부 Component의 책임, 인터페이스, 주요 의존성을 보여준다.

### 범위와 대상

- 범위: 하나의 Container
- 주요 요소: 그 안의 Component
- 보조 요소: Component와 직접 연결된 다른 Container, Person, 외부 Software System
- 독자: 아키텍트와 개발자
- 변화 속도: 코드 구조에 따라 자주 바뀔 수 있음

### 만들 가치가 있는 경우

- Container가 크고 구조를 한눈에 이해하기 어렵다.
- 보안, 결제, 정산처럼 위험하거나 핵심적인 부분이다.
- 신규 개발자 온보딩에 반복적으로 설명이 필요하다.
- 아키텍처 규칙과 코드 모듈 경계를 검토해야 한다.
  - 자동 생성 또는 정적 분석으로 현실과 동기화할 수 있다.

### 생략하는 편이 나은 경우

- 작은 서비스로 코드 구조가 이미 명확하다.
- Component가 패키지·모듈과 대응되지 않는다.
- 금방 낡을 다이어그램을 수동 유지해야 한다.
- 모든 Controller, Service, Repository를 기계적으로 나열할 뿐 새로운 이해를 주지 못한다.

### 그리는 순서

1. 확대할 Container 하나를 선택한다.
2. 코드에서 의미 있는 책임과 공개 인터페이스를 식별한다.
3. 각 Component가 실제 패키지·모듈·namespace와 대응되는지 확인한다.
4. Component끼리의 중요한 의존성만 넣는다.
5. 외부와 직접 연결되는 Component에 외부 요소를 연결한다.
6. 코드 수준 잡음은 제거한다.

공식 가이드는 Component 다이어그램을 가치가 있을 때만 만들고, 장기 문서라면 자동 생성을 고려하라고 권한다. ([Component 공식 가이드](https://c4model.com/diagrams/component))

---

## 4.4 Level 4 — Code Diagram

### 목적

하나의 중요한 Component 구현을 클래스·인터페이스·함수·테이블 등의 코드 요소로 설명한다.

### 원칙

- UML class diagram, ERD 또는 유사 표기법을 사용할 수 있다.
- 이야기 전달에 필요한 속성과 메서드만 보여준다.
- IDE·UML·정적 분석 도구로 자동 생성한다.
- 장기 문서로 수동 유지하지 않는다.
- 복잡하거나 중요한 Component에만 사용한다.

공식 가이드 역시 Code 다이어그램을 대체로 권장하지 않으며 필요 시 도구로 생성하라고 한다. ([Code 공식 가이드](https://c4model.com/diagrams/code))

---

## 5. 보조 다이어그램

## 5.1 System Landscape Diagram

특정 시스템 하나를 중심으로 하지 않고 조직·부서·엔터프라이즈 범위의 Person과 Software System 관계를 보여준다. 실질적으로 “초점 시스템이 없는 Context 다이어그램”이다.

사용 시점:

- 시스템 포트폴리오를 관리할 때
- 여러 팀의 시스템과 소유권을 파악할 때
- 엔터프라이즈 아키텍처의 입구가 필요할 때
- 중복 시스템, 복잡한 의존성, 변경 영향 범위를 찾을 때

한 장에 모든 것을 넣어 읽기 어렵게 만들지 말고, 조직별·도메인별로 뷰를 나눈다. Structurizr는 여러 팀의 software-system-scoped workspace를 서버에서 결합해 System Landscape를 생성하는 AI 사용 사례도 제시한다. ([C4 Landscape](https://c4model.com/diagrams/system-landscape), [Structurizr Landscape generation](https://docs.structurizr.com/ai/landscape-generation))

## 5.2 Dynamic Diagram

정적 모델의 요소들이 특정 user story, use case, feature를 실행할 때 어떤 순서로 상호작용하는지 보여준다.

- UML communication diagram처럼 자유 배치 + 번호 순서로 표현할 수 있다.
- sequence style로 표현할 수도 있다.
- Software System, Container, Component 중 적절한 한 수준을 선택한다.
- 로그인, 주문 생성, 결제 실패 복구, 이벤트 처리처럼 중요한 흐름에만 쓴다.
- 모든 API 호출을 동적 다이어그램으로 만들지 않는다.

공식 권고는 반복적이거나 복잡해 설명이 필요한 흐름에 제한적으로 사용하는 것이다. ([Dynamic 공식 가이드](https://c4model.com/diagrams/dynamic))

## 5.3 Deployment Diagram

정적 모델의 Software System/Container **인스턴스**가 특정 환경의 인프라에 어떻게 배치되는지 보여준다.

핵심 요소:

- Deployment Environment: Development, Test, Staging, Production
- Deployment Node: 물리 서버, VM, PaaS, Docker, Kubernetes, 실행 환경 등
- 중첩 Deployment Node: Cloud → Region → Cluster → Namespace 등
- Infrastructure Node: DNS, load balancer, firewall 등
- Software System Instance / Container Instance

환경별로 한 장씩 분리하는 것이 좋다. 운영과 개발은 복제 수, 네트워크, managed service 사용이 다를 수 있기 때문이다. Cloud 아이콘은 보조적으로 사용하고 반드시 범례와 텍스트를 붙인다. ([Deployment 공식 가이드](https://c4model.com/diagrams/deployment))

---

## 6. 표기법 규칙

C4는 notation-independent다. 파란 상자, 회색 상자, 사람 모양은 예시일 뿐 규정이 아니다. 어떤 도구와 스타일을 쓰든 다음 의미가 명확해야 한다. ([C4 Notation](https://c4model.com/diagrams/notation))

### 6.1 다이어그램 전체

- 제목에 **다이어그램 종류와 범위**를 쓴다.
  - `온라인 주문 시스템의 System Context 다이어그램`
  - `주문 API Container의 Component 다이어그램`
  - `온라인 주문 시스템 Production Deployment 다이어그램`
- 범례를 넣는다.
- 약어·내부 용어는 독자가 모두 알지 못하면 설명한다.
- 한 장이 독립적으로 이해되게 한다.

### 6.2 요소

각 요소에는 다음을 쓴다.

1. 이름
2. 유형: Person, Software System, Container, Component 등
3. 짧은 책임 설명
4. Container/Component라면 기술

색과 모양을 모두 제거해도 텍스트만으로 이해되어야 한다. 아이콘과 색은 의미를 대신하지 않고 보조한다.

### 6.3 관계

- 모든 선은 원칙적으로 단방향 관계다.
- 모든 선에 설명을 붙인다.
- 설명은 화살표 방향과 문법적으로 일치해야 한다.
- `Uses`보다 구체적인 동사구를 쓴다.
- Container 간 통신에는 기술 또는 프로토콜을 붙인다.
- dependency를 그릴지 data flow를 그릴지는 선택할 수 있지만, 한 그림에서 의도와 방향을 일관되게 한다. ([다이어그램 FAQ](https://c4model.com/diagrams/faq))

### 6.4 색·모양·아이콘

- 의미를 색 하나에만 의존하지 않는다.
- 흑백 인쇄와 색각 이상을 고려한다.
- 다이어그램 간 같은 색은 같은 의미로 쓴다.
- AWS/Azure 아이콘에는 서비스 이름과 책임을 함께 쓴다.
- 선 스타일과 테두리 스타일을 바꾸면 범례로 설명한다.

### 6.5 선 교차와 배치

- 관계가 많이 교차하면 요소를 재배치한다.
- 중요 흐름이 자연스럽게 왼쪽→오른쪽 또는 위→아래로 읽히게 한다.
- 선을 줄이려고 실제 관계를 숨기지 않는다.
- 한 화면에 너무 많은 요소가 있다면 범위와 뷰를 분리한다.

---

## 7. 특수 아키텍처를 C4로 표현하는 법

## 7.1 Microservices

“Microservice”라는 이름보다 소유 경계를 먼저 본다.

### 한 팀이 하나의 제품을 소유하는 경우

- 제품 전체를 하나의 Software System으로 본다.
- 독립 프로세스로 실행되는 각 서비스 애플리케이션을 Container로 본다.
- 서비스별 데이터베이스 스키마도 별도 Container다.

### 팀별로 독립 제품·서비스를 소유하는 경우

- 각 팀이 내부 구현을 소유하고 독립적으로 책임지는 서비스가 별도 Software System일 수 있다.
- 상위 System Landscape 또는 Context에서 시스템 간 관계를 보여준다.

즉, `microservice = 항상 Container`도, `microservice = 항상 Software System`도 아니다. 팀 경계·소유권·확대할 내부 구조에 따라 결정한다. 공식 예시도 한 팀이 유지되는 동안 microservice API와 데이터 저장소를 하나의 Software System 내부 Container로 보여준다. ([Microservices와 C4](https://c4model.com/abstractions/microservices))

## 7.2 Queue와 Topic

Kafka/RabbitMQ 같은 메시지 버스 하나만 중앙 허브로 그리면 생산자와 소비자의 실제 결합 관계가 가려진다.

권장 방식:

- 각 queue/topic을 메시지를 저장하는 데이터 저장소형 Container로 모델링한다.
- 생산자는 어떤 queue/topic에 어떤 이벤트를 발행하는지 표시한다.
- 소비자는 어떤 queue/topic에서 어떤 이벤트를 구독하는지 표시한다.
- 실제 배포에서 여러 queue가 하나의 broker/cluster에 올라가는 사실은 Deployment 다이어그램에서 표현한다.

정말 단순한 point-to-point라면 queue 상자를 생략하고 화살표에 queue 이름과 메시지 기술을 쓸 수도 있다. ([Queues and topics](https://c4model.com/abstractions/queues-and-topics))

## 7.3 Serverless

- 독립적으로 실행되는 하나의 함수는 Container로 볼 수 있다.
- 함수가 지나치게 많으면 전체를 한 장에 나열하지 않는다.
- 도메인·기능별로 관련 함수 집합에 초점을 둔 여러 Container 뷰 또는 filtered view를 만든다.
- 실제 cloud account, region, API Gateway, Lambda runtime 배치는 Deployment 뷰에 둔다.

## 7.4 Managed Database, S3, CDN

- 팀이 버킷·스키마·데이터 구조를 소유하고 시스템에 필수적이면 Container로 모델링할 수 있다.
- AWS S3 자체 플랫폼과 조직이 소유한 특정 bucket을 구분한다.
- AWS에 호스팅된다는 사실은 기술 또는 Deployment 뷰로 표현한다.

## 7.5 SPA와 서버 측 웹 앱

- 서버가 주로 HTML을 생성하고 브라우저 코드가 미미하면 하나의 서버 측 Web Application Container로 볼 수 있다.
- 상당한 SPA가 브라우저 프로세스에서 실행되고 API와 원격 통신하면 SPA와 서버 API를 두 Container로 나눈다.

---

## 8. C4 다이어그램 작성 워크플로

### 단계 1 — 목적과 독자 정하기

그림을 그리기 전에 답한다.

- 어떤 질문에 답하려는가?
- 누가 읽는가?
- 어떤 의사결정을 지원하는가?
- 이 문서는 일회성 대화용인가, 장기 문서인가?

### 단계 2 — 시스템 범위 정하기

- 대상 Software System을 한 문장으로 정의한다.
- 소유 팀과 책임을 확인한다.
- 내부와 외부의 기준을 적는다.
- 모호한 도메인명이나 프로젝트 코드명을 해소한다.

### 단계 3 — Context부터 시작하기

- Person, 대상 System, 직접 연결된 외부 System을 나열한다.
- 각 요소의 책임과 관계를 문장으로 먼저 적는다.
- 이 단계에서는 기술 토론을 억제한다.

### 단계 4 — Container로 확대하기

- 프로세스와 데이터 저장 경계를 식별한다.
- 책임과 기술을 붙인다.
- 네트워크 통신과 프로토콜을 확인한다.
- Context의 관계와 Container의 상세 관계가 모순되지 않는지 본다.

### 단계 5 — 필요한 부분만 더 확대하기

- 위험·복잡도·온보딩 가치가 큰 Container만 Component 뷰를 만든다.
- Code 뷰는 필요한 순간 자동 생성한다.
- 복잡한 런타임 흐름만 Dynamic 뷰로 만든다.
- 운영 구조는 환경별 Deployment 뷰로 만든다.

### 단계 6 — 범례와 독립 이해성 검토

- 제목, 유형, 설명, 기술, 관계 라벨, 범례를 확인한다.
- 발표 설명 없이 다른 팀원이 읽어보게 한다.
- 독자가 질문한 부분을 다이어그램 텍스트에 반영한다.

### 단계 7 — 코드와 변경 절차에 연결하기

- 저장소에 `workspace.dsl`을 둔다.
- 아키텍처 변경 PR에서 DSL도 함께 변경한다.
- CI에서 validate/inspect/export를 실행한다.
- 소유자를 지정하고 정기 검토일을 두기보다 코드 변경 이벤트에 연결한다.

---

## 9. Structurizr가 C4와 잘 맞는 이유

Structurizr는 개별 그림을 각각 저장하는 방식보다 **하나의 모델 + 여러 View** 방식을 쓴다.

```text
Model
├─ Person / Software System / Container / Component
├─ Relationship
├─ Deployment Environment / Node / Instance
└─ 공통 이름·설명·기술·태그
     ↓
Views
├─ System Context
├─ Container
├─ Component
├─ Dynamic
├─ Deployment
└─ Filtered / Landscape
```

이 방식의 장점:

- 한 요소를 한 번 정의하고 여러 다이어그램에서 재사용한다.
- 이름·설명·관계가 다이어그램마다 어긋나는 일을 줄인다.
- C4 계층을 도구가 이해한다.
- Container를 Software System 밖에 두거나 Component를 Container 뷰에 직접 넣는 등의 오류를 제한할 수 있다.
- DSL은 텍스트라 Git diff와 코드 리뷰가 쉽다.
- Structurizr renderer뿐 아니라 PlantUML, C4-PlantUML, Mermaid, static HTML, PNG, SVG 등으로 내보낼 수 있다.
- inspection으로 누락 설명·기술·관계·뷰 문제를 찾을 수 있다.

Structurizr 공식 AI 문서는 이 때문에 UI 중심 도구나 C4 규칙을 모르는 일반 diagrams-as-code 도구보다 AI 워크플로에 적합하다고 설명한다. ([Structurizr AI](https://docs.structurizr.com/ai), [diagramming과 modelling 비교](https://c4model.com/tooling))

### `workspace.dsl`과 `workspace.json`

- `workspace.dsl`: 사람이 편집하는 모델과 View의 원본
- `workspace.json`: DSL이 컴파일된 결과와 수동 레이아웃 정보를 포함하는 개방형 JSON; 직접 편집용이 아님

공식 문서에는 로컬 수동 레이아웃을 유지한다면 두 파일을 버전 관리하는 워크플로도 제시되어 있다. ([Structurizr 파일 형식](https://docs.structurizr.com/workspaces/file-types), [Local-to-local 워크플로](https://docs.structurizr.com/getting-started/local-local))

---

## 10. Structurizr DSL 핵심 문법

## 10.1 가장 작은 예

```dsl
workspace "예제" "가장 작은 C4 모델" {
    model {
        user = person "사용자" "시스템 기능을 사용한다."
        system = softwareSystem "업무 시스템" "사용자에게 업무 기능을 제공한다."

        user -> system "업무를 처리한다."
    }

    views {
        systemContext system "SystemContext" {
            include *
            autoLayout lr
        }
    }
}
```

`workspace`는 `model`과 `views`를 감싼다. Model은 비시각적 구조이고, View가 모델의 일부를 다이어그램으로 만든다. `include *`는 뷰 종류에 맞는 기본 요소를 포함한다. ([DSL 튜토리얼](https://docs.structurizr.com/dsl/tutorial), [DSL 예제](https://docs.structurizr.com/dsl/example))

## 10.2 식별자와 관계

```dsl
customer = person "온라인 고객"
ordering = softwareSystem "온라인 주문 시스템"
customer -> ordering "상품을 검색하고 주문한다."
```

- 왼쪽 식별자는 이후 관계와 View에서 요소를 참조한다.
- 관계에도 필요하면 식별자를 붙일 수 있다.
- 기본 식별자 범위는 flat/global이다.
- 큰 모델에서는 `!identifiers hierarchical`을 사용해 `system.api.controller`처럼 참조할 수 있다.
- DSL은 위에서 아래로 처리되며 forward reference를 지원하지 않는다.

관련 공식 문서: [Identifiers](https://docs.structurizr.com/dsl/identifiers), [Basics](https://docs.structurizr.com/dsl/basics)

## 10.3 Container와 Component

```dsl
!identifiers hierarchical

model {
    ordering = softwareSystem "온라인 주문 시스템" {
        web = container "웹 앱" "고객 UI를 제공한다." "TypeScript + React"
        api = container "주문 API" "주문 기능을 제공한다." "Kotlin + Spring Boot" {
            controller = component "주문 컨트롤러" "HTTP 요청을 검증하고 유스케이스를 호출한다." "Spring MVC"
            service = component "주문 서비스" "주문 생성 흐름을 조정한다." "Kotlin"
        }
        database = container "주문 DB" "주문 데이터를 저장한다." "PostgreSQL" {
            tags "Database"
        }
    }

    ordering.web -> ordering.api "주문 API를 호출한다." "JSON/HTTPS"
    ordering.api.controller -> ordering.api.service "주문 생성을 요청한다." "In-process call"
    ordering.api -> ordering.database "주문을 읽고 쓴다." "JDBC/TLS"
}
```

Container와 Component는 상위 요소 안에 중첩해 C4 계층을 명시한다. 기술은 설명과 별도 필드로 적는다.

## 10.4 View

```dsl
views {
    systemLandscape "Landscape" {
        include *
        autoLayout lr
    }

    systemContext ordering "SystemContext" {
        include *
        autoLayout lr
    }

    container ordering "Containers" {
        include *
        autoLayout lr
    }

    component ordering.api "ApiComponents" {
        include *
        autoLayout lr
    }
}
```

각 View에는 안정적인 고유 key를 명시하는 것이 좋다. 자동 생성 key는 시간이 지나며 바뀔 수 있고 수동 레이아웃 정보를 잃을 수 있다. ([DSL Basics](https://docs.structurizr.com/dsl/basics), [View 문법](https://docs.structurizr.com/dsl/language))

### `include`와 `exclude`

```dsl
container ordering "Containers" {
    include *
    exclude "element.tag==InternalOnly"
    autoLayout lr
}
```

명시적 식별자, tag, type, parent, 관계 방향 표현식으로 View 내용을 고를 수 있다. 복잡한 대규모 모델에서는 “모델을 복사”하지 않고 “같은 모델의 다른 부분집합”을 만드는 핵심 기능이다. ([DSL Expressions](https://docs.structurizr.com/dsl/expressions))

## 10.5 Implied Relationship

Person이 내부 Container와 관계를 가지면, Structurizr는 기본적으로 Person과 그 상위 Software System 사이의 관계를 추론할 수 있다. 이 덕분에 Context와 Container View가 같은 상세 관계에서 일관되게 만들어진다.

```dsl
!impliedRelationships true
```

필요하면 `false`로 끌 수 있다. 자동 추론은 편리하지만, AI가 만든 모델을 검토할 때 의도하지 않은 상위 관계가 생기지 않았는지 확인해야 한다. ([Implied relationships](https://docs.structurizr.com/dsl/implied-relationships))

## 10.6 Style과 Tag

```dsl
views {
    styles {
        element "Person" {
            shape person
            background #08427b
            color #ffffff
        }
        element "Software System" {
            background #1168bd
            color #ffffff
        }
        element "Container" {
            background #438dd5
            color #ffffff
        }
        element "Database" {
            shape cylinder
        }
        relationship "Async" {
            dashed true
            color #7b1fa2
        }
    }
}
```

Tag는 CSS class처럼 공통 스타일을 적용한다. Style은 모델 의미가 정해진 뒤 마지막에 다듬는다. 색·모양의 뜻은 다이어그램 범례와 일치시킨다. ([DSL styling 튜토리얼](https://docs.structurizr.com/dsl/tutorial))

---

## 11. 전체 실전 예제: 온라인 주문 시스템

아래 예제는 Context, Container, Component, Dynamic, Deployment View를 하나의 모델에서 만드는 출발점이다. 실제 시스템에 맞게 이름, 책임, 기술, 관계를 수정해야 한다.

```dsl
workspace "온라인 주문 시스템" "C4 모델 학습용 예제" {
    !identifiers hierarchical

    model {
        customer = person "온라인 고객" "상품을 검색하고 주문하며 주문 상태를 확인한다."
        support = person "고객지원 담당자" "주문과 환불 상태를 확인한다."

        paymentProvider = softwareSystem "외부 결제 서비스" "결제를 승인하고 결과를 반환한다."
        emailSystem = softwareSystem "이메일 서비스" "고객에게 거래 이메일을 전송한다."

        ordering = softwareSystem "온라인 주문 시스템" "상품 주문 접수부터 처리와 알림까지 관리한다." {
            web = container "고객 웹 앱" "상품 검색, 장바구니, 주문 UI를 제공한다." "TypeScript + React"

            api = container "주문 API" "주문 생성·조회 API와 업무 흐름을 제공한다." "Kotlin + Spring Boot" {
                orderController = component "주문 컨트롤러" "HTTP 요청을 검증하고 주문 유스케이스를 호출한다." "Spring MVC"
                orderService = component "주문 서비스" "주문 생성과 상태 변경을 조정한다." "Kotlin"
                orderRepository = component "주문 저장소" "주문 데이터 접근을 캡슐화한다." "Spring Data JDBC"
                paymentGateway = component "결제 게이트웨이" "외부 결제 서비스 호출을 캡슐화한다." "Kotlin HTTP client"
                eventPublisher = component "주문 이벤트 발행기" "주문 이벤트를 메시지 토픽에 발행한다." "Kafka client"
            }

            database = container "주문 데이터베이스" "주문, 주문 항목, 결제 상태를 저장한다." "PostgreSQL" {
                tags "Database"
            }

            orderEvents = container "주문 이벤트 토픽" "OrderPlaced 등 주문 이벤트를 보관하고 전달한다." "Apache Kafka topic" {
                tags "Queue"
            }

            notificationWorker = container "알림 워커" "주문 이벤트를 소비해 고객 알림을 요청한다." "Kotlin + Kafka client"
        }

        customer -> ordering.web "상품을 검색하고 주문한다." "HTTPS"
        support -> ordering.api "주문과 환불 상태를 조회한다." "JSON/HTTPS"
        ordering.web -> ordering.api "주문 생성·조회 API를 호출한다." "JSON/HTTPS"

        ordering.api.orderController -> ordering.api.orderService "주문 처리를 요청한다." "In-process call"
        ordering.api.orderService -> ordering.api.orderRepository "주문 저장을 요청한다." "In-process call"
        ordering.api.orderRepository -> ordering.database "주문 데이터를 읽고 쓴다." "JDBC/TLS"
        ordering.api.orderService -> ordering.api.paymentGateway "결제 승인을 요청한다." "In-process call"
        ordering.api.paymentGateway -> paymentProvider "결제 승인 요청을 전송한다." "JSON/HTTPS"
        ordering.api.orderService -> ordering.api.eventPublisher "OrderPlaced 이벤트 발행을 요청한다." "In-process call"
        ordering.api.eventPublisher -> ordering.orderEvents "OrderPlaced 이벤트를 발행한다." "Kafka protocol/TLS"
        ordering.notificationWorker -> ordering.orderEvents "주문 이벤트를 구독한다." "Kafka protocol/TLS"
        ordering.notificationWorker -> emailSystem "주문 확인 이메일 전송을 요청한다." "JSON/HTTPS"

        production = deploymentEnvironment "Production" {
            cloud = deploymentNode "Cloud" "운영 Cloud 환경" "AWS" {
                edge = infrastructureNode "Public Load Balancer" "외부 HTTPS 트래픽을 전달한다." "AWS ALB"

                appCluster = deploymentNode "Application Cluster" "애플리케이션 실행 환경" "Kubernetes" {
                    webInstance = containerInstance ordering.web
                    apiInstance = containerInstance ordering.api
                    workerInstance = containerInstance ordering.notificationWorker
                }

                dataPlatform = deploymentNode "Data Platform" "관리형 데이터 서비스" "AWS managed services" {
                    databaseInstance = containerInstance ordering.database
                    topicInstance = containerInstance ordering.orderEvents
                }
            }
        }
    }

    views {
        systemContext ordering "SystemContext" {
            include *
            autoLayout lr
        }

        container ordering "Containers" {
            include *
            autoLayout lr
        }

        component ordering.api "OrderApiComponents" {
            include *
            autoLayout lr
        }

        dynamic ordering "PlaceOrder" "고객이 주문을 생성하는 주요 흐름" {
            ordering.web -> ordering.api "주문 생성을 요청한다."
            ordering.api -> paymentProvider "결제 승인을 요청한다."
            ordering.api -> ordering.database "승인된 주문을 저장한다."
            ordering.api -> ordering.orderEvents "OrderPlaced 이벤트를 발행한다."
            autoLayout lr
        }

        deployment ordering production "ProductionDeployment" {
            include *
            autoLayout lr
        }

        styles {
            element "Person" {
                shape person
                background #08427b
                color #ffffff
            }
            element "Software System" {
                background #1168bd
                color #ffffff
            }
            element "Container" {
                background #438dd5
                color #ffffff
            }
            element "Component" {
                background #85bbf0
                color #000000
            }
            element "Database" {
                shape cylinder
            }
            element "Queue" {
                shape pipe
            }
        }
    }
}
```

### 예제 검토 시 주의점

- `Production`의 실제 네트워크 관계를 더 정밀하게 보여주려면 ALB와 Container Instance의 관계를 Deployment 모델에 명시한다.
- Dynamic View는 정적 모델에 존재하는 관계의 ordered instance를 보여준다. 모델에 없는 상호작용을 임의로 그리지 않는다.
- 실제 시스템에서 결제 승인과 DB 저장 순서는 보상 트랜잭션 전략에 따라 달라질 수 있다. 예제 흐름을 사실로 받아들이지 말고 팀 설계에 맞춘다.
- AI가 생성한 기술명과 프로토콜은 반드시 코드·설정·운영 자료로 확인한다.

---

## 12. Structurizr 실행과 결과 확인

## 12.1 설치 없이 시작

[Structurizr Playground](https://playground.structurizr.com/)에 DSL을 붙여 넣어 학습할 수 있다. 공식 튜토리얼도 Playground를 사용하며 별도 설치가 필요 없다. 민감한 실제 아키텍처 정보를 외부 서비스에 붙여 넣기 전에는 조직 보안 정책을 확인한다.

## 12.2 로컬 실행

Docker가 있다면 공식 quickstart 방식은 다음과 같다.

```bash
docker pull structurizr/structurizr
docker run -it --rm -p 8080:8080 \
  -v /absolute/path/to/workspace:/usr/local/structurizr \
  structurizr/structurizr local
```

브라우저에서 `http://localhost:8080`을 열고 `workspace.dsl`을 수정한다. 다이어그램 편집기에서 수동 레이아웃을 조정할 수 있고 변경은 `workspace.json`에 저장된다. ([Structurizr Local quickstart](https://docs.structurizr.com/local/quickstart))

## 12.3 Validate, Inspect, Export

Structurizr 명령 실행기는 설치 방식에 따라 래퍼 명령이 다를 수 있지만 핵심 subcommand는 다음과 같다.

```bash
validate -workspace workspace.dsl
inspect -workspace workspace.dsl -severity error,warning
export -workspace workspace.dsl -format mermaid -output diagrams
export -workspace workspace.dsl -format plantuml/c4plantuml -output diagrams
export -workspace workspace.dsl -format static -output site
```

- `validate`: DSL/JSON이 파싱 가능한지 확인
- `inspect`: 누락 설명, 기술, 관계, 뷰, 레이아웃 등의 위반 검사
- `export`: View별 PlantUML, C4-PlantUML, Mermaid, static HTML, PNG, SVG 등 생성

공식 export 문서는 외부 형식이 Structurizr renderer의 모든 shape/기능을 지원하지는 않는다고 경고한다. Mermaid/PlantUML은 자동 레이아웃과 기존 문서 파이프라인 통합에 좋지만, 수동 배치와 interactive zoom은 제한된다. ([Validate](https://docs.structurizr.com/validate), [Inspect](https://docs.structurizr.com/inspect), [Export](https://docs.structurizr.com/export))

---

## 13. AI로 C4 모델을 만드는 올바른 방식

AI의 역할은 최종 진실을 발명하는 것이 아니라 다음 작업을 가속하는 것이다.

- 화이트보드·텍스트 설명·코드에서 후보 요소 추출
- Structurizr DSL 초안 생성
- 반복되는 설명과 관계 라벨 정리
- C4 추상화 위반 탐지
- 누락된 설명·기술·관계 후보 제안
- 여러 팀 workspace에서 landscape 후보 생성
- View를 Mermaid/PlantUML로 내보내기

Structurizr 공식 문서는 AI가 손그림 Context 다이어그램을 DSL로 바꾸고, 별도 Container 다이어그램의 내용을 이어서 추가하는 흐름을 예로 든다. 최소 프롬프트로도 초안은 만들 수 있지만 정리가 필요하다고 명시한다. ([DSL generation](https://docs.structurizr.com/ai/dsl-generation))

### 13.1 권장 AI 반복 루프

```text
사실 자료 수집
  ↓
추상화 분류
  ↓
모델 초안 생성
  ↓
DSL validate
  ↓
workspace inspect
  ↓
렌더링 및 사람 검토
  ↓
코드·운영 사실과 대조
  ↓
수정 후 Git 리뷰
```

### 13.2 한 번에 모든 것을 요구하지 않는다

권장 순서:

1. Person, 대상 Software System, 외부 Software System만 추출한다.
2. System Context 모델과 View만 만든다.
3. 범위와 관계를 사람이 승인한다.
4. 대상 System의 Container를 추가한다.
5. 기술과 프로토콜을 증거로 채운다.
6. 필요한 Container만 Component로 확대한다.
7. 필요한 use case만 Dynamic으로 만든다.
8. 운영 자료를 근거로 Deployment를 만든다.
9. validate와 inspect 결과를 해결한다.

### 13.3 사실·추정·미확인을 구분한다

AI에게 다음 규칙을 명시한다.

- 자료에 없는 요소·기술·프로토콜을 사실처럼 추가하지 않는다.
- 불명확한 항목은 `TBD`나 별도 질문 목록으로 남긴다.
- 추론한 관계에는 근거와 신뢰도를 기록한다.
- 이름을 임의로 바꾸지 않고 원래 코드·운영 용어와 매핑한다.
- C4 추상화가 애매하면 가능한 분류와 선택 기준을 함께 제시한다.

### 13.4 보안

- 소스 코드, 내부 URL, IP, 계정, 인증 정보, 고객 데이터, 취약점 정보를 외부 AI에 보내기 전에 정책을 확인한다.
- 비밀 값은 DSL에 넣지 않는다.
- 외부 MCP 서버 사용 시 전송 데이터와 연결 정책을 검토한다.
- 민감 모델은 self-hosted Structurizr/MCP 또는 승인된 환경에서 처리한다.

---

## 14. Structurizr MCP가 제공하는 검증 도구

공식 Structurizr MCP 서버는 독립 실행 가능한 무료 오픈소스 서버이며 stateless HTTP transport를 지원한다. 주요 도구는 다음과 같다. ([Structurizr MCP](https://docs.structurizr.com/ai/mcp))

| 기능 | 입력 | 결과 |
|---|---|---|
| Validate DSL | DSL | 파싱 가능하면 OK, 아니면 오류 |
| Parse DSL | DSL | JSON workspace 또는 오류 |
| Inspect DSL | DSL | inspection 위반 목록 |
| Export to Mermaid | DSL + View key | Mermaid 텍스트 |
| Export to PlantUML | DSL + View key | PlantUML 텍스트 |
| Export to C4-PlantUML | DSL + View key | C4-PlantUML 텍스트 |
| Server workspace operations | 서버 URL·workspace 정보 | create/read/update/delete 등 |

공식 호스팅 인스턴스는 `https://mcp.structurizr.com/mcp`에 있으며 DSL, PlantUML, Mermaid 도구가 활성화되어 있다고 문서에 안내되어 있다. 실제 조직 정보에 사용할 때는 보안 정책을 먼저 확인한다.

### AI + MCP 권장 지시문

```text
1. 아래 자료에서 확인 가능한 사실만 사용해 Structurizr DSL을 작성하라.
2. C4 계층을 지켜 Person > Software System > Container > Component를 분류하라.
3. 먼저 System Context와 Container View만 생성하라.
4. 각 요소에 이름·유형·설명, Container에는 기술을 기입하라.
5. 각 관계에 방향과 구체적 설명, Container 간 관계에는 프로토콜을 기입하라.
6. 모든 View에 안정적인 고유 key와 autoLayout lr을 지정하라.
7. MCP로 validate하고 오류를 수정하라.
8. inspect 결과를 심각도별로 보고하고, 근거 없는 내용을 발명하지 말라.
9. 미확인 정보는 DSL에 추정값으로 넣지 말고 질문 목록으로 분리하라.
```

### 손그림을 변환할 때의 프롬프트

```text
이 이미지의 다이어그램을 Structurizr DSL로 변환하라.

- 현재 이미지는 [System Context/Container/Component] 다이어그램이다.
- 읽을 수 없는 텍스트는 추측하지 말고 `UNREADABLE_n`으로 표시하라.
- 선의 방향이 불명확하면 관계를 생성하지 말고 질문 목록에 넣어라.
- 색·위치보다 상자 안의 이름, 유형, 설명과 관계 텍스트를 우선하라.
- 변환 뒤 C4 추상화 위반과 누락 필드를 목록화하라.
- DSL을 validate하고, 원본 이미지와 대응표를 제시하라.
```

### 코드베이스에서 역추출할 때의 프롬프트

```text
이 저장소를 C4 모델 후보로 분석하라.

- 프로세스/배포 단위와 데이터 저장소를 Container 후보로 찾는다.
- 패키지 이름만 보고 Software System 경계를 단정하지 않는다.
- 실행 명령, 빌드 파일, Docker/Kubernetes 설정, 네트워크 client, DB 설정을 근거로 든다.
- Component는 명확한 인터페이스와 책임 묶음이 있을 때만 제안한다.
- 요소별로 근거 파일 경로를 기록한다.
- 먼저 표로 후보와 신뢰도를 보여주고 승인 전에는 DSL을 확정하지 않는다.
```

---

## 15. Inspection을 품질 게이트로 쓰기

Structurizr inspection은 Checkstyle과 비슷하게 workspace 내용을 검사한다. 기본 위반 심각도는 `error`이고 `warning`, `info`, `ignore`로 조정할 수 있다. ([Workspace inspections](https://docs.structurizr.com/workspaces/inspections))

주요 검사 항목:

- Person/Software System/Container/Component 설명 누락
- Container/Component 기술 누락
- Deployment/Infrastructure Node 설명·기술 누락
- 연결되지 않은 요소
- 어떤 View에도 포함되지 않은 요소
- 관계 설명·기술 누락
- 빈 View 또는 View key 문제
- 레이아웃 문제
- 문서/ADR/embedded view 문제

예:

```dsl
workspace {
    properties {
        structurizr.inspection.* warning
        structurizr.inspection.model.container.technology error
        structurizr.inspection.model.relationship.description error
    }

    // ...
}
```

모든 경고를 무조건 무시하거나 모두 오류로 만드는 대신 팀의 문서 성숙도에 맞춰 단계적으로 강화한다.

권장 도입:

1. 초기에는 전체를 `info` 또는 `warning`으로 관찰한다.
2. 설명 누락과 View key 문제부터 `error`로 올린다.
3. Container 간 관계의 기술 누락을 `error`로 올린다.
4. 예외는 개별 요소에 근거와 함께 제한적으로 둔다.

---

## 16. AI 결과 검토 체크리스트

### 16.1 범위와 추상화

- [ ] 대상 Software System의 목적과 소유 경계가 분명한가?
- [ ] System Context에 Container/Component/클래스가 섞이지 않았는가?
- [ ] Container가 실행 경계 또는 데이터 저장 경계인가?
- [ ] Component가 같은 프로세스 안의 책임 묶음인가?
- [ ] 배포 노드와 Container를 구분했는가?
- [ ] managed service의 논리적 소유 자원과 호스팅 플랫폼을 구분했는가?

### 16.2 요소

- [ ] 모든 요소에 이름이 있는가?
- [ ] 모든 요소의 유형을 알 수 있는가?
- [ ] 모든 요소에 한 문장 책임 설명이 있는가?
- [ ] Container와 Component에 기술이 있는가?
- [ ] 내부 약어와 프로젝트 코드명을 설명했는가?
- [ ] 실제 코드·설정·운영 자료와 이름이 대응되는가?

### 16.3 관계

- [ ] 모든 관계는 단방향인가?
- [ ] 모든 화살표에 의도를 설명하는 동사구가 있는가?
- [ ] 설명의 주어→목적어가 화살표 방향과 일치하는가?
- [ ] Container 간 통신에 프로토콜·기술이 있는가?
- [ ] 동기와 비동기 관계가 구분되는가?
- [ ] Kafka 같은 중앙 허브가 실제 생산자-소비자 결합을 숨기지 않는가?
- [ ] 존재하지 않는 관계를 AI가 추정하지 않았는가?

### 16.4 다이어그램

- [ ] 제목에 종류와 범위가 있는가?
- [ ] 범례가 있는가?
- [ ] 색·모양·아이콘·선 스타일의 뜻을 알 수 있는가?
- [ ] 색 없이도 이해되는가?
- [ ] 선 교차가 과도하지 않은가?
- [ ] 한 장의 요소 수가 독자의 목적에 맞는가?
- [ ] 발표자 없이도 대부분 이해되는가?

### 16.5 Structurizr

- [ ] View마다 안정적인 고유 key가 있는가?
- [ ] `validate`를 통과하는가?
- [ ] `inspect` 결과를 검토했는가?
- [ ] implied relationship이 의도와 맞는가?
- [ ] Context와 Container 등 여러 View에서 같은 요소의 설명이 일관되는가?
- [ ] Export 결과에서 지원하지 않는 shape/기능이 손실되지 않았는가?

이 체크리스트는 C4 공식 [software architecture diagram review checklist](https://c4model.com/diagrams/checklist)의 제목·범위·범례·요소·관계 기준을 실무용으로 확장한 것이다.

---

## 17. 흔한 실패와 교정법

| 실패 | 왜 문제인가 | 교정 |
|---|---|---|
| 한 장에 시스템, 서버, 클래스가 섞임 | 추상화 수준을 알 수 없다. | Context/Container/Component/Deployment로 분리한다. |
| Container를 Docker로만 이해 | 논리적 실행 구조와 물리 배포가 섞인다. | Container는 앱/데이터 저장 런타임 경계, Docker는 Deployment Node로 본다. |
| `Business Logic` 상자 | 책임과 경계가 불명확하다. | 주문 처리, 가격 계산처럼 구체적인 책임 단위로 이름 짓는다. |
| 모든 선을 `Uses`로 표시 | 상호작용과 데이터 의미가 사라진다. | `주문 생성 요청을 보낸다 [JSON/HTTPS]`처럼 쓴다. |
| 양방향 화살표 한 개 | 두 관계의 주체와 의미가 모호하다. | 방향별 관계를 각각 명시한다. |
| 중앙 Kafka 상자에 모두 연결 | 실제 생산자-소비자 결합이 가려진다. | queue/topic을 모델링하거나 관계에 메시지 채널을 명시한다. |
| 모든 서비스에 Component 뷰 작성 | 유지 비용이 가치보다 커진다. | 복잡하고 중요한 Container만 확대한다. |
| 클래스 다이어그램 수동 유지 | 코드 변경 즉시 낡는다. | IDE/정적 분석으로 필요할 때 생성한다. |
| 아이콘만 사용 | 독자가 서비스 이름과 책임을 모른다. | 텍스트와 범례를 함께 사용한다. |
| AI가 기술을 추정해 채움 | 그럴듯하지만 틀린 문서가 된다. | 근거가 없는 기술은 TBD로 두고 자료로 검증한다. |
| View마다 요소를 다시 정의 | 이름·설명·관계가 어긋난다. | 하나의 Structurizr model에서 여러 View를 만든다. |
| Container 뷰에 Pod 수를 표시 | 환경별 배포 변화가 논리 구조를 오염시킨다. | Deployment 뷰로 옮긴다. |

---

## 18. 팀 운영과 유지보수

### 최소 문서 세트

대부분의 제품 팀은 다음으로 시작할 수 있다.

```text
architecture/
├─ workspace.dsl
├─ workspace.json          # 수동 레이아웃을 저장한다면
├─ docs/
│  └─ overview.md
├─ decisions/
│  ├─ 0001-record-architecture-decisions.md
│  └─ 0002-use-event-driven-notifications.md
└─ diagrams/               # 자동 생성 산출물 또는 배포 산출물
```

Structurizr DSL은 `!docs`로 Markdown/AsciiDoc 문서를, `!adrs`로 ADR을 workspace·Software System·Container에 붙일 수 있다. 경로는 부모 DSL 파일과 같은 디렉터리 또는 하위 디렉터리에 있어야 한다. ([DSL Documentation](https://docs.structurizr.com/dsl/docs), [DSL ADRs](https://docs.structurizr.com/dsl/adrs))

### PR 검토 규칙

아키텍처에 영향을 주는 변경은 다음을 함께 확인한다.

- 새 프로세스·앱·데이터 저장소가 생겼는가? → Container 모델 수정
- 외부 시스템 연동이 생겼는가? → Context와 관계 수정
- 프로토콜·기술이 바뀌었는가? → 관계 또는 Container 기술 수정
- 핵심 모듈 경계가 바뀌었는가? → 해당 Component 뷰 수정
- 운영 환경 배치가 바뀌었는가? → Deployment 수정
- 중요한 결정인가? → ADR 추가

### 권장 CI 개념

```text
PR
 ├─ DSL validate
 ├─ workspace inspect
 ├─ diagram export
 ├─ 생성물 변경 확인
 └─ 아키텍처 담당자/소유 팀 리뷰
```

문서는 달력에 맞춰 가끔 갱신하는 것보다 **구조를 변경하는 작업의 완료 조건**에 포함하는 편이 현실과 더 잘 맞는다.

### Workspace 범위

Structurizr는 기본적으로 하나의 workspace에 한 Software System의 모델·View·문서·결정을 담는 것을 권장한다. 모든 엔터프라이즈 시스템을 한 workspace에 몰아넣기보다 팀별 workspace와 결합된 Landscape를 고려한다. ([Workspace recommendations](https://docs.structurizr.com/workspaces/recommendations))

---

## 19. 학습·작성 순서 제안

### 1일차: 개념

- 추상화 네 단계 정의
- System Context와 Container 차이
- Container와 Deployment Node 차이
- 공식 Context/Container 예제 읽기

### 2일차: 손으로 모델링

- 익숙한 시스템의 Context를 화이트보드에 작성
- Container 후보를 프로세스/데이터 경계로 분류
- 제목·범례·관계 라벨로 자체 검토

### 3일차: Structurizr DSL

- Playground에서 최소 예제 실행
- `model`, `views`, identifiers, relationships 학습
- Context/Container View와 style 작성

### 4일차: 고급 View

- 복잡한 한 흐름을 Dynamic으로 작성
- 개발 또는 운영 환경을 Deployment로 작성
- include/exclude와 tag로 목적별 View 작성

### 5일차: AI와 품질 게이트

- 기존 설명 또는 손그림을 DSL 초안으로 변환
- validate/inspect 수행
- AI 추정과 확인된 사실을 구분
- Git diff 기반 리뷰

---

## 20. 최종 요약

C4 모델을 잘 그리는 일은 도형 선택이 아니라 **경계를 정확히 분류하고, 독자에게 필요한 수준만 보여주는 일**이다.

1. Context로 시스템의 목적·범위·사람·외부 의존성을 합의한다.
2. Container로 실행 애플리케이션·데이터 저장소·책임·기술·통신을 보여준다.
3. 가치가 있는 Container만 Component로 확대한다.
4. Code는 가장 중요한 부분에만 자동 생성한다.
5. 복잡한 동작은 Dynamic, 실제 환경 배치는 Deployment로 분리한다.
6. 모든 다이어그램에 제목, 범례, 요소 설명, 단방향 관계 라벨을 넣는다.
7. Structurizr에서는 하나의 모델에서 여러 View를 만들어 일관성을 유지한다.
8. AI는 DSL 초안과 검사를 가속하지만, 시스템 사실과 경계를 결정하는 책임은 사람에게 있다.
9. `validate → inspect → render → 사람 검토 → 코드/운영 자료 대조`를 반복한다.

가장 실용적인 시작점은 **System Context 한 장 + Container 한 장 + Structurizr DSL 원본**이다. 이 두 장이 정확하고 독립적으로 이해되면 C4 모델의 대부분의 가치를 이미 얻은 것이다.

---

## 21. 공식 참고 자료

### C4 모델

- [C4 모델 홈](https://c4model.com/)
- [Introduction](https://c4model.com/introduction)
- [Abstractions](https://c4model.com/abstractions)
- [Software System](https://c4model.com/abstractions/software-system)
- [Container](https://c4model.com/abstractions/container)
- [Component](https://c4model.com/abstractions/component)
- [Microservices](https://c4model.com/abstractions/microservices)
- [Queues and topics](https://c4model.com/abstractions/queues-and-topics)
- [System Context diagram](https://c4model.com/diagrams/system-context)
- [Container diagram](https://c4model.com/diagrams/container)
- [Component diagram](https://c4model.com/diagrams/component)
- [Code diagram](https://c4model.com/diagrams/code)
- [System Landscape diagram](https://c4model.com/diagrams/system-landscape)
- [Dynamic diagram](https://c4model.com/diagrams/dynamic)
- [Deployment diagram](https://c4model.com/diagrams/deployment)
- [Notation](https://c4model.com/diagrams/notation)
- [Review checklist](https://c4model.com/diagrams/checklist)
- [Tooling](https://c4model.com/tooling)

### Structurizr

- [AI + MCP](https://docs.structurizr.com/ai)
- [DSL generation with AI](https://docs.structurizr.com/ai/dsl-generation)
- [System Landscape generation](https://docs.structurizr.com/ai/landscape-generation)
- [Structurizr MCP server](https://docs.structurizr.com/ai/mcp)
- [DSL tutorial](https://docs.structurizr.com/dsl/tutorial)
- [DSL language reference](https://docs.structurizr.com/dsl/language)
- [DSL basics](https://docs.structurizr.com/dsl/basics)
- [Identifiers](https://docs.structurizr.com/dsl/identifiers)
- [Implied relationships](https://docs.structurizr.com/dsl/implied-relationships)
- [Expressions](https://docs.structurizr.com/dsl/expressions)
- [Deployment View cookbook](https://docs.structurizr.com/dsl/cookbook/deployment-view/)
- [Dynamic View cookbook](https://docs.structurizr.com/dsl/cookbook/dynamic-view/)
- [Local quickstart](https://docs.structurizr.com/local/quickstart)
- [Workspace inspections](https://docs.structurizr.com/workspaces/inspections)
- [Export](https://docs.structurizr.com/export)

---

## 부록 A. 30분 C4 워크숍 진행안

### 0–5분: 범위

- 대상 Software System 이름과 한 문장 목적
- 소유 팀
- 오늘 답할 질문

### 5–12분: Context

- Person 역할 포스트잇
- 직접 연결된 외부 System 포스트잇
- 관계에 동사구 작성

### 12–22분: Container

- 실행 프로세스와 데이터 저장소 식별
- 각 Container의 책임과 기술 작성
- 관계에 프로토콜 작성

### 22–27분: 검토

- 추상화가 섞였는가?
- 누락 관계가 있는가?
- `Uses`와 내부 약어가 남아 있는가?
- 배포 정보가 Container 뷰에 섞였는가?

### 27–30분: 후속 조치

- 미확인 질문 담당자 지정
- DSL 변환 담당자 지정
- validate/inspect와 리뷰 일정 결정

---

## 부록 B. 요소 인벤토리 템플릿

| 식별자 | 이름 | C4 유형 | 책임 | 기술 | 소유 팀 | 근거 | 신뢰도 |
|---|---|---|---|---|---|---|---|
|  |  | Person/System/Container/Component |  |  |  | 코드·문서·인터뷰 | 확인/추정/미확인 |

## 부록 C. 관계 인벤토리 템플릿

| Source | Destination | 관계 설명 | 기술/프로토콜 | 동기/비동기 | 데이터 | 근거 | 신뢰도 |
|---|---|---|---|---|---|---|---|
|  |  | 구체적 동사구 |  |  |  | 코드·설정·trace·인터뷰 | 확인/추정/미확인 |

## 부록 D. 다이어그램 메타데이터 템플릿

```text
제목:
다이어그램 종류:
범위:
주 독자:
답하려는 질문:
모델 소유자:
근거 자료:
마지막 사실 검증일:
미확인 항목:
범례:
```
