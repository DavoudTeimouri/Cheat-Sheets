# Others Terraform Troubleshooting

## 1. Provider / state issues

```bash
terraform init
terraform validate
terraform plan
terraform state list
terraform state show <addr>
```
- Provider install fails: offline/airgap — use `terraform init -plugin-dir`, mirror registry
- State locked: `terraform force-unlock <LOCK-ID>` after confirming no other run
- Drift: `terraform plan -refresh-only`, import drifted resources or update config
- Timeout on create: provider API slow — increase `timeouts` in resource or retry

---
## Terraform deep dive

```bash
terraform init
terraform validate
terraform plan
terraform state list
terraform state show <addr>
```
- Provider install fails → offline/airgap; use `terraform init -plugin-dir`, mirror registry
- State locked → `terraform force-unlock <LOCK-ID>` after confirming no other run
- Drift → `terraform plan -refresh-only`; import drifted resources or update config
- Timeout on create → provider API slow; increase `timeouts` in resource or retry

## Quick self-check

```bash
#!/bin/bash
set -u
echo "== version =="; terraform version 2>/dev/null | head -2 || true
echo "== validate =="; terraform validate 2>&1 | tail -3 || true
echo OK
```

## Safety

- `terraform force-unlock` while another run is active can corrupt state; confirm no other run first.

---

<ponytail: Scope ceiling — Terraform provider/state only; add Terraform Cloud/Enterprise, providers beyond AWS/Azure/GCP when those are used.</ponytail>