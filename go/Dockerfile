# syntax=docker/dockerfile:1
FROM rockylinux/rockylinux:9.6 AS build
RUN dnf install -y --nodocs --setopt=install_weak_deps=False golang \
 && dnf clean all \
 && rm -rf /var/cache/dnf
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY *.go ./
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o todo-api .

FROM rockylinux/rockylinux:9.6
RUN useradd --uid 2026 --no-create-home --shell /sbin/nologin appuser
COPY --from=build /src/todo-api /usr/local/bin/todo-api
ARG APP_VERSION=dev
LABEL org.opencontainers.image.version=$APP_VERSION
ENV APP_VERSION=$APP_VERSION
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD ["/usr/local/bin/todo-api", "--healthcheck"]
USER 2026
ENTRYPOINT ["/usr/local/bin/todo-api"]
