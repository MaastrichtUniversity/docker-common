ARG ENV_TAG_PROXY=1.11.8-alpine
FROM nginxproxy/nginx-proxy:${ENV_TAG_PROXY}

# Pick up Alpine security fixes released after the upstream image was built.
RUN apk upgrade --no-cache
