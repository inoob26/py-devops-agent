# Helm Charts

Helm packages Kubernetes manifests into versioned, parameterized, reusable charts.

## Chart Structure

```
mychart/
├── Chart.yaml          # Metadata: name, version, appVersion, dependencies
├── values.yaml         # Default configuration
├── values.schema.json  # Optional: validate values
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl    # Named template helpers
│   └── NOTES.txt       # Post-install message
└── charts/             # Vendored subchart dependencies
```

## Chart.yaml

```yaml
apiVersion: v2
name: myapp
description: My application
type: application
version: 0.1.0        # Chart version (bump on every change)
appVersion: "1.2.3"   # App version shipped
dependencies:
  - name: postgresql
    version: "15.x.x"
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled
```

## Templating

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "myapp.fullname" . }}
  labels: {{- include "myapp.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          resources: {{- toYaml .Values.resources | nindent 12 }}
          {{- with .Values.env }}
          env: {{- toYaml . | nindent 12 }}
          {{- end }}
```

## _helpers.tpl

```
{{- define "myapp.fullname" -}}
{{- printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" -}}
{{- end -}}

{{- define "myapp.labels" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end -}}
```

## values.yaml (sane defaults, overridden per env)

```yaml
replicaCount: 2
image:
  repository: ghcr.io/org/myapp
  tag: ""          # defaults to .Chart.AppVersion
  pullPolicy: IfNotPresent
resources:
  requests: { cpu: 100m, memory: 128Mi }
  limits:   { cpu: 500m, memory: 256Mi }
ingress:
  enabled: false
postgresql:
  enabled: true
```

## Common Commands

```bash
helm lint ./mychart
helm template myrelease ./mychart -f values-prod.yaml   # render without installing
helm install myrelease ./mychart -n prod --create-namespace
helm upgrade --install myrelease ./mychart -f values-prod.yaml --atomic --wait
helm diff upgrade myrelease ./mychart   # plugin: preview changes
helm rollback myrelease 1               # revert to a prior revision
helm history myrelease
```

## Best Practices

- One values file per environment (`values-staging.yaml`, `values-prod.yaml`); keep a minimal base `values.yaml`.
- Always `--atomic --wait` in CI so failed upgrades auto-rollback.
- Bump `version` on every chart change; pin subchart versions.
- `helm template | kubeconform` (or `helm lint`) in CI before deploy.
- Render with `helm diff` for review instead of blind upgrades.
- Avoid putting secrets in `values.yaml` — reference External Secrets / Vault.
