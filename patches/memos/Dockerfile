# syntax=docker/dockerfile:1
# PFNApp hardened image for Memos 26.11.3
# Remediates CVE-2026-140044 in Alpine BusyBox packages.

FROM docker.io/neosmemo/memos:26.11.3
USER root
RUN apk update && \
    apk upgrade --no-cache && \
    rm -rf /var/cache/apk/*
USER root
