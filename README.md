# sw-worker

Stateless reverse-WebSocket execution worker with containerized `light` and `browser` images built for GitHub Actions and Docker hosts.

## Secrets Required
- `WORKER_HUB_URL`: Reverse-WS hub endpoint (`wss://.../ws`)
- `WORKER_SECRET`: Shared HMAC-SHA256 key used to authenticate `(runner, nonce)` dispatches

## Workflows
- `.github/workflows/build.yml`: Builds and publishes `ghcr.io/<owner>/<repo>:light` and `:browser`
- `.github/workflows/worker.yml`: Dispatched on demand by the hub with non-sensitive routing inputs (`pool`, `runner`, `nonce`, timing limits)
