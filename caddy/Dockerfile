# renovate: datasource=docker depName=caddy
ARG CADDY_VERSION=2.11.9
# renovate: datasource=github-releases depName=caddy-dns/cloudflare
ARG CADDY_DNS_CLOUDFLARE_VERSION=v0.2.4
# Caddy's own dependencies raised past the release's go.mod, for fixes it has not picked up yet: drop each once a
# Caddy release requires that version or newer.
# renovate: datasource=go depName=golang.org/x/net
ARG X_NET_VERSION=v0.62.0
# renovate: datasource=go depName=github.com/klauspost/compress
ARG KLAUSPOST_COMPRESS_VERSION=v1.21.0

FROM caddy:${CADDY_VERSION}-builder AS builder

ARG CADDY_VERSION
ARG CADDY_DNS_CLOUDFLARE_VERSION
ARG X_NET_VERSION
ARG KLAUSPOST_COMPRESS_VERSION

RUN xcaddy build v${CADDY_VERSION} \
    --with github.com/caddy-dns/cloudflare@${CADDY_DNS_CLOUDFLARE_VERSION} \
    --with github.com/mholt/caddy-ratelimit@b8d8c9a9d99ee352d675cbbe416ec2b489fc8cab \
    --replace golang.org/x/net=golang.org/x/net@${X_NET_VERSION} \
    --replace github.com/klauspost/compress=github.com/klauspost/compress@${KLAUSPOST_COMPRESS_VERSION}

FROM caddy:${CADDY_VERSION}-alpine

LABEL maintainer="Javier Santos <jsa4000@gmail.com>" \
      org.opencontainers.image.authors="Javier Santos <jsa4000@gmail.com>" \
      org.opencontainers.image.url="https://github.com/jsa4000/containers.git" \
      org.opencontainers.image.licenses="Apache License" \
      org.opencontainers.image.title="caddy" \
      org.opencontainers.image.description="Container image for caddy"

# The Alpine packages the base image froze at its build date (busybox, curl, musl, openssl, zlib…) take the fixes
# published since.
RUN apk upgrade --no-cache

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
