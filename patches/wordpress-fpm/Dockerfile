FROM docker.io/library/wordpress:7.2.0-php8.3-fpm-alpine

RUN apk update && \
    apk upgrade --no-cache && \
    apk add --no-cache --upgrade libxml2 && \
    rm -rf /var/cache/apk/*
