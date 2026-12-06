ARG TAG=2026.12.3
FROM openclaw/openclaw:${TAG}

USER root
RUN set -eu; \
    apt-get update; \
    apt-mark manual ca-certificates 2>/dev/null || true; \
    apt-get dist-upgrade -y --no-install-recommends; \
    apt-get purge -y --auto-remove git git-man; \
    for spec in "cross-spawn@7.1.1" "dompurify@3.5.0" "tar@8.0.0"; do \
      package="${spec%@*}"; \
      version="${spec##*@}"; \
      staging="$(mktemp -d)"; \
      npm pack "${spec}" --pack-destination "${staging}"; \
      archive="$(find "${staging}" -maxdepth 1 -name '*.tgz' -print -quit)"; \
      tar -xzf "${archive}" -C "${staging}"; \
      find /app/node_modules/.pnpm -type d -path "*/node_modules/${package}" -prune -print | while IFS= read -r dir; do \
        installed="$(node -p "try { require('${dir}/package.json').version } catch (_) { '' }")"; \
        case "${package}:${installed}" in \
          cross-spawn:7.*|dompurify:3.*|tar:7.*) \
            rm -rf "${dir:?}"/*; \
            cp -a "${staging}/package/." "${dir}/"; \
            ;; \
        esac; \
      done; \
      rm -rf "${staging}"; \
    done; \
    apt-get autoremove -y; \
    rm -rf /var/lib/apt/lists/*; \
    chown -R node:node /app/node_modules 2>/dev/null || true; \
    rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx /root/.npm

USER node

# Env-driven ingress config (OPENCLAW_TRUSTED_PROXIES / OPENCLAW_ALLOWED_ORIGINS)
# so Kubernetes templates can omit `command`/`args` entirely.
COPY --chmod=755 pfnapp-entrypoint.sh /usr/local/bin/pfnapp-entrypoint.sh
ENTRYPOINT ["tini", "-s", "--", "/usr/local/bin/pfnapp-entrypoint.sh"]
CMD ["node", "openclaw.mjs", "gateway", "--allow-unconfigured", "--bind", "lan"]
