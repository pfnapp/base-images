ARG TAG=2.5.14
FROM docker.io/louislam/uptime-kuma:${TAG} AS upstream

FROM golang:1.27-alpine AS healthcheck-builder
WORKDIR /src
COPY --from=upstream /app/extra/healthcheck.go .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o healthcheck healthcheck.go

FROM upstream
COPY --from=healthcheck-builder /src/healthcheck /app/extra/healthcheck
RUN apt-get update && \
    apt-get dist-upgrade -y --no-install-recommends && \
    apt-get purge -y --auto-remove gawk libcups2 libcryptsetup12 && \
    apt-get install -y --no-install-recommends --only-upgrade cloudflared && \
    rm -rf /var/lib/apt/lists/* && \
    cd /app && \
    node -e 'const fs=require("fs"); const pkg=JSON.parse(fs.readFileSync("package.json")); \
      pkg.dependencies = { ...pkg.dependencies, \
        "@azure/msal-node":"^7.1.0", \
        "@grpc/grpc-js":"^1.14.5", \
        "axios":"^1.20.0", \
        "domutils":"^4.1.0", \
        "mongodb":"^7.8.0", \
        "parse5":"^8.1.1", \
        "tar":"^8.0.0", \
        "jsonata":"^2.2.1", \
        "protobufjs":"^7.5.5", \
        "ws":"^8.21.0", \
        "mysql2":"^3.22.0", \
        "liquidjs":"^10.27.2", \
        "nodemailer":"^10.0.6" }; \
      pkg.overrides = { ...pkg.overrides, \
        "@azure/msal-node":"^7.1.0", \
        "@grpc/grpc-js":"^1.14.5", \
        "axios":"^1.20.0", \
        "body-parser":"^1.20.9", \
        "cross-spawn":"^7.1.0", \
        "domutils":"^4.1.0", \
        "engine.io":"^6.6.12", \
        "follow-redirects":"^1.16.2", \
        "glob":"^10.5.0", \
        "jsonata":"^2.2.1", \
        "lodash":"^4.18.0", \
        "minimatch":"^9.0.6", \
        "mongodb":"^7.8.0", \
        "parse5":"^8.1.1", \
        "tar":"^8.0.0", \
        "undici":"^6.29.1" }; \
      fs.writeFileSync("package.json", JSON.stringify(pkg, null, 2))' && \
    npm install --omit=dev --no-audit --no-fund && \
    npm prune --omit=dev --no-audit --no-fund && \
    find /app/node_modules -type d -path '*/node_modules/tar' -prune -exec rm -rf {} + && \
    rm -rf /app/node_modules/cacache \
           /app/node_modules/@mapbox/node-pre-gyp \
           /app/node_modules/node-gyp \
           /app/node_modules/@louislam/sqlite3/node_modules/tar \
           /usr/local/lib/node_modules/npm \
           /usr/local/bin/npm \
           /usr/local/bin/npx \
           /root/.npm
