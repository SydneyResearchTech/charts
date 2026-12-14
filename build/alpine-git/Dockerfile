ARG DOCKER_IMAGE_TAG=2.54.1
ARG ALPINE_GIT_VERSION=2.54.1
FROM alpine/git:${DOCKER_IMAGE_TAG}
RUN \
  apk add --no-cache \
    curl
LABEL org.opencontainers.image.source="https://github.com/SydneyResearchTech/charts"
