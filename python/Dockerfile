# syntax=docker/dockerfile:1
FROM rockylinux/rockylinux:9.6 AS base
RUN dnf install -y python3.12 && dnf clean all

FROM base AS builder
RUN python3.12 -m venv /opt/venv
COPY requirements.txt ./
RUN /opt/venv/bin/pip install -r requirements.txt

FROM base AS app
RUN useradd --uid 2026 --no-create-home --shell /sbin/nologin appuser
COPY --from=builder /opt/venv /opt/venv
WORKDIR /app
COPY gunicorn.conf.py ./
COPY todo_api ./todo_api
ENV PATH=/opt/venv/bin:$PATH
EXPOSE 8080
HEALTHCHECK CMD ["python", "-m", "todo_api.healthcheck"]
USER 2026
ENTRYPOINT ["gunicorn", "--config", "gunicorn.conf.py"]
