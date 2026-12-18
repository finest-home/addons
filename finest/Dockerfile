ARG BUILD_FROM
FROM ${BUILD_FROM}

# BUILD_VERSION is the add-on version (config.yaml), which is the integration
# release to install. The published release lays the integration out the way
# HACS does: custom_components/finest_app.
ARG BUILD_VERSION
# The fingerprint of that release's files. A tag can be moved; what is unpacked
# here has to be the release this add-on version was made for. The release
# tooling writes it together with the version.
ARG FINEST_TREE_SHA256=4dbeef2ef9d449b5b73a7abfba099cfbdbff2e548744b768912d2db861e25c4c
RUN set -eux; \
    mkdir -p /opt/finest; \
    curl -fsSL "https://github.com/finest-home/integration/archive/refs/tags/${BUILD_VERSION}.tar.gz" \
      | tar -xz -C /tmp; \
    mv /tmp/integration-*/custom_components/finest_app /opt/finest/finest_app; \
    rm -rf /tmp/integration-*; \
    test -f /opt/finest/finest_app/manifest.json; \
    cd /opt/finest/finest_app; \
    tree="$(find . -type f | LC_ALL=C sort | while IFS= read -r f; do sha256sum "$f"; done | sha256sum | cut -c1-64)"; \
    test "$tree" = "${FINEST_TREE_SHA256}"

COPY rootfs /
