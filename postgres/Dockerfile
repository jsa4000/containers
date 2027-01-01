# The official Postgres image plus pgvector (`vector`) and pgBackRest, from the PGDG apt repository the official
# image already configures, instead of a vendor image.
#
# Staying on `postgres:<version>` keeps Postgres updates on the official release cadence and the
# same Debian base as the data volume (so the volume is reusable across rebuilds).
# `PG_MAJOR` comes from the base image, so the FROM tag is the only Postgres version to bump.

# gosu, which the entrypoint drops root with, rebuilt with a current Go: upstream's release binaries keep an old
# toolchain whose standard library every image scanner flags.
# renovate: datasource=docker depName=golang
ARG GOLANG_VERSION=1.27.5
# renovate: datasource=github-releases depName=tianon/gosu
ARG GOSU_VERSION=1.20

FROM golang:${GOLANG_VERSION}-trixie AS gosu
ARG GOSU_VERSION
RUN set -eux; \
  git clone --depth 1 --branch "${GOSU_VERSION}" https://github.com/tianon/gosu.git /src; \
  cd /src; \
  CGO_ENABLED=0 go build -trimpath -ldflags '-s -w' -o /gosu .; \
  /gosu nobody true

FROM postgres:19.0

LABEL maintainer="Javier Santos <jsa4000@gmail.com>" \
      org.opencontainers.image.authors="Javier Santos <jsa4000@gmail.com>" \
      org.opencontainers.image.url="https://github.com/jsa4000/containers.git" \
      org.opencontainers.image.licenses="Apache License" \
      org.opencontainers.image.title="postgres" \
      org.opencontainers.image.description="Container image for postgres with pgvector and pgBackRest"

# The Debian packages the base image froze at its build date take the fixes published since.
# pgBackRest is here because Postgres runs `archive_command` in its own container. Without that setting it does nothing.
# It verifies an S3 endpoint against ca-certificates; jq and curl let a backup script read its JSON and ping a monitor.
RUN set -eux; \
  apt-get update; \
  apt-get upgrade -y; \
  apt-get install -y --no-install-recommends ca-certificates curl jq pgbackrest "postgresql-${PG_MAJOR}-pgvector"; \
  rm -rf /var/lib/apt/lists/*

COPY --from=gosu /gosu /usr/local/bin/gosu

# Creates one user and database (with `vector` and `pg_trgm`) per entry in
# POSTGRES_MULTIPLE_DATABASES on first start. No-op when the variable is unset.
COPY --chmod=755 scripts/init-postgres.sh /docker-entrypoint-initdb.d/10-init-databases.sh
