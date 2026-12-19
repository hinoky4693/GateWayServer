# DowaDream | API Gateway

MSA 기반 DowaDream 프로젝트의 요청 진입점입니다. 서비스별 경로에 따라 요청을 전달하고 Eureka에 등록된 서비스 이름을 활용합니다.

## Tech Stack

Java 17 / Spring Cloud Gateway / WebFlux / Eureka Client / Spring Security / JWT / Gradle

## Request Flow

```mermaid
flowchart LR
    A[Client] --> G[Gateway]
    G --> C[CustomerCare]
    G --> U[User Service]
    G --> R[Errand Service]
    G -. discovery .-> E[Eureka]
```

## Routing

[CustomRoute.java](src/main/java/com/dowadream/gateway/config/CustomRoute.java)에 정의된 주요 라우팅입니다.

| Request path | Service |
| --- | --- |
| `/customercare/**` | `lb://CUSTOMERCARE` |
| `/ErrandService/**` | `lb://ERRANDSERVICE` |
| `/users/**` | `lb://users` |

## 고객센터 요청 예시

공지사항과 FAQ, 문의 API는 `/customercare` 경로를 공유합니다. [라우팅 규칙](https://github.com/hinoky4693/GateWayServer/blob/main/src/main/java/com/dowadream/gateway/config/CustomRoute.java#L21-L29)에서 해당 경로의 GET, POST, PUT, DELETE 요청을 `lb://CUSTOMERCARE`로 전달합니다.

제가 담당한 [고객센터의 답변 등록 로직](https://github.com/hinoky4693/CustomerCare/blob/main/src/main/java/com/dowadream/customercare/serviceImpl/InquiryServiceImpl.java#L120-L180)에서는 문의가 있는지, 기존 답변이 있는지 확인합니다.

## Code Guide

- [Route configuration](src/main/java/com/dowadream/gateway/config/CustomRoute.java)
- [Security configuration](src/main/java/com/dowadream/gateway/config/SecurityConfig.java)
- [JWT components](src/main/java/com/dowadream/gateway/JWT)

이 저장소는 팀 프로젝트의 Gateway 구성입니다. 개인 담당 영역인 고객센터 서버는 아래 링크에서 확인할 수 있습니다.

## Related Services

[CustomerCare](https://github.com/hinoky4693/CustomerCare) / [Eureka Server](https://github.com/hinoky4693/EurekaServer) / [Config Server](https://github.com/hinoky4693/ConfigServer)
