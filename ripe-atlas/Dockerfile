ARG BUILD_FROM
ARG BUILD_NAME
ARG BUILD_DESCRIPTION
ARG BUILD_ARCH
ARG BUILD_VERSION
ARG BUILD_DATE
ARG BUILD_REF
ARG BUILD_REPOSITORY
# Use jamesits/ripe-atlas as the base image.
# BUILD_FROM is passed by the HA Supervisor but intentionally unused here
# because we rely on the upstream probe image for the full probe runtime.
FROM jamesits/ripe-atlas:5130

LABEL \
	io.hass.name="${BUILD_NAME}" \
	io.hass.description="${BUILD_DESCRIPTION}" \
	io.hass.arch="${BUILD_ARCH}" \
	io.hass.type="addon" \
	io.hass.version=${BUILD_VERSION} \
	maintainer="JosephBlock" \
	org.opencontainers.image.title="${BUILD_NAME}" \
	org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
	org.opencontainers.image.vendor="Home Assistant Add-on" \
	org.opencontainers.image.authors="JosephBlock" \
	org.opencontainers.image.licenses="MIT" \
	org.opencontainers.image.url="https://github.com/JosephBlock/ha-atlas" \
	org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
	org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/main/README.md" \
	org.opencontainers.image.created=${BUILD_DATE} \
	org.opencontainers.image.revision=${BUILD_REF} \
	org.opencontainers.image.version=${BUILD_VERSION}

# Copy the HA startup shim
COPY run.sh /run.sh
RUN chmod a+x /run.sh

ENTRYPOINT ["/run.sh"]
CMD []
