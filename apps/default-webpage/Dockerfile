FROM ghcr.io/heathcliff26/simple-fileserver:v1.4.1@sha256:7410904d737f30aef3515d3af7b6ca326f361806a615308503d1a4da5edc566e

LABEL   org.opencontainers.image.authors="heathcliff@heathcliff.eu" \
        org.opencontainers.image.description="Placeholder webpage served with simple-fileserver" \
        org.opencontainers.image.source="https://github.com/heathcliff26/containers/tree/main/apps/default-webpage" \
        org.opencontainers.image.licenses="Apache-2.0" \
        org.opencontainers.image.title="default-webpage"

ENV SFILESERVER_NO_INDEX="true"

COPY --chown=65534:65534 --chmod=644 index.html /webroot/
COPY --chown=65534:65534 --chmod=644 kundenumfrage /webroot/kundenumfrage
