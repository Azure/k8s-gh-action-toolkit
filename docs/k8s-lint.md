---
title: "Azure/k8s-lint"
description: "Validate Kubernetes YAML files using kubeconform in GitHub Actions."
slug: "/docs/k8s-lint"
---

### Description:
This action validates Kubernetes YAML files using **kubeconform**. It checks that manifests conform to Kubernetes resource schemas before deployment.

### Usage:
```yaml
uses: Azure/k8s-lint@6a0796029c4d61b43d9e229a6e39c9897a9fb558 # v4.1.0
with:
  manifests: 'k8s/deployment.yaml'
```

### Inputs:
- `manifests` (required): The path(s) to the Kubernetes manifest files to validate.

### Example:
```yaml
steps:
  - name: Lint Kubernetes files
    uses: Azure/k8s-lint@6a0796029c4d61b43d9e229a6e39c9897a9fb558 # v4.1.0
    with:
      manifests: |
        k8s/deployment.yaml
        k8s/service.yaml
```

:::info GitHub Repository
[View on GitHub →](https://github.com/Azure/k8s-lint)
:::
