# National Social Registry (NSR)

An installable **National Social Registry** built as a thin extension of the
OpenG2P [registry platform](https://github.com/OpenG2P/registry-platform). Under
the inverted build model the platform publishes the runnable base images and the
`openg2p-registry` Helm chart; this repo adds **only** the NSR domain on top.

## What this repo owns

| Path | Purpose |
|---|---|
| `nsr-extension/` | The NSR domain package — Individual and Household registers and their sub-registers, schemas, services, seed metadata (registers, AWE policy, DCI templates) |
| `docker/` | Thin Dockerfiles (`FROM openg2p/openg2p-registry-*` + `pip install nsr-extension`) selected at runtime by `REGISTRY_EXTENSION_MODULE` (Option C), plus NSR's sample seed JSON |
| `helm/openg2p-nsr/` | A thin wrapper chart: pins `openg2p-registry` as a dependency and supplies the NSR values overlay, plus NSR's analytics (bulk sample, reporting views, the dashboard bundle the platform imports) |
| `test/` | Repo checks: the pin lockstep and the enum values the sample generator and views use |

The `openg2p-registry` base image tag (`RP_VERSION` in each Dockerfile) and the
chart dependency version in `helm/openg2p-nsr/Chart.yaml` are **hardcoded and
pinned together**. The NSR images and the wrapper chart are versioned in lockstep
by CI (one version per commit).

To see which version it would pick, run `./scripts/bump-rp-version.sh -n` (dry-run,
writes nothing); `-h` prints help. To apply, run `./scripts/bump-rp-version.sh`
(latest published version) or `./scripts/bump-rp-version.sh <version>` — it updates
the Dockerfiles and the chart dependency together, so they can never drift. A CI
check (`test/test_rp_pin_lockstep.py`) fails the build if they ever do.

## Deploy

```bash
helm repo add openg2p https://openg2p.github.io/openg2p-helm
helm dependency build ./helm/openg2p-nsr
helm install nsr ./helm/openg2p-nsr \
  --set global.registryHostname=nsr.example.org
```

The platform's sanity smoke checks run after every install and upgrade
(`registry.sanity.enabled`).

See the deployment & extension docs at [docs.openg2p.org](https://docs.openg2p.org).
