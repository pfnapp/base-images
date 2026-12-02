ARG TAG=3.8.54
FROM docker.io/diegosouzapw/omniroute:${TAG}

USER root

RUN apt-get update && \
    apt-get upgrade -y --no-install-recommends && \
    apt-get autoremove -y && \
    rm -rf /var/lib/apt/lists/* && \
    if find /app/node_modules -type d -path '*/node_modules/ws' -print -quit 2>/dev/null | grep -q .; then \
      cd /tmp && npm pack ws@8.23.0 && \
      tar -xzf ws-8.23.0.tgz && \
      find /app/node_modules -type d -path '*/node_modules/ws' -prune -exec sh -c 'rm -rf "$1"/* "$1"/.[!.]* "$1"/..?*; cp -a /tmp/package/. "$1"/' _ {} \; && \
      rm -rf /tmp/ws-8.23.0.tgz /tmp/package; \
    fi && \
    rm -rf /usr/local/lib/node_modules/npm \
           /usr/local/bin/npm \
           /usr/local/bin/npx \
           /root/.npm \
           /root/.cache

USER node
