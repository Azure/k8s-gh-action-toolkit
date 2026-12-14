---
title: "Azure/setup-helm"
description: "Install and use Helm for Kubernetes in GitHub Actions."
slug: "/docs/setup-helm"
---

### Description:
This action sets up **Helm**, a package manager for Kubernetes, on the runner. It allows you to interact with Kubernetes clusters using Helm to install, upgrade, or manage charts.

### Usage:
```yaml
uses: Azure/setup-helm@2f5e7bc67f1f9972ab16657bb795f36d8f04de0e # v5.1.0
with:
  version: 'v4.3.3'
  checksum-policy: 'required'
```

### Inputs:
- `version` (optional): The version of Helm to install (default is the latest stable version).
- `checksum-policy` (optional): Set to `required` to fail unless the downloaded archive has a valid published checksum.

### Example:
```yaml
steps:
  - name: Set up Helm
    uses: Azure/setup-helm@2f5e7bc67f1f9972ab16657bb795f36d8f04de0e # v5.1.0
    with:
      version: 'v4.3.3'
      checksum-policy: 'required'
```

:::info GitHub Repository
[View on GitHub →](https://github.com/Azure/setup-helm)
:::
