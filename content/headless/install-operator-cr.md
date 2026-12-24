---
---
```bash
kubectl apply -f https://raw.githubusercontent.com/bank-vaults/vault-operator/v{{< param "latest_vault_operator" >}}/deploy/examples/cr-raft.yaml
```

Expected output:

```bash
vault.vault.banzaicloud.com/vault created
```

> Note: If needed, you can install the latest CustomResourceDefinition from the main branch, but that's usually under development and might not be stable.
>
> ```bash
> kubectl kustomize https://github.com/bank-vaults/vault-operator/deploy/crd | kubectl apply -f -
> ```
