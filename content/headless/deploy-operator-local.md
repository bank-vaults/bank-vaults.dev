---
---
## Deploy a local Vault operator {#deploy-operator}

This is the simplest scenario: you install the Vault operator on a simple cluster. The following commands install a three-node Vault cluster with Raft storage that stores unseal and root tokens in Kubernetes secrets. If you want to customize the Helm chart, see the [list of `vault-operator` Helm chart values](https://github.com/bank-vaults/vault-operator/tree/main/deploy/charts/vault-operator#values).

1. Install the Bank-Vaults operator:

    ```bash
    helm upgrade --install --wait vault-operator oci://ghcr.io/bank-vaults/helm-charts/vault-operator
    ```

    The output should include the following lines:

    ```bash
    NAME: vault-operator
    NAMESPACE: default
    STATUS: deployed
    REVISION: 1
    TEST SUITE: None
    ```

1. Create a Vault instance using the Vault custom resources. This will create a Kubernetes `CustomResource` called `vault` and a PersistentVolumeClaim for each of its three pods:

    {{< include-headless "install-operator-rbac.md" >}}

    {{< include-headless "install-operator-cr.md" >}}

1. Wait a few seconds, then check the operator and the vault pods:

    ```bash
    kubectl get pods
    ```

    The output should list the `vault-0`, `vault-1`, and `vault-2` pods with three ready containers (`3/3`), and one `vault-configurer` and one `vault-operator` pod (`1/1`).

1. Configure your Vault client to access the Vault instance running in the *vault-0* pod.

    1. Port-forward into the pod:

        ```bash
        kubectl port-forward vault-0 8200 &
        ```

    1. Set the address of the Vault instance.

        ```bash
        export VAULT_ADDR=https://127.0.0.1:8200
        ```

    1. Import the CA certificate of the Vault instance by running the following commands (otherwise, you'll get *x509: certificate signed by unknown authority* errors):

        ```bash
        kubectl get secret vault-tls -o jsonpath="{.data.ca\.crt}" | base64 --decode > $PWD/vault-ca.crt
        export VAULT_CACERT=$PWD/vault-ca.crt
        ```

        Alternatively, you can instruct the Vault client to skip verifying the certificate of Vault by running: `export VAULT_SKIP_VERIFY=true`

    1. If you already have the [Vault CLI installed](https://developer.hashicorp.com/vault/downloads), check that you can access the Vault:

        ```bash
        vault status
        ```

        The output should include the following values:

        ```bash
        Key             Value
        ---             -----
        Seal Type       shamir
        Initialized     true
        Sealed          false
        Total Shares    5
        Threshold       3
        Version         2.0.1
        Storage Type    raft
        HA Enabled      true
        ```

    1. To authenticate to Vault, you can access its root token by running:

        ```bash
        export VAULT_TOKEN=$(kubectl get secrets vault-unseal-keys -o jsonpath={.data.vault-root} | base64 --decode)
        ```

        > Note: Using the root token is recommended only in test environments. In production environment, create dedicated, time-limited tokens.

    1. Now you can interact with Vault. For example, add a secret by running `vault kv put secret/demosecret/aws AWS_SECRET_ACCESS_KEY=s3cr3t`
        If you want to access the Vault web interface, open *https://127.0.0.1:8200* in your browser using the root token (to reveal the token, run `echo $VAULT_TOKEN`).

For other configuration examples of the Vault CustomResource, see the YAML files in the [deploy/examples](https://github.com/bank-vaults/vault-operator/tree/main/deploy/examples) and [test/deploy](https://github.com/bank-vaults/vault-operator/tree/main/test/deploy) directories of the vault-operator repository. After you are done experimenting with Bank-Vaults you can delete the Vault instance, the related RBAC resources, and the operator:

```bash
kubectl delete -f https://raw.githubusercontent.com/bank-vaults/vault-operator/v{{< param "latest_vault_operator" >}}/deploy/examples/cr-raft.yaml
kubectl kustomize "https://github.com/bank-vaults/vault-operator/deploy/rbac?ref=v{{< param "latest_vault_operator" >}}" | kubectl delete -f -
helm uninstall vault-operator
```
