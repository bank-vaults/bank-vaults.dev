---
title: Deploy the webhook
weight: 10
---

{{< include-headless "deploy-mutating-webhook.md"  >}}

## Restrict who can call the webhook {#restrict-callers}

By default, the webhook does not check who sends it admission requests, so anyone who can reach its port can [read the secrets it has access to](https://github.com/bank-vaults/vault-secrets-webhook/security/advisories/GHSA-ppxq-h2rm-pc23). Since v1.25.0, you can restrict this with the following Helm chart values. Upgrading alone is not enough, because both are off by default. Set at least one of them, preferably both:

- `clientAuth.caSecretName`: only callers with a client certificate from this CA can use the webhook. You have to configure the API server to send one.
- `networkPolicy`: only the addresses that you list can reach the webhook. Your network plugin has to support network policies.

{{< warning >}}
Test your setup before relying on it. With the default `Ignore` failure policy, objects are admitted without their secrets, and without an error, if the API server cannot reach the webhook or is rejected by it.
{{< /warning >}}

For the detailed steps, see the [README of the Helm chart](https://github.com/bank-vaults/vault-secrets-webhook/blob/v{{< param "latest_vault_secrets_webhook" >}}/deploy/charts/vault-secrets-webhook/README.md#restricting-who-can-call-the-webhook).

## Deploy the webhook from a private registry

If you are getting the **x509: certificate signed by unknown authority app=vault-secrets-webhook** error when the webhook is trying to download the manifest from a private image registry, you can:

- Build a docker image where the CA store of the OS layer of the image contains the CA certificate of the registry.
- Alternatively, you can disable certificate verification for the registry by using the **REGISTRY_SKIP_VERIFY="true"** environment variable in the deployment of the webhook. To disable it only for selected Pods, set **REGISTRY_ALLOW_OBJECT_SKIP_VERIFY="true"** instead, and add the `vault.security.banzaicloud.io/registry-skip-verify: "true"` annotation to the Pods.

## Upgrade to v1.24.0 {#upgrade-1-24}

The following changes can affect your existing resources:

- The [allowlist of Vault addresses]({{< relref "/docs/mutating-webhook/configuration.md#annotation-limits" >}}) applies to Pods as well. If your Pods have a `vault-addr` annotation that is different from the `VAULT_ADDR` of the webhook, add the address to `VAULT_ADDR_ALLOWLIST` before the upgrade.
- In Secrets, ConfigMaps, and custom resources, [some template functions]({{< relref "/docs/mutating-webhook/configuration.md#templating" >}}) and `vault:login` are not available. References in Pods are not affected.
- The webhook refuses image registry lookups to loopback, link-local, and cloud metadata addresses. To allow them, set `REGISTRY_ALLOW_LOCAL_ADDR` to `true`.
- The `registry-skip-verify` annotation has an effect only if `REGISTRY_ALLOW_OBJECT_SKIP_VERIFY` is `true`. `REGISTRY_SKIP_VERIFY` works as before.
- If a registry lookup fails, the admission error is generic. The cause is in the logs of the webhook.
- The new `VAULT_COPY_TOKEN_TO_PODS` setting controls whether the `VAULT_TOKEN` of the webhook is copied into the mutated Pods. The default is `true`, like in earlier versions, but it will change to `false` in a later release. We recommend setting it to `false`. In this case, the Pods need a Vault role that they can log in with.

For the list of settings, see [Environment variables]({{< relref "/docs/mutating-webhook/environment-variables.md" >}}).

## Deploy in daemon mode {#daemon-mode}

`vault-env` by default replaces itself with the original process of the Pod after reading the secrets from Vault, but with the `vault.security.banzaicloud.io/vault-env-daemon: "true"` annotation this behavior can be changed. So `vault-env` can change to `daemon mode`, so `vault-env` starts the original process as a child process and remains in memory, and renews the lease of the requested Vault token and of the dynamic secrets (if requested any) until their final expiration time.

The following is a full example using MySQL dynamic secrets:

```bash
# Deploy MySQL first as the Vault storage backend and our application will request dynamic secrets for this database as well:
helm upgrade --install mysql stable/mysql --set mysqlRootPassword=your-root-password --set mysqlDatabase=vault --set mysqlUser=vault --set mysqlPassword=secret --set 'initializationFiles.app-db\.sql=CREATE DATABASE IF NOT EXISTS app;'

# Deploy the vault-operator and the vault-secrets-webhook
kubectl create namespace vault-infra
kubectl label namespace vault-infra name=vault-infra
helm upgrade --namespace vault-infra --install vault-operator oci://ghcr.io/bank-vaults/helm-charts/vault-operator
helm upgrade --namespace vault-infra --install vault-secrets-webhook oci://ghcr.io/bank-vaults/helm-charts/vault-secrets-webhook

# Create a Vault instance with MySQL storage and a configured dynamic database secrets backend
kubectl kustomize https://github.com/bank-vaults/vault-operator/deploy/rbac | kubectl apply -f -
kubectl apply -f https://raw.githubusercontent.com/bank-vaults/vault-operator/v{{< param "latest_vault_operator" >}}/deploy/examples/cr-mysql-ha.yaml

# Deploy the example application requesting dynamic database credentials from the above Vault instance
kubectl apply -f - <<"EOF"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-secrets
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: hello-secrets
  template:
    metadata:
      labels:
        app.kubernetes.io/name: hello-secrets
      annotations:
        vault.security.banzaicloud.io/vault-addr: "https://vault:8200"
        vault.security.banzaicloud.io/vault-tls-secret: vault-tls
        vault.security.banzaicloud.io/vault-env-daemon: "true"
    spec:
      containers:
        - name: mysql-client
          image: mysql:5.7
          command: ["sh", "-c", "echo mysql -h mysql -u ${MYSQL_USERNAME} -p${MYSQL_PASSWORD} && echo going to sleep... && sleep 10000"]
          env:
            - name: MYSQL_USERNAME
              value: vault:database/creds/app#username
            - name: MYSQL_PASSWORD
              value: vault:database/creds/app#password
EOF
kubectl logs -f deployment/hello-secrets
```
