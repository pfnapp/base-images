ARG TAG=2026.12.18
FROM openclaw/openclaw:${TAG}

USER root

RUN set -eux; \
    apt-get update; \
    apt-mark manual ca-certificates 2>/dev/null || true; \
    apt-get dist-upgrade -y --no-install-recommends; \
    apt-get install -y --only-upgrade --no-install-recommends dpkg libc6 libc-bin libexpat1 libgssapi-krb5-2 2>/dev/null || true; \
    apt-get purge -y --auto-remove git git-man; \
    apt-get autoremove -y; \
    rm -rf /var/lib/apt/lists/*

# Replace only installed vulnerable package copies; retain the upstream dependency layout.
RUN set -eux; \
    for dir in $(find /app/node_modules/.pnpm -type d -path '*/node_modules/dompurify' -prune); do \
      if grep -q '"version": "3\.4\.17"' "$dir/package.json" 2>/dev/null; then \
        mkdir -p /tmp/dompurify; \
        npm pack dompurify@3.5.0 --pack-destination /tmp/dompurify; \
        tar -xzf /tmp/dompurify/dompurify-*.tgz -C /tmp/dompurify; \
        rm -rf "$dir"/*; \
        cp -r /tmp/dompurify/package/* "$dir"/; \
        rm -rf /tmp/dompurify; \
      fi; \
    done; \
    for dir in $(find /app/node_modules/.pnpm -type d -path '*/node_modules/tar' -prune); do \
      if grep -q '"version": "7\.5\.22"' "$dir/package.json" 2>/dev/null; then \
        mkdir -p /tmp/tar; \
        npm pack tar@8.0.0 --pack-destination /tmp/tar; \
        tar -xzf /tmp/tar/tar-*.tgz -C /tmp/tar; \
        rm -rf "$dir"/*; \
        cp -r /tmp/tar/package/* "$dir"/; \
        rm -rf /tmp/tar; \
      fi; \
    done; \
    for dir in $(find /app/node_modules/.pnpm -type d -path '*/node_modules/undici' -prune); do \
      if grep -q '"version": "6\.29\.0"' "$dir/package.json" 2>/dev/null; then \
        mkdir -p /tmp/undici6; \
        npm pack undici@6.29.1 --pack-destination /tmp/undici6; \
        tar -xzf /tmp/undici6/undici-*.tgz -C /tmp/undici6; \
        rm -rf "$dir"/*; \
        cp -r /tmp/undici6/package/* "$dir"/; \
        rm -rf /tmp/undici6; \
      fi; \
    done; \
    for dir in /app/node_modules/.pnpm/joi@18.2.*/node_modules/joi; do \
      if [ -d "$dir" ]; then \
        mkdir -p /tmp/joi; \
        npm pack joi@18.3.1 --pack-destination /tmp/joi; \
        tar -xzf /tmp/joi/joi-*.tgz -C /tmp/joi; \
        rm -rf "$dir"/*; \
        cp -r /tmp/joi/package/* "$dir"/; \
        rm -rf /tmp/joi; \
      fi; \
    done; \
    for dir in /app/node_modules/.pnpm/undici@8.11.*/node_modules/undici; do \
      if [ -d "$dir" ]; then \
        mkdir -p /tmp/undici; \
        npm pack undici@8.12.3 --pack-destination /tmp/undici; \
        tar -xzf /tmp/undici/undici-*.tgz -C /tmp/undici; \
        rm -rf "$dir"/*; \
        cp -r /tmp/undici/package/* "$dir"/; \
        rm -rf /tmp/undici; \
      fi; \
    done; \
    for dir in $(find /app/node_modules/.pnpm -type d -path '*/node_modules/domutils' -prune); do \
      if grep -qE '"version": "(3\.2\.2|4\.0\.2)"' "$dir/package.json" 2>/dev/null; then \
        mkdir -p /tmp/domutils; \
        npm pack domutils@4.1.0 --pack-destination /tmp/domutils; \
        tar -xzf /tmp/domutils/domutils-*.tgz -C /tmp/domutils; \
        rm -rf "$dir"/*; \
        cp -r /tmp/domutils/package/* "$dir"/; \
        rm -rf /tmp/domutils; \
      fi; \
    done; \
    for dir in $(find /app/node_modules/.pnpm -type d -path '*/node_modules/parse5' -prune); do \
      if grep -q '"version": "8\.0\.1"' "$dir/package.json" 2>/dev/null; then \
        mkdir -p /tmp/parse5; \
        npm pack parse5@8.1.1 --pack-destination /tmp/parse5; \
        tar -xzf /tmp/parse5/parse5-*.tgz -C /tmp/parse5; \
        rm -rf "$dir"/*; \
        cp -r /tmp/parse5/package/* "$dir"/; \
        rm -rf /tmp/parse5; \
      fi; \
    done; \
    chown -R node:node /app/node_modules 2>/dev/null || true; \
    rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx /root/.npm

USER node

# Env-driven ingress config (OPENCLAW_TRUSTED_PROXIES / OPENCLAW_ALLOWED_ORIGINS).
COPY --chmod=755 pfnapp-entrypoint.sh /usr/local/bin/pfnapp-entrypoint.sh
ENTRYPOINT ["tini", "-s", "--", "/usr/local/bin/pfnapp-entrypoint.sh"]
CMD ["node", "openclaw.mjs", "gateway", "--allow-unconfigured", "--bind", "lan"]
