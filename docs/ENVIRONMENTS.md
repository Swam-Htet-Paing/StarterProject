| Setting                    | Development (Compose)           | Staging                                                                                                            | Production (Session 10)   | Source                                 |
| -------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------- | -------------------------------------- |
| `ASPNETCORE_ENVIRONMENT` | Development                     | Staging                                                                                                            | Production                | environment **variable**         |
| Host port                  | 8080                            | 8081 (`API_PORT`)                                                                                                | 8082                      | environment **variable**         |
| Database password          | `.env` (git-ignored)          | `MSSQL_SA_PASSWORD`                                                                                              | `MSSQL_SA_PASSWORD`     | environment **secret**           |
| Database                   | Compose volume `devopslab_…` | volume `devopslab-staging_mssql-data`                                                                            | its own volume            | —                                     |
| Image                      | built locally                   | `ghcr.io/swam-htet-paing/starterproject@sha256:bb94b0481b40846b9a02662d5621d677acc428c856527a37afac12de2b4def40` | **the same digest** | `publish` job output                 |
| Public port (proxy) | API: `8080` | `8081` | `8082` | `API_PORT` environment variable |
| Blue API port              | —                              | `8181`                                                                                                           | `8182`                  | `API_PORT + 100`, bound to localhost |
| Green API port             | —                              | `8281`                                                                                                           | `8282`                  | `API_PORT + 200`, bound to localhost |

## How a change reaches Staging

1. A pull request is merged to `main`
2. `build-and-test`, `sast`, `supply-chain` — any red one ends it here
3. `publish` pushes the scanned image and outputs its **digest**
4. `deploy-staging` (self-hosted runner, environment `staging`):
   verify provenance → `scripts/deploy.sh staging <image>@<digest>` → smoke test
5. Smoke test red → the job fails → nothing is promoted further

Staging host: <machine></machine>, runner `<team>-staging-host`, label `devopslab-host`.
To see what is running: `docker ps`, or the latest *Staging deployment* run summary.
