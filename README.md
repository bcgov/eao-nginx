# eao-nginx (rproxy)

nginx reverse proxy that is deployed in the dev OpenShift namespace only and is scaled to 0 replicas there, so it serves nothing. It is not part of local development: the frontends proxy from their own dev servers.

## Documentation

See the page `/platform/reverse-proxy-configuration/` on the [docs site](https://docs-prod-fghdb3gjf6cehmdk.a01.azurefd.net/platform/reverse-proxy-configuration/) (IDIR sign-in required) for:
- State per environment
- Dev upstreams
- OpenShift Routes in dev and test

## Quick Reference

| Setting | Value |
|---------|-------|
| Base Image | nginx:1.27-alpine |
| Port | 8080 |

## State

rproxy is deployed in dev only, at 0 replicas. The dev Route `eagle-public` still points at the `rproxy` Service, so `/` on `eagle-dev.apps.silver.devops.gov.bc.ca` returns 503. `/api` on that host is served by eagle-api through its own Route and keeps working. To bring the dev proxy back, set `replicaCount: 1` in `helm/rproxy/values-dev.yaml` and merge to `master`; the dev deploy workflow applies it.

Test has no rproxy Deployment, Service or Route; only the Helm release record and two NetworkPolicies named for it remain. Prod has no rproxy release. `values-test.yaml` and `values-prod.yaml` set `replicaCount: 0`. Public traffic goes to Azure Front Door (`eagle-edge`).

## Operations notes

- Upstream names resolve once, when nginx loads its config. If an upstream IP moves, requests return 502 while the probes stay green. Run `oc rollout restart deploy/rproxy`.
- `connect() to [2603:...]:443 failed (101: Network unreachable)` in the error log is expected. The Front Door AAAA record is unreachable from the cluster, and nginx retries over IPv4.
- `/api/config`, including `SEARCH_API_PATH`, comes from the `Config` document in eagle-api's Mongo, not from chart values. Do not add `searchApiPath` to the values files.
- The chart keeps env vars that older image tags expand. The chart-vs-tags guard in `pr.yaml` fails the PR if a released tag at or above `MIN_TAG` needs a variable the chart does not set.

## Deploy

```bash
# Dev (auto on push to master)
gh workflow run deploy-to-dev.yaml

# Test/Prod (manual with version)
gh workflow run deploy-to-test.yaml -f version=v1.0.0
gh workflow run deploy-to-prod.yaml -f version=v1.0.0
```

## License

See [LICENSE](LICENSE)

