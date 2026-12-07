# syntax=docker/dockerfile:1
FROM rockylinux/rockylinux:9.6 AS build
RUN dnf install -y --nodocs --setopt=install_weak_deps=False java-17-openjdk-devel maven-openjdk17 \
 && dnf clean all \
 && rm -rf /var/cache/dnf
WORKDIR /src
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src/ ./src/
RUN mvn -B package

FROM rockylinux/rockylinux:9.6-minimal
RUN microdnf install -y --nodocs --setopt=install_weak_deps=0 java-17-openjdk-headless \
 && microdnf clean all \
 && echo "appuser:x:2026:2026::/nonexistent:/sbin/nologin" >> /etc/passwd \
 && echo "appuser:x:2026:" >> /etc/group
WORKDIR /app
COPY --from=build /src/target/todo-api.jar /app/todo-api.jar
ARG APP_VERSION=dev
LABEL org.opencontainers.image.version=$APP_VERSION
ENV APP_VERSION=$APP_VERSION
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=20s --retries=3 \
  CMD ["java", "-jar", "/app/todo-api.jar", "--healthcheck"]
USER 2026
ENTRYPOINT ["java", "-jar", "/app/todo-api.jar"]
