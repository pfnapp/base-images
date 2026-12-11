# syntax=docker/dockerfile:1
# PFNApp hardened image for File Browser
#
# Rebuild the upstream application with patched Go dependencies, then overlay
# the resulting binary on the unchanged upstream runtime image.
ARG GO_VERSION=1.27

# --- Stage 1: pinned upstream source (v2.63.23 = release e8a388f8) -----------
FROM alpine:3.24 AS source
ARG FILEBROWSER_VERSION=2.63.23
RUN apk add --no-cache git && \
    git clone -q --depth 1 --branch "v${FILEBROWSER_VERSION}" \
      https://github.com/filebrowser/filebrowser.git /src

# --- Stage 2: frontend (embedded into the Go binary via //go:embed dist/*) ---
FROM node:24-alpine AS frontend
RUN npm install -g pnpm@10.33.4
WORKDIR /src
COPY --from=source /src /src
WORKDIR /src/frontend
RUN pnpm install --frozen-lockfile && pnpm run build

# --- Stage 3: Go build with patched toolchain and dependencies ----------------
FROM golang:${GO_VERSION}-alpine AS builder
RUN apk add --no-cache git ca-certificates
WORKDIR /src
COPY --from=source /src /src
ARG X_CRYPTO_VERSION=v0.58.0
ARG X_IMAGE_VERSION=v0.46.0
ARG X_NET_VERSION=v0.62.0
ARG KLAUSPOST_COMPRESS_VERSION=v1.20.2
RUN go get "golang.org/x/crypto@${X_CRYPTO_VERSION}" \
           "golang.org/x/image@${X_IMAGE_VERSION}" \
           "golang.org/x/net@${X_NET_VERSION}" \
           "github.com/klauspost/compress@${KLAUSPOST_COMPRESS_VERSION}"
COPY --from=frontend /src/frontend/dist ./frontend/dist
ARG FILEBROWSER_VERSION=2.63.23
RUN CGO_ENABLED=0 go build -trimpath \
      -ldflags "-s -w \
        -X github.com/filebrowser/filebrowser/v2/version.Version=${FILEBROWSER_VERSION} \
        -X github.com/filebrowser/filebrowser/v2/version.CommitSHA=$(git log -n 1 --format=%h)" \
      -o /out/filebrowser .

# --- Stage 4: unchanged upstream runtime, patched binary only ----------------
FROM docker.io/filebrowser/filebrowser:v2.63.23
COPY --from=builder /out/filebrowser /bin/filebrowser
