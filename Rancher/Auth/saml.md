# Rancher Auth Troubleshooting

## 1. Local admin / login

- Local admin password lost: `docker exec <rancher> reset-password` or re-create local auth
- API key expired: generate new token in user profile, update scripts/terraform

## 2. SAML / AD / LDAP login fails

- Group mapping wrong
- Service account lacks `users` read permission
- Cert expired for LDAPS

---
## Auth deep dive

- Local admin password lost → `docker exec <rancher> reset-password` or re-create local auth
- API key expired → generate new token in user profile, update scripts/terraform
- SAML/AD/LDAP login fails → group mapping wrong, service account lacks `users` read, cert expired for LDAPS

## Quick self-check

```bash
#!/bin/bash
set -u
echo "== rancher =="; docker ps | grep rancher/rancher || true
echo "== api =="; curl -sk -o /dev/null -w '%{http_code}\n' https://localhost/ping 2>/dev/null || true
echo OK
```

## Safety

- Changing SAML/OIDC config can lock out all admins; keep a local admin account as fallback.

---

<ponytail: Scope ceiling — local auth + SAML/AD/LDAP login; add OIDC, GitHub OAuth, and freeIPA when those identity providers are used.</ponytail>