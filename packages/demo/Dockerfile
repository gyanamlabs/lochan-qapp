# demo domain package image (Tier 2)
# Usage: COPY --from=demo:latest /pkg/ /app/packages/demo/
FROM busybox
# Opencontainers provenance — the LABELs daksh verify requires on every package image.
LABEL org.opencontainers.image.source="https://github.com/gyanamlabs/lochan-qapp"
LABEL org.opencontainers.image.licenses="MIT"
COPY . /pkg/
