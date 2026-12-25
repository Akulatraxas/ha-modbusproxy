FROM ghcr.io/home-assistant/base:3.24

# Install python + pip
WORKDIR /srv
RUN \
  apk add --no-cache \
    python3 py3-pip py3-yaml

# Prepare venv
RUN cd /srv && python3 -m venv venv

# Install modbus-proxy + py3yaml via pip.
# MODBUS_PROXY_SOURCE is anything pip can install: a release name, an archive
# address or a folder inside the image. The default is one fixed commit of
# the proxy with the cache and the options for slow devices.
ARG MODBUS_PROXY_SOURCE="https://github.com/traktore-org/modbus-proxy/archive/d58005c1f2e11fb32c5d0109731e14d404231409.tar.gz"
RUN cd /srv && source ./venv/bin/activate && \
    pip install "${MODBUS_PROXY_SOURCE}" PyYAML


# Copy the service definition (S6 overlay)
COPY rootfs /

LABEL \
    org.opencontainers.image.title="Home Assistant App: modbus-proxy" \
    org.opencontainers.image.description="Connect several clients to one modbus device" \
    org.opencontainers.image.source="https://github.com/Akulatraxas/ha-modbusproxy" \
    org.opencontainers.image.licenses="Apache License 2.0"
