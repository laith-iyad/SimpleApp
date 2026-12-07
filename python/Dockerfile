# syntax=docker/dockerfile:1
FROM rockylinux/rockylinux:9.6 AS build
RUN dnf install -y --nodocs --setopt=install_weak_deps=False python3.12 python3.12-pip \
 && dnf clean all \
 && rm -rf /var/cache/dnf
RUN python3.12 -m venv /opt/venv
WORKDIR /src
COPY requirements.txt .
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

FROM rockylinux/rockylinux:9.6-minimal
RUN microdnf install -y --nodocs --setopt=install_weak_deps=0 python3.12 \
 && microdnf clean all \
 && echo "appuser:x:2026:2026::/nonexistent:/sbin/nologin" >> /etc/passwd \
 && echo "appuser:x:2026:" >> /etc/group
COPY --from=build /opt/venv /opt/venv
WORKDIR /app
COPY gunicorn.conf.py .
COPY todo_api/ ./todo_api/
ARG APP_VERSION=dev
LABEL org.opencontainers.image.version=$APP_VERSION
ENV APP_VERSION=$APP_VERSION
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
  CMD ["/opt/venv/bin/python", "-m", "todo_api.healthcheck"]
USER 2026
ENTRYPOINT ["/opt/venv/bin/gunicorn", "--config", "gunicorn.conf.py"]
