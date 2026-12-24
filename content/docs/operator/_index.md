---
title: Vault operator
weight: 200
github_project_repo: "https://github.com/bank-vaults/vault-operator"
cascade:
    github_project_repo: "https://github.com/bank-vaults/vault-operator"
---

The [Vault operator](https://github.com/bank-vaults/vault-operator/) builds on Bank-Vaults features such as:

- external, API based configuration (secret engines, auth methods, policies) to automatically re/configure a Vault cluster
- automatic unsealing (AWS, GCE, Azure, Alibaba, Kubernetes Secrets (for dev purposes), Oracle)
- TLS support

The operator flow is the following:

![operator](vaultoperator.png)

The source code can be found in the [vault-operator](https://github.com/bank-vaults/vault-operator/tree/main/deploy/charts/vault-operator) repository.

The operator requires the following [cloud permissions]({{< relref "/docs/concepts/cloud-permissions/_index.md" >}}).

{{< include-headless "deploy-operator-local.md"  >}}

## HA setup with Raft

In a production environment you want to run Vault as a cluster. The following CR creates a 3-node Vault instance that uses the Raft storage backend:

1. Install the Bank-Vaults operator:

    ```bash
    helm upgrade --install --wait vault-operator oci://ghcr.io/bank-vaults/helm-charts/vault-operator
    ```

1. Create a Vault instance using the `cr-raft.yaml` custom resource. This will create a Kubernetes `CustomResource` called `vault` that uses the Raft backend:

    {{< include-headless "install-operator-rbac.md" >}}

    {{< include-headless "install-operator-cr.md" >}}

{{< warning >}}
Make sure to set up a solution for backing up the storage backend to prevent data loss. Bank-Vaults doesn't do this automatically. We recommend using [Velero]({{< relref "/docs/operator/backup/_index.md" >}}) for backups.
{{< /warning >}}

## Pod anti-affinity

If you want to setup pod anti-affinity, set the `affinity` field in the Vault custom resource. The `podAntiAffinity` field, which takes only a topologyKey value, is deprecated.
For example, you can use `topology.kubernetes.io/zone` as the topologyKey to force K8S deploy vault on multi AZ.

## Delete a resource created by the operator

If you manually delete a resource that the Bank-Vaults operator has created (for example, the Ingress resource), the operator automatically recreates it at the next reconciliation. The `syncPeriod` value of the Helm chart sets how often this happens, the default is one minute. If it doesn't, then something went wrong, or the operator is not running. In this case, check the logs of the operator.
