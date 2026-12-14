---
title: "Azure/setup-kubectl"
description: "Install and use kubectl for Kubernetes in GitHub Actions."
slug: "/docs/setup-kubectl"
---

### Description:
This action sets up **kubectl**, the command-line tool for interacting with Kubernetes clusters, on the runner. It enables you to interact with your Kubernetes clusters within your CI/CD pipelines.

### Usage:
```yaml
uses: Azure/setup-kubectl@bda439f5f36b99b262ebdcd3613869bddb064c8e # v5.2.0
with:
  version: 'v1.37.4'
```

### Inputs:
- `version` (optional): The version of `kubectl` to install (default is the latest stable version).

### Example:
```yaml
steps:
  - name: Set up kubectl
    uses: Azure/setup-kubectl@bda439f5f36b99b262ebdcd3613869bddb064c8e # v5.2.0
    with:
      version: 'v1.37.4'
```

:::info GitHub Repository
[View on GitHub →](https://github.com/Azure/setup-kubectl)
:::
