# springboot-kotlin-coroutines-demo

## Reactive Spring Boot with Kotlin Coroutines

[![Java CI with Gradle](https://github.com/hendisantika/springboot-kotlin-coroutines-demo/actions/workflows/gradle.yml/badge.svg)](https://github.com/hendisantika/springboot-kotlin-coroutines-demo/actions/workflows/gradle.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Kotlin](https://img.shields.io/badge/Kotlin-2.5.0-7F52FF?logo=kotlin)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?logo=springboot)
![Gradle](https://img.shields.io/badge/Gradle-9.9.3-02303A?logo=gradle)

This project implements a reactive counter using Spring Boot (WebFlux), Kotlin, Kotlin Coroutines, and Redis
(reactive Redis template + Pub/Sub). It is based on
[this blog post](https://todd.ginsberg.com/post/springboot-reactive-kotlin-coroutines/) by Todd Ginsberg.

### Getting The Code

```shell
git clone https://github.com/hendisantika/springboot-kotlin-coroutines-demo.git
cd springboot-kotlin-coroutines-demo
```

### Build Information

Technologies used in this project:

1. Java 25 (Gradle toolchain, `JvmTarget.JVM_25`)
2. Spring Boot 4.2.0 (WebFlux + Spring Data Redis Reactive)
3. Kotlin 2.5.0 + Kotlin Coroutines (`kotlinx-coroutines-reactor`)
4. Jackson 3 (`tools.jackson`) for JSON serialization of Redis values
5. Gradle 9.9.3 (wrapper included)

To run this project, you'll need:

1. JDK 25 installed
2. Redis running on the default port (`localhost:6379`)
3. A cursory understanding of reactive concepts and Spring Boot

Quick way to start Redis with Docker:

```shell
docker run -d --name redis -p 6379:6379 redis:latest
```

If your Redis server runs elsewhere, set these in `src/main/resources/application.properties`:

```properties
spring.data.redis.host=localhost
spring.data.redis.port=6379
```

### Building & Testing

```shell
./gradlew build
```

### Running the server

```shell
./gradlew bootRun
```

### Endpoints

| Purpose                  | Method | URL       | Accept Header       |
|--------------------------|--------|-----------|---------------------|
| Current state of counter | GET    | `/`       | `application/json`  |
| Counter event stream     | GET    | `/stream` | `text/event-stream` |
| Increment counter        | PUT    | `/up`     | `application/json`  |
| Decrement counter        | PUT    | `/down`   | `application/json`  |

Example:

```shell
curl http://localhost:8080/
curl -X PUT http://localhost:8080/up
curl -N -H "Accept: text/event-stream" http://localhost:8080/stream
```

### CI & Dependency Updates

- **GitHub Actions** — [`gradle.yml`](.github/workflows/gradle.yml) builds & tests on JDK 25 (Temurin) for every push
  and pull request to `main`, and submits the dependency graph for Dependabot alerts.
- **Dependabot** — [`dependabot.yml`](.github/dependabot.yml) checks Gradle dependencies daily and GitHub Actions
  weekly (Asia/Jakarta time), grouping related updates (Spring Boot, Kotlin, Jackson, Reactor, minor/patch) into
  single PRs with labels and conventional commit prefixes.

Link Article: https://todd.ginsberg.com/post/springboot-reactive-kotlin-coroutines/
