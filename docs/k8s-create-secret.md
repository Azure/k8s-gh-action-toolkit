---
title: "Azure/k8s-create-secret"
description: "Create Kubernetes secrets using GitHub Actions."
slug: "/docs/k8s-create-secret"
---

### Description:
This action creates Kubernetes secrets in your cluster using `kubectl`. You can use it to securely store sensitive information such as passwords, tokens, or keys.

### Usage:
```yaml
uses: Azure/k8s-create-secret@39b454ea37d7846d278306e9de84e870e88a5aff # v6.0.2
with:
  secret-name: 'my-secret'
  namespace: 'default'
  secret-type: 'generic'
  string-data: >-
    {"mykey": ${{ toJSON(secrets.MY_SECRET_VALUE) }}}
```

### Inputs:
- `secret-name` (required): The name of the secret to create.
- `namespace` (optional): The Kubernetes namespace to store the secret (default is `default`).
- `secret-type` (optional): The Kubernetes secret type. Use `generic` for an Opaque secret.
- `string-data` (optional): A JSON object containing plaintext secret values. Store each value in GitHub Actions secrets; never commit real secret values to workflow files.

:::warning Existing secrets
This action replaces a secret with the same name. Ensure all inputs are valid before using it against a production namespace.
:::

### Example:
```yaml
steps:
  - name: Create Kubernetes secret
    uses: Azure/k8s-create-secret@39b454ea37d7846d278306e9de84e870e88a5aff # v6.0.2
    with:
      secret-name: 'db-credentials'
      namespace: 'production'
      secret-type: 'generic'
      string-data: >-
        {"username": ${{ toJSON(secrets.DB_USERNAME) }}, "password": ${{ toJSON(secrets.DB_PASSWORD) }}}
```

:::info GitHub Repository
[View on GitHub →](https://github.com/Azure/k8s-create-secret)
:::
