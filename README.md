# Betwixt demo

This repository is a demo of [Betwixt](https://github.com/Sturgelose/betwixt). It holds the fleet files and the applications of the lab: one Raspberry Pi with Talos and Argo CD, with a lab stage and a staging stage.

A new version of an application goes to lab first. After it is healthy in lab for 15 minutes, it goes to staging.

| Folder | What it holds |
|---|---|
| `fleet/fleet.yaml` | The parts of the fleet that are the same for all profiles: the attribute schema, the projects, the trust rule, and the pipeline. |
| `fleet/lab.yaml` | The profile `lab` and its cluster, the Raspberry Pi. |
| `fleet/platform-guide.yaml` | The rules of the platform for AI agents that write applications. The MCP tool `platform_guide` returns them. |
| `fleet/staging.yaml` | The profile `staging` and its cluster `pi-staging`. The cluster shares the Raspberry Pi with `pi` and uses the prefix `stg`. |
| `apps/` | One folder for each application. Each folder has a `betwixt.yaml` and its values. |
| `apps/cert-manager/`, `apps/envoy-gateway/` | The add-ons of the project `platform`. They run only in `pi`. The cluster `pi-staging` uses them too. |

The project `platform` is a platform project. Its applications are add-ons, and only an add-on can hold resources for the whole cluster, for example CRDs. Envoy Gateway runs the Gateway `public` in the namespace `envoy-gateway-system`. Its Envoy Service is `envoy-public`, and the Cloudflare tunnel sends traffic to it. A public host name is `<application>-<stage>.sturgelose.com`. An application builds it from the attributes `stage` and `domain`.

The workflow `lab` applies the fleet files and pushes each application from `main`. It authenticates with the OIDC token of GitHub Actions, so it needs no secret. The workflow `preview` pushes each application in preview mode for each pull request. The fleet gets no preview yet, see [Sturgelose/betwixt#178](https://github.com/Sturgelose/betwixt/issues/178).

To add an application, add a folder under `apps/` with its `betwixt.yaml`.
