
| Setting                    | Development (Compose)           | Staging                                                                                                             | Production (Session 10)   | Source                         |
| -------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------- | ------------------------------ |
| `ASPNETCORE_ENVIRONMENT` | Development                     | Staging                                                                                                             | Production                | environment **variable** |
| Host port                  | 8080                            | 8081 (`API_PORT`)                                                                                                 | 8082                      | environment **variable** |
| Database password          | `.env` (git-ignored)          | `MSSQL_SA_PASSWORD`                                                                                               | `MSSQL_SA_PASSWORD`     | environment **secret**   |
| Database                   | Compose volume `devopslab_…` | volume `devopslab-staging_mssql-data`                                                                             | its own volume            | —                             |
| Image                      | built locally                   | `ghcr.io/swam-htet-paing/starterproject@sha256:fb5c87e431e7861a6631c3243911a5a7cfdcdd2e4425e3a986af529be6cba1f6`  | **the same digest** | `publish` job output         |

## How a change reaches Staging

1. A pull request is merged to `main`
2. `build-and-test`, `sast`, `supply-chain` — any red one ends it here
3. `publish` pushes the scanned image and outputs its **digest**
4. `deploy-staging` (self-hosted runner, environment `staging`):
   verify provenance → `scripts/deploy.sh staging <image>@<digest>` → smoke test
5. Smoke test red → the job fails → nothing is promoted further

Staging host: <machine></machine>, runner `<team>-staging-host`, label `devopslab-host`.
To see what is running: `docker ps`, or the latest *Staging deployment* run summary.
