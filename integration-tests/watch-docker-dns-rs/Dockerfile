FROM alpine:3.25.1@sha256:d9cf96350ec9866cddd85dd2e5aabdde338cd3171de5cac73f2d3f02f3eb21e6

RUN apk add --no-cache bash bind-tools docker-cli

WORKDIR /app
COPY . .

ENTRYPOINT ["/app/entrypoint.sh"]
