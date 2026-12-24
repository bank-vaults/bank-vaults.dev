---
title: Running the Bank-Vaults secret webhook alongside Istio
linktitle: Istio and vault-operator
weight: 680
aliases:
- /docs/istio/
---

Both the `vault-operator` and the `vault-secrets-webhook` can work on Istio-enabled clusters.

We support the following three scenarios:

- [Scenario 1: Vault runs outside an Istio mesh]({{< relref "/docs/operator/istio/vault-outside-the-mesh.md" >}}), whereas the namespace where the application runs and the webhook injects secrets has Istio sidecar injection enabled
- [Scenario 2]({{< relref "/docs/operator/istio/vault-inside-the-mesh.md" >}}): The namespace where Vault is running has Istio sidecar injection enabled
- [Scenario 3: Both namespaces have Istio sidecar injection enabled]({{< relref "/docs/operator/istio/vault-and-app-inside-the-mesh.md" >}})

## Prerequisites

1. [Install Istio](https://istio.io/latest/docs/setup/install/).
1. Enable [mTLS](https://istio.io/latest/docs/tasks/security/authentication/mtls-migration/#lock-down-mutual-tls-for-the-entire-mesh) for the entire mesh. This applies to all applications in the cluster in Istio-enabled namespaces. If the root namespace of your Istio installation is not `istio-system`, change the namespace.

    ```bash
    kubectl apply -f - <<EOF
    apiVersion: security.istio.io/v1
    kind: PeerAuthentication
    metadata:
      name: default
      namespace: istio-system
    spec:
      mtls:
        mode: STRICT
    EOF
    ```

Now your cluster is properly running on Istio with mTLS enabled globally.

## Install the Bank-Vaults components

1. You are recommended to create a separate namespace for Bank-Vaults called `vault-system`. You can enable Istio sidecar injection here as well, but Kubernetes won't be able to call back the webhook properly since mTLS is enabled (and Kubernetes is outside of the Istio mesh). To overcome this, apply a `PERMISSIVE` Istio authentication policy to the `vault-secrets-webhook` pods, so Kubernetes can call it back without Istio mutual TLS authentication.

    ```bash
    kubectl create namespace vault-system
    kubectl label namespace vault-system name=vault-system istio-injection=enabled
    ```

    ```bash
    kubectl apply -f - <<EOF
    apiVersion: security.istio.io/v1
    kind: PeerAuthentication
    metadata:
      name: vault-secrets-webhook
      namespace: vault-system
    spec:
      selector:
        matchLabels:
          app.kubernetes.io/name: vault-secrets-webhook
      mtls:
        mode: PERMISSIVE
    EOF
    ```

1. Now you can install the operator and the webhook to the prepared namespace. The webhook accepts the Vault address set in the `vault.security.banzaicloud.io/vault-addr` annotation of the demo application only if it is the same as the `VAULT_ADDR` of the webhook, or if it is listed in `VAULT_ADDR_ALLOWLIST`:

    ```bash
    helm upgrade --install --wait vault-secrets-webhook oci://ghcr.io/bank-vaults/helm-charts/vault-secrets-webhook --namespace vault-system --create-namespace --set env.VAULT_ADDR_ALLOWLIST=https://vault.vault:8200
    helm upgrade --install --wait vault-operator oci://ghcr.io/bank-vaults/helm-charts/vault-operator --namespace vault-system
    ```

Soon the webhook and the operator become up and running. Check that the `istio-proxy` got injected into all Pods in `vault-system`.

Proceed to the description of your scenario:

- [Scenario 1: Vault runs outside an Istio mesh]({{< relref "/docs/operator/istio/vault-outside-the-mesh.md" >}}), whereas the namespace where the application runs and the webhook injects secrets has Istio sidecar injection enabled
- [Scenario 2]({{< relref "/docs/operator/istio/vault-inside-the-mesh.md" >}}): The namespace where Vault is running has Istio sidecar injection enabled
- [Scenario 3: Both namespaces have Istio sidecar injection enabled]({{< relref "/docs/operator/istio/vault-and-app-inside-the-mesh.md" >}})
