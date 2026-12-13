# syntax=docker/dockerfile:1
FROM rockylinux/rockylinux:9.6 AS base
RUN dnf install -y java-17-openjdk-headless && dnf clean all

FROM base AS builder
RUN dnf install -y maven-openjdk17
WORKDIR /src
COPY pom.xml ./
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B package

FROM base AS app
RUN useradd --uid 2026 --no-create-home --shell /sbin/nologin appuser
COPY --from=builder /src/target/todo-api.jar /opt/todo-api/todo-api.jar
EXPOSE 8080
HEALTHCHECK CMD ["java", "-jar", "/opt/todo-api/todo-api.jar", "--healthcheck"]
USER 2026
ENTRYPOINT ["java", "-jar", "/opt/todo-api/todo-api.jar"]
