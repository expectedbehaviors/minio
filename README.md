# MinIO Helm Chart

Baseline Helm chart for [MinIO](https://min.io) object storage. Wraps the [official min.io chart](https://github.com/minio/charts) with optional [OnePasswordItem-helm](https://github.com/expectedbehaviors/OnePasswordItem-helm) secrets sync.

## Subcharts

| Subchart | Source | Values prefix | Description |
|----------|--------|---------------|-------------|
| **minio** | [min.io charts](https://charts.min.io) | `minio.*` | Distributed MinIO cluster, ingress, users, persistence. |
| **onepassworditem** | [OnePasswordItem-helm](https://github.com/expectedbehaviors/OnePasswordItem-helm) | `onepassworditem.*` | Optional secrets sync into the release namespace. |

## Configuration

Override ingress hosts, `clusterDomain`, persistence, user credentials (`existingSecret`), and `onepassworditem.items` for your environment.

## Install

```bash
helm dependency update .
helm template release . -f values.yaml
```

## Support this project

I build tools to get the best homelab experience I can from what's available and to grow as a programmer along the way. If you'd like to contribute, donations go toward homelab operating costs and subscriptions that keep this tooling maintained. Optional and appreciated.

[![Donate with PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/donate/?business=9RHVW92WMWQNL&no_recurring=0&item_name=Optional+donations+help+support+Expected+Behaviors%E2%80%99+open+source+work.+Thank+you.&currency_code=USD)
