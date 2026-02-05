ARG UV_VERSION=0.9.28
ARG DEBIAN_VERSION=trixie

FROM ghcr.io/astral-sh/uv:${UV_VERSION} AS uv

FROM mcr.microsoft.com/devcontainers/base:${DEBIAN_VERSION}
COPY --from=uv --chown=vscode:vscode /uv /uvx /bin/
