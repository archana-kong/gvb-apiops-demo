# GVB APIOps demo: OpenAPI + decK + GitHub Actions

A small demo of APIOps with **decK** for a fresh API list: an OpenAPI spec is converted to a Kong configuration, built into one decK state
file, checked, and deployed to the Konnect control plane **`GVB_CP`** (EU). **`DEMO.md` is the step-by-step demo script.**

## What is in it

* Two workspaces, **payments** and **finance**, each with **one API, one route** and one plugin of each type:
  `cors` (workspace-wide), `key-auth`, `acl`, `request-size-limiting`.
* `payments-ecommerce-v1` accepts the key in `user_key` or `X-API-Key`; `finance-paymentverification-v1` only in `X-API-Key`.
* The backend is `httpbin.org`, which echoes the request. No customer hostnames are in this public repo.

```
specs/<workspace>/<api>.yaml        the OpenAPI spec: the source for deck file openapi2kong
npe/                                non-production = control plane GVB_CP
    global_settings/                plugins added to EVERY API of the environment (request size limit)
    <workspace>/global_plugins/     workspace-wide plugins (cors)
    <workspace>/routes_service/     service + route generated from the spec by openapi2kong
    <workspace>/plugins/            per-API plugin (acl)
    <workspace>/auth/               per-API authentication (key-auth)
    <workspace>/consumers/          the example consumer; its key comes from the environment, never from Git
    <workspace>/patches/            environment settings: backend host, timeouts, retries, HTTPS, OPTIONS for CORS
prd/                                same shape for production (empty)
state/npe/<workspace>.kong.yaml     the decK state file that is deployed, stored in Git
lint/                               rulesets for the spec and for the generated state
insomnia/gvb-apiops-demo.json       import into Insomnia to test the APIs
.github/workflows/                  build.yaml, deploy.yaml, rollback.yaml, drift.yaml   (hidden folder: Cmd+Shift+. in Finder)
```

`global_settings` is used while the state file is built (`deck file add-plugins`); deployment sends only the finished state file.

## Pipeline (GitHub Actions)

Build creates the state file and opens a pull request with the diff; merging it deploys (backup, sync, automatic rollback if the sync fails,
second diff, state kept as artifact). `rollback.yaml` redeploys an earlier state file; `drift.yaml` runs `deck gateway diff` daily.
The pipeline runs the same commands as `DEMO.md`.

## Setup for the pipeline

1. Allow Actions to create pull requests (Settings > Actions > General).
2. GitHub environment `npe` with the secret `KONNECT_SYSTEM_ACCESS_TOKEN` (Konnect system account token, **Control Plane Admin** on `GVB_CP`).
3. Consumer keys: the secret `CONSUMER_KEYS_JSON` = `{"ecommerce-app":"<key>","finance-app":"<key>"}` (masked in the logs).
   Later, HashiCorp Vault instead: set the variable `VAULT_ADDR` plus `VAULT_ROLE` or the secret `VAULT_TOKEN`; keys at
   `secret/gvb/npe/<workspace>/consumers`, field `ecommerce-app` / `finance-app`.
4. Optional variables: `KONNECT_CP_NPE` (default `GVB_CP`), `KONNECT_ADDR` (default `https://eu.api.konghq.com`).

## Notes

* Workspaces are created by `deck gateway sync --workspace <name>`; `deck gateway validate` only works after that. `default` exists in every control plane.
* Consumers belong to one workspace: the payments key does not work in the finance workspace.
* Tested locally against `GVB_CP` with a Kong 3.15.0.9 data plane: build, validate, diff, sync, second diff, calls. The GitHub workflows have not run yet.
