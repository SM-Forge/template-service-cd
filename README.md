# SERVICE-cd (deployment template)

Created from `SM-Forge/template-service-cd`. Holds what runs where; ArgoCD deploys
`values/common.yaml` + `values/<env>.yaml` with `oci://ghcr.io/sm-forge/charts/app`.

- `values/common.yaml`: set by add-a-service (image repository, port, probes, resources…).
- `values/staging.yaml` / `values/prod.yaml`: `image.digest` is written **only** by
  `promote.yml`, committed by the `sm-forge-automation` App. Do not edit digests by hand.
- Release a new version: tag `vX.Y.Z` in the service repo → staging automatically.
- To prod: Actions → **promote** → `environment: prod` → approve. Prod gets staging's digest.
- Roll back: revert the promote commit (ArgoCD syncs it), see release-flow.md.

Repo settings made by add-a-service: Environments `staging` (no rules) and `prod`
(required reviewer), `main` ruleset with the App allowed to bypass.
