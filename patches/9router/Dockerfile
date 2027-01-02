ARG TAG=0.6.13

FROM docker.io/decolua/9router:${TAG}

# OS layer: pull patched Alpine packages (busybox, busybox-binsh, ssl_client)
RUN apk update && \
    apk upgrade --no-cache && \
    rm -rf /var/cache/apk/*

# Application layer: replace every installed node-forge copy with the patched 1.5.0 release
RUN set -eux; \
    TARGETS="$(find / -xdev -type d -name node-forge -path '*/node_modules/node-forge' 2>/dev/null || true)"; \
    mkdir -p /tmp/nf; \
    cd /tmp/nf; \
    npm pack node-forge@1.5.0 --silent; \
    tar -xzf node-forge-1.5.0.tgz; \
    if [ -z "$TARGETS" ]; then \
        echo "ERROR: no node-forge installation found to upgrade"; \
        exit 1; \
    fi; \
    for d in $TARGETS; do \
        echo "Upgrading node-forge at $d"; \
        rm -rf "$d"; \
        mkdir -p "$d"; \
        cp -a /tmp/nf/package/. "$d"/; \
    done; \
    rm -rf /tmp/nf

# Strip unused package managers and caches to reduce attack surface
RUN rm -rf /usr/local/lib/node_modules/npm \
           /usr/local/bin/npm \
           /usr/local/bin/npx \
           /root/.npm \
           /root/.cache
