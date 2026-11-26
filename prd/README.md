# prd (production)

Empty on purpose: the demo uses only the **ACC** inventory (non-production), so only `npe/` has configuration.

To add production, create `prd/global_settings/` and `prd/<workspace>/{global_plugins,routes_service,plugins,auth,consumers,patches}`
from the PRD inventory, create the GitHub environment `prd` (required reviewers, its own `KONNECT_SYSTEM_ACCESS_TOKEN`, variable
`KONNECT_CP_PRD`), and put the keys in Vault under `secret/gvb/prd/<workspace>/consumers`. Then run **Build deck state** with
`environment: prd`. The merged pull request adds `state/prd/<workspace>.kong.yaml`, and **Deploy to Konnect** deploys it behind the approval.
`prd` never falls back to the NPE control plane.
