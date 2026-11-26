# Demo script: decK from the command line

Show the decK commands one after the other (below), then show the pipeline files in `.github/workflows/` and explain that
they run exactly these commands automatically. Nothing else is needed.

Setup (once per terminal):

```bash
export DECK_KONNECT_ADDR=https://eu.api.konghq.com
export DECK_KONNECT_CONTROL_PLANE_NAME=GVB_CP
export DECK_KONNECT_TOKEN=<system account token>          # never put it in a file
export DECK_KEY_ECOMMERCE_APP=<api key>  DECK_KEY_FINANCE_APP=<api key>   # keys of the example consumers
WS=payments; ENVIRONMENT=npe; mkdir -p .work
```

The demo has two workspaces (`payments`, `finance`), each with one API, one route, and one plugin of each type:
`cors` (workspace-wide), `key-auth`, `acl`, `request-size-limiting`. `default` is the workspace every control plane already has.

## Part 1: build the decK file (offline, no Konnect needed)

| # | Command | What it does |
|---|---|---|
| 1 | `deck file lint -s specs/$WS/payments-ecommerce-v1.yaml lint/openapi-ruleset.yaml` | Checks the OpenAPI spec against our rules (description, operationId, name) |
| 2 | `deck file openapi2kong -s specs/$WS/payments-ecommerce-v1.yaml --no-id --select-tag domain-$WS -o $ENVIRONMENT/$WS/routes_service/payments-ecommerce-v1.yaml` | **Converts the OpenAPI spec into a Kong service and route.** Show the spec and the result side by side |
| 3 | `deck file merge $ENVIRONMENT/$WS/routes_service/*.yaml $ENVIRONMENT/$WS/global_plugins/*.yaml $ENVIRONMENT/$WS/consumers/*.yaml -o .work/state.yaml` | Puts services, the workspace-wide cors plugin and the consumer into one file |
| 4 | `for f in $ENVIRONMENT/global_settings/*.yaml $ENVIRONMENT/$WS/plugins/*.yaml $ENVIRONMENT/$WS/auth/*.yaml; do deck file add-plugins -s .work/state.yaml -o .work/state.yaml $f; done` | Adds the plugins to the service: size limit (every API), acl, key-auth |
| 5 | `deck file patch -s .work/state.yaml -o .work/state.yaml $ENVIRONMENT/$WS/patches/*.yaml` | Applies the environment settings: backend host, timeouts, retries, HTTPS, `OPTIONS` for CORS |
| 6 | `deck file add-tags apiops domain-$WS env-$ENVIRONMENT -s .work/state.yaml -o .work/state.yaml --selector '$.services[*]' --selector '$..routes[*]' --selector '$..plugins[*]' --selector '$.plugins[*]' --selector '$.consumers[*]'` then `deck file list-tags -s .work/state.yaml` | Tags everything, so later commands only touch what this repo owns |
| 7 | `deck file lint -s .work/state.yaml lint/kong-ruleset.yaml` and `deck file validate .work/state.yaml` | Our rules on the result (HTTPS, tags, no Lua), then the schema check |

The result is **`state/npe/<workspace>.kong.yaml`**: the decK state file that is stored in Git and deployed. The consumer key in it is only a
placeholder (`${{ env "DECK_KEY_ECOMMERCE_APP" }}`): decK fills it in from the environment when it runs.

## Part 2: deploy to Konnect

| # | Command | What it does |
|---|---|---|
| 8 | `deck gateway ping` | Is the token valid and the control plane reachable? |
| 9 | `deck gateway diff --workspace $WS --select-tag domain-$WS state/$ENVIRONMENT/$WS.kong.yaml` | **Shows what would be created, changed or deleted. Changes nothing.** |
| 10 | `deck gateway sync --workspace $WS --select-tag domain-$WS state/$ENVIRONMENT/$WS.kong.yaml` | **Applies it. Creates the workspace if it does not exist.** Look at Konnect now |
| 11 | `deck gateway diff ...` again | Must show 0 changes: Konnect now equals Git |
| 12 | `deck gateway dump --workspace $WS --select-tag domain-$WS --skip-consumers -o .work/backup.yaml` | Exports what is in Konnect: the backup before a change, or an audit copy |
| 13 | `deck gateway validate --workspace $WS state/$ENVIRONMENT/$WS.kong.yaml` | Konnect validates the file itself (fails before the workspace exists: run it after the first sync) |

Then call the API in **Insomnia** (`insomnia/gvb-apiops-demo.json`): key header, no key, wrong header, CORS pre-flight.

## Part 3: change, drift, rollback

1. **Change:** edit `allowed_payload_size: 10` to `5` in `npe/global_settings/default-plugins.yaml`, repeat steps 3 to 7, run step 9: the diff shows one update per service. Run step 10.
2. **Drift:** change a plugin by hand in Konnect, run step 9: the diff shows the difference (the pipeline's drift check does this daily).
3. **Rollback:** run step 10 with the earlier state file: `git show <commit>:state/npe/payments.kong.yaml > .work/old.yaml` then
   `deck gateway sync --workspace $WS --select-tag domain-$WS .work/old.yaml`.
4. **Clean up:** `deck gateway reset --workspace $WS --select-tag domain-$WS` removes what this repo created (not needed at a customer).

## Showing the pipeline

Open `.github/workflows/` (hidden folder: `Cmd+Shift+.` in Finder): `build.yaml` = Part 1 plus `ping`, `validate`, `diff`, then a pull request;
`deploy.yaml` = backup, `sync`, rollback, second `diff` after the merge; `rollback.yaml` and `drift.yaml` = the rollback and drift ideas above.
