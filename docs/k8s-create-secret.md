---
title: "Azure/k8s-create-secret"
description: "Create Kubernetes secrets using GitHub Actions."
slug: "/docs/k8s-create-secret"
---

### Description:
This action creates Kubernetes secrets in your cluster using `kubectl`. You can use it to securely store sensitive information such as passwords, tokens, or keys.

### Usage:
```yaml
uses: Azure/k8s-create-secret@1d0b19a806c9fd5ea508de4540d8b3617f9bfa00 # v1
with:
  secret-name: 'my-secret'
  namespace: 'default'
  secrets: '${{ secrets.K8S_SECRET_JSON }}'
```

### Inputs:
- `secret-name` (required): The name of the secret to create.
- `namespace` (optional): The Kubernetes namespace to store the secret (default is `default`).
- `secrets` (required): A JSON string containing the secret data. Store it in a GitHub Actions secret; never commit real secret values to workflow files.

### Example:
```yaml
steps:
  - name: Create Kubernetes secret
    uses: Azure/k8s-create-secret@1d0b19a806c9fd5ea508de4540d8b3617f9bfa00 # v1
    with:
      secret-name: 'db-credentials'
      namespace: 'production'
      secrets: '${{ secrets.DB_CREDENTIALS_JSON }}'
```

:::info GitHub Repository
[View on GitHub →](https://github.com/Azure/k8s-create-secret)
:::
