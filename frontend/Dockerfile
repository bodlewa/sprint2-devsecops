FROM node:22-alpine AS build

WORKDIR /app
RUN addgroup -S -g 10001 nodebuilder \
    && adduser -S -D -u 10001 -G nodebuilder nodebuilder \
    && mkdir -p /home/nodebuilder \
    && chown -R nodebuilder:nodebuilder /home/nodebuilder \
    && chown -R nodebuilder:nodebuilder /app
USER nodebuilder:nodebuilder

COPY --chown=nodebuilder:nodebuilder package*.json ./
RUN npm ci

COPY --chown=nodebuilder:nodebuilder . .
RUN npm run build -- --configuration production \
    && index_file="$(find dist -type f -name index.html -print -quit)" \
    && test -n "$index_file" \
    && mkdir -p /app/nginx-html \
    && cp -a "$(dirname "$index_file")"/. /app/nginx-html/

FROM nginxinc/nginx-unprivileged:stable-alpine AS runtime

# Patch OS-level CVEs (brotli, curl, expat, musl, ...) found by Trivy.
USER root
RUN apk upgrade --no-cache \
    && apk del --no-cache nginx-module-geoip nginx-module-image-filter nginx-module-njs nginx-module-xslt \
    && sed -i 's/^nginx=1\.30\.6-r1$/nginx/' /etc/apk/world \
    && apk upgrade --no-cache \
    && addgroup -S -g 10001 webapp \
    && adduser -S -D -H -u 10001 -G webapp webapp \
    && mkdir -p /var/cache/nginx /usr/share/nginx/html \
    && chown -R webapp:webapp /var/cache/nginx /usr/share/nginx/html

COPY --chown=webapp:webapp nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build --chown=webapp:webapp /app/nginx-html/ /usr/share/nginx/html/

USER webapp:webapp
EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=5s --start-period=10s --retries=5 \
    CMD wget -q -O /dev/null http://127.0.0.1:8080/ || exit 1
