# The Blackfire PHP probe for every PHP minor it supports, one folder each:
# /probes/php-<major><minor>/blackfire.so. The blackfire-probe workflow publishes
# it once per version as ghcr.io/sparkfabrik/docker-php-base-image:blackfire-probe-<version>,
# so the PHP images copy the probe from our registry and never download it.
# To move to another probe version, change BLACKFIRE_PROBE_VERSION and SHA256SUMS
# here, merge, then point BLACKFIRE_PROBE_VERSION in 8/Dockerfile to it.
ARG BLACKFIRE_PROBE_VERSION=2026.12.2
# The PHP minors the image must hold, for each architecture: SHA256SUMS lists
# exactly these.
ARG BLACKFIRE_PROBE_PHP="81 82 83 84 85 86"

# The download runs on the build platform: it only fetches files.
FROM --platform=$BUILDPLATFORM alpine:3.24 AS fetch
ARG BLACKFIRE_PROBE_VERSION
ARG BLACKFIRE_PROBE_PHP
ARG TARGETARCH
COPY SHA256SUMS /tmp/SHA256SUMS
RUN set -eu; \
    apk add --no-cache curl; \
    mkdir -p /tmp/download /tmp/unpack /probes; \
    cd /tmp/download; \
    grep "alpine_${TARGETARCH}-php-" /tmp/SHA256SUMS > SHA256SUMS; \
    expected=""; \
    for minor in ${BLACKFIRE_PROBE_PHP}; do expected="${expected}blackfire-php-alpine_${TARGETARCH}-php-${minor}.tar.gz\n"; done; \
    test "$(printf "${expected}" | sort)" = "$(awk '{print $2}' SHA256SUMS | sort)"; \
    for file in $(awk '{print $2}' SHA256SUMS); do \
        curl -A "Docker" -fsSL --retry 10 --retry-delay 5 --retry-all-errors -o "${file}" \
            "https://packages.blackfire.io/binaries/blackfire-php/${BLACKFIRE_PROBE_VERSION}/${file}"; \
    done; \
    sha256sum -c SHA256SUMS; \
    for file in $(awk '{print $2}' SHA256SUMS); do \
        minor=$(echo "${file}" | sed -E 's/.*-php-([0-9]+)\.tar\.gz$/\1/'); \
        mkdir "/tmp/unpack/${minor}" "/probes/php-${minor}"; \
        tar xzf "${file}" -C "/tmp/unpack/${minor}"; \
        test "$(find "/tmp/unpack/${minor}" -name 'blackfire-*.so' | wc -l)" -eq 1; \
        mv /tmp/unpack/"${minor}"/blackfire-*.so "/probes/php-${minor}/blackfire.so"; \
    done; \
    for minor in ${BLACKFIRE_PROBE_PHP}; do test -s "/probes/php-${minor}/blackfire.so"; done; \
    test "$(find /probes -name blackfire.so | wc -l)" -eq "$(echo ${BLACKFIRE_PROBE_PHP} | wc -w)"; \
    rm -rf /tmp/download /tmp/unpack

FROM scratch
COPY --from=fetch /probes /probes
