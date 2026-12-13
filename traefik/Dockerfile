ARG BUILD_FROM
FROM $BUILD_FROM

# Pinned to a specific Traefik release, not "latest" —
# this binary terminates TLS for the whole home and the config schema in this
# add-on is v3 syntax that does not carry back to v2. Bump deliberately.
ARG TRAEFIK_VERSION=v3.7.20
# SHA-256 of that release's two archives, changed together with the version.
# The checksums file beside them only shows a broken download, not a replaced one.
ARG TRAEFIK_SHA256_AMD64=389736d8b121d4d41e044294df03ba4d8fe4ea3744e38ae270c10fbdaab8e10a
ARG TRAEFIK_SHA256_ARM64=123f4163c0c833054d3cb6087006011a8db13fcdb2ee8c18c5c6a711710fa38e
ARG BUILD_ARCH

RUN apk add --no-cache jq inotify-tools curl \
 && case "${BUILD_ARCH}" in \
      aarch64) TARCH=linux_arm64; TSHA="${TRAEFIK_SHA256_ARM64}" ;; \
      amd64)   TARCH=linux_amd64; TSHA="${TRAEFIK_SHA256_AMD64}" ;; \
      *) echo "unsupported arch ${BUILD_ARCH}" >&2; exit 1 ;; \
    esac \
 && curl -fsSL -o /tmp/traefik.tar.gz \
      "https://github.com/traefik/traefik/releases/download/${TRAEFIK_VERSION}/traefik_${TRAEFIK_VERSION}_${TARCH}.tar.gz" \
 && echo "${TSHA}  /tmp/traefik.tar.gz" | sha256sum -c - \
 && tar -xzf /tmp/traefik.tar.gz -C /usr/local/bin traefik \
 && chmod +x /usr/local/bin/traefik \
 && rm -f /tmp/traefik.tar.gz \
 && traefik version

COPY rootfs /
