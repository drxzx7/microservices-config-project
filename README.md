# Microservices Config Project

A simple Spring Boot microservices application that shows **automatic configuration refresh** with **Spring Cloud Config** and **Spring Cloud Bus**, using **RabbitMQ** as the message broker. When a developer changes a property file in GitHub, the running services pick up the new values without a restart, and the updated message shows in the browser.

## Architecture

Eureka Server -> Config Server -> Product Service -> Order Service -> API Gateway
|
RabbitMQ (Spring Cloud Bus)


| Component | Role | Port |
|---|---|---|
| Eureka Server | Service discovery and registry | 8761 |
| Config Server | Serves configuration from the GitHub repo | 8888 |
| Product Service | Returns product/cart message | 8080 |
| Order Service | Returns order message | 8081 |
| API Gateway | Single entry point | 8085 |
| RabbitMQ | Message broker for Spring Cloud Bus | 5672 (UI: 15672) |

## Goal
Change a property file in GitHub, trigger a bus refresh, and every connected service shows the updated `app.message` and `app.department` when you hit its URL in the browser.

## Tech Stack
- Java 17+
- Spring Boot
- Spring Cloud Netflix Eureka
- Spring Cloud Config
- Spring Cloud Gateway
- Spring Cloud Bus (AMQP)
- RabbitMQ
- Maven

## Configuration Files in GitHub
The Config Server reads these files from the configuration repository.

**ProductService.properties**
```properties
server.port = 8080
app.message = Dear Customer, Here is your List of Products added to your cart.
app.department = product management.
```

**OrderService.properties**
```properties
server.port = 8081
app.message = Dear Customer, Here is your list of orders.
app.department = order management.
```

**ApiGatewayService.properties**
```properties
server.port = 8085
app.message = Hey there, I am from Spring Config Server.
app.department = api gateway management.
```

## Prerequisites
- JDK 17+
- Maven
- RabbitMQ running locally (or in Docker)
- A GitHub repository holding the three property files above

Start RabbitMQ with Docker:
```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```

## Getting Started

### 1. Clone
```bash
git clone https://github.com/drxzx7/microservices-config-project.git
cd microservices-config-project
```

### 2. Start in this order
1. RabbitMQ
2. Eureka Server
3. Config Server
4. Product Service
5. Order Service
6. API Gateway

```bash
mvn spring-boot:run   # run inside each module folder
```

## How It Works

**Config Server** (`application.properties`)
```properties
server.port=8888
spring.application.name=ConfigServer
spring.cloud.config.server.git.uri=<your-github-config-repo-url>
spring.cloud.config.server.git.default-label=main
eureka.client.service-url.defaultZone=http://localhost:8761/eureka
management.endpoints.web.exposure.include=*
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
```

**Client services** (Product, Order, API Gateway)
```properties
spring.application.name=ProductService   # OrderService / ApiGatewayService
spring.config.import=optional:configserver:http://localhost:8888
management.endpoints.web.exposure.include=*
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
```

Required dependencies: `spring-cloud-starter-config`, `spring-cloud-starter-bus-amqp`, `spring-boot-starter-actuator`, `spring-cloud-starter-netflix-eureka-client`.

Controllers that should refresh are annotated with `@RefreshScope` and read the values like this:
```java
@Value("${app.message}")
private String message;

@Value("${app.department}")
private String department;
```

## Testing the Auto Refresh

1. Open the service URLs in your browser and note the current message:
   - Product Service: `http://localhost:8080/<endpoint>`
   - Order Service: `http://localhost:8081/<endpoint>`
   - API Gateway: `http://localhost:8085/<endpoint>`
2. Edit a property file in GitHub, for example change `app.message` in `OrderService.properties`, and commit.
3. Trigger the bus refresh once. Every service receives it through RabbitMQ:
   ```bash
   curl -X POST http://localhost:8888/actuator/busrefresh
   ```
4. Reload the browser URL. The new message appears without restarting any service.

To automate step 3, add a GitHub webhook that calls `/actuator/busrefresh` (or `/monitor` with `spring-cloud-config-monitor`) on every push.

## Useful URLs
| URL | Purpose |
|---|---|
| `http://localhost:8761` | Eureka dashboard |
| `http://localhost:8888/OrderService/default` | Config Server view of a service's config |
| `http://localhost:15672` | RabbitMQ management UI (guest/guest) |

## Project Structure

microservices-config-project/
├── eureka-server/
├── config-server/
├── product-service/
├── order-service/
├── api-gateway/
└── README.md

## Author
[drxzx7](https://github.com/drxzx7)
