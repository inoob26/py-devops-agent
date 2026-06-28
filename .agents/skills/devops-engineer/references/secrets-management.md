# Secrets Management

Never commit plaintext secrets. Store them in a secret manager and inject at deploy/runtime. Rotate regularly and scope access with least privilege.

## Approach Comparison

| Tool | Best for | Secrets in git? |
|------|----------|-----------------|
| HashiCorp Vault | Dynamic secrets, central policy, leases | No |
| External Secrets Operator | Syncing cloud secret stores into K8s | No (refs only) |
| SOPS + age/KMS | GitOps-friendly encrypted files | Yes (encrypted) |
| Sealed Secrets | Simple K8s-native encrypt-to-cluster | Yes (sealed) |
| Cloud (AWS SM / GCP SM / Azure KV) | Native cloud workloads | No |

## HashiCorp Vault

```bash
# Write and read a static secret
vault kv put secret/app/db url="postgres://..." password="..."
vault kv get -field=password secret/app/db

# Dynamic, short-lived DB credentials (auto-expire)
vault read database/creds/app-role
```

Vault Agent / CSI sidecar injects secrets into pods without app changes:

```yaml
metadata:
  annotations:
    vault.hashicorp.com/agent-inject: "true"
    vault.hashicorp.com/role: "app"
    vault.hashicorp.com/agent-inject-secret-db: "secret/data/app/db"
```

## External Secrets Operator (K8s)

Keeps the source of truth in a cloud store; only references live in git.

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-secrets
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: SecretStore
  target:
    name: app-secrets
  data:
    - secretKey: database-url
      remoteRef:
        key: prod/app/database-url
```

## SOPS (GitOps-friendly encryption)

```bash
# Encrypt with age key; the file stays in git, values are ciphertext
sops --encrypt --age $AGE_PUBLIC_KEY secrets.yaml > secrets.enc.yaml
sops --decrypt secrets.enc.yaml | kubectl apply -f -
```

`.sops.yaml` pins which keys encrypt which paths:

```yaml
creation_rules:
  - path_regex: .*\.enc\.yaml$
    encrypted_regex: ^(data|stringData)$
    age: age1xxxxxxxx
```

## CI/CD Secrets

- Use OIDC federation (GitHub Actions → AWS/GCP) instead of long-lived keys.
- Mask secrets in logs; never `echo` them.
- Scope tokens to the minimum repo/environment.

```yaml
# GitHub Actions: keyless AWS auth via OIDC
permissions:
  id-token: write
  contents: read
steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789012:role/ci-deploy
      aws-region: us-east-1
```

## Rules

- Rotate on a schedule and immediately after any suspected exposure.
- Prefer dynamic/short-lived secrets over static ones.
- Pre-commit scanning (gitleaks, trufflehog) blocks accidental commits.
- Audit access; encrypt at rest and in transit.
- Different secrets per environment — never share prod creds with staging.
