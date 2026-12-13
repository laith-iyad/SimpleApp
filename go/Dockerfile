# syntax=docker/dockerfile:1
FROM rockylinux/rockylinux:9.6 AS base

FROM base AS builder
RUN dnf install -y golang
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY *.go ./
RUN CGO_ENABLED=0 go build -o todo-api .

FROM base AS app
RUN useradd --uid 2026 --no-create-home --shell /sbin/nologin appuser
COPY --from=builder /src/todo-api /usr/local/bin/todo-api
EXPOSE 8080
HEALTHCHECK CMD ["/usr/local/bin/todo-api", "--healthcheck"]
USER 2026
ENTRYPOINT ["/usr/local/bin/todo-api"]
