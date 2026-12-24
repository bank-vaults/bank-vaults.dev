---
title: Multi-provider secrets webhook
linktitle: Secrets webhook
weight: 350
github_project_repo: "https://github.com/bank-vaults/secrets-webhook"
---

The [secrets-webhook](https://github.com/bank-vaults/secrets-webhook) is a mutating webhook that injects secrets into Pods, Secrets, ConfigMaps, and custom resources, like the [Vault secrets webhook]({{< relref "/docs/mutating-webhook/_index.md" >}}). It supports the following providers:

|Provider|Value of the `provider` annotation|Format of the references|
|--------|-------|-----------|
|HashiCorp Vault|`vault`|`vault:secret/data/accounts/aws#AWS_SECRET_ACCESS_KEY`|
|OpenBao|`bao`|`bao:secret/data/accounts/aws#AWS_SECRET_ACCESS_KEY`|
|AWS Secrets Manager and AWS Systems Manager Parameter Store|`aws`|The ARN of the secret or parameter, starting with `arn:aws:secretsmanager:` or `arn:aws:ssm:`|

In Pods, it injects [secret-init](https://github.com/bank-vaults/secret-init) instead of `vault-env`.

## Deploy the webhook

```bash
helm upgrade --install --wait secrets-webhook oci://ghcr.io/bank-vaults/helm-charts/secrets-webhook --namespace vault-infra --create-namespace
```

For the configuration options of the chart, see the [list of Helm chart values](https://github.com/bank-vaults/secrets-webhook/tree/main/deploy/charts/secrets-webhook#values).

The Vault secrets webhook mutates every Pod that has a `vault:` reference, regardless of the annotations of the secrets-webhook. If you run both webhooks in a cluster, use the `namespaceSelector` value of the charts so that they handle different namespaces.

## Restrict who can call the webhook {#restrict-callers}

By default, anyone who can reach the port of the webhook can [read the secrets it has access to](https://github.com/bank-vaults/secrets-webhook/security/advisories/GHSA-pwhg-3385-jx22). Since v0.6.0, you can [restrict the callers]({{< relref "/docs/mutating-webhook/deploy.md#restrict-callers" >}}) with the same Helm chart values as in the Vault secrets webhook. For the detailed steps, see the [README of the Helm chart](https://github.com/bank-vaults/secrets-webhook/blob/v0.6.0/deploy/charts/secrets-webhook/README.md#restricting-who-can-call-the-webhook).

## Select the provider {#provider}

The webhook changes only those objects that have a provider. Set the `secrets-webhook.security.bank-vaults.io/provider` annotation on the object, for example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vault-test
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: vault-test
  template:
    metadata:
      labels:
        app.kubernetes.io/name: vault-test
      annotations:
        secrets-webhook.security.bank-vaults.io/provider: "vault"
        secrets-webhook.security.bank-vaults.io/vault-addr: "https://vault:8200"
        secrets-webhook.security.bank-vaults.io/vault-role: "default"
        secrets-webhook.security.bank-vaults.io/vault-tls-secret: "vault-tls"
    spec:
      serviceAccountName: default
      containers:
      - name: alpine
        image: alpine
        command: ["sh", "-c", "echo $AWS_SECRET_ACCESS_KEY && echo going to sleep... && sleep 10000"]
        env:
        - name: AWS_SECRET_ACCESS_KEY
          value: vault:secret/data/accounts/aws#AWS_SECRET_ACCESS_KEY
```

To set a default provider for the objects without this annotation, set the `PROVIDER` environment variable of the webhook in the Helm chart values:

```yaml
env:
  PROVIDER: vault
```

## Differences from the Vault secrets webhook

The [annotations]({{< relref "/docs/mutating-webhook/annotations.md" >}}) and [environment variables]({{< relref "/docs/mutating-webhook/environment-variables.md" >}}) of the Vault secrets webhook work here as well, with the following differences:

- The prefix of the annotations is `secrets-webhook.security.bank-vaults.io/`. The `vault.security.banzaicloud.io/` annotations still work, but they are deprecated. The `provider` annotation or the `PROVIDER` environment variable is needed with them too.
- Some names are different, see the following tables. The old names of the environment variables still work, but they are deprecated.
- For OpenBao, use the `bao-` annotations and the `BAO_` environment variables instead of `vault-` and `VAULT_`, for example, `bao-addr` and `BAO_ADDR`. The default address is `https://bao:8300`.

|Annotation in the Vault secrets webhook|Annotation in the secrets-webhook|
|--------|-------|
|`vault-env-daemon`|`secret-init-daemon`|
|`vault-env-delay`|`secret-init-delay`|
|`vault-env-image`|`secret-init-image`|
|`vault-env-image-pull-policy`|`secret-init-image-pull-policy`|
|`enable-json-log`|`secret-init-json-log`|
|`vault-env-from-path`|`vault-from-path`|
|`vault-env-passthrough`|`vault-passthrough`|
|`log-level`|`vault-log-level`|
|`token-auth-mount`|`vault-token-auth-mount`|
|`service-account-token-volume-name`|`vault-service-account-token-volume-name`|
|`transit-key-id`, `transit-path`, `transit-batch-size`|`vault-transit-key-id`, `vault-transit-path`, `vault-transit-batch-size`|

|Environment variable in the Vault secrets webhook|Environment variable in the secrets-webhook|
|--------|-------|
|`VAULT_ENV_DAEMON`, `VAULT_ENV_DELAY`, `VAULT_ENV_IMAGE`, `VAULT_ENV_LOG_SERVER`|`SECRET_INIT_DAEMON`, `SECRET_INIT_DELAY`, `SECRET_INIT_IMAGE`, `SECRET_INIT_LOG_SERVER`|
|`VAULT_ENV_PULL_POLICY`|`SECRET_INIT_IMAGE_PULL_POLICY`|
|`VAULT_ENV_CPU_REQUEST`, `VAULT_ENV_CPU_LIMIT`, `VAULT_ENV_MEMORY_REQUEST`, `VAULT_ENV_MEMORY_LIMIT`|`SECRET_INIT_CPU_REQUEST`, `SECRET_INIT_CPU_LIMIT`, `SECRET_INIT_MEMORY_REQUEST`, `SECRET_INIT_MEMORY_LIMIT`|
|`VAULT_ENV_PASSTHROUGH`|`VAULT_PASSTHROUGH`|
|`SERVICE_ACCOUNT_TOKEN_VOLUME_NAME`|`VAULT_SERVICE_ACCOUNT_TOKEN_VOLUME_NAME`|
|`TRANSIT_KEY_ID`, `TRANSIT_PATH`, `TRANSIT_BATCH_SIZE`|`VAULT_TRANSIT_KEY_ID`, `VAULT_TRANSIT_PATH`, `VAULT_TRANSIT_BATCH_SIZE`|

The [limits on Vault addresses and TLS verification]({{< relref "/docs/mutating-webhook/configuration.md#annotation-limits" >}}), the [limits on templates]({{< relref "/docs/mutating-webhook/configuration.md#templating" >}}), and the limits on registry lookups are the same.

## Settings of the secrets-webhook only

### OpenBao

The following variables work like their `VAULT_` pairs.

|Variable|Default|
|--------|-------|
|`BAO_ADDR_ALLOWLIST`|`""`|
|`BAO_ALLOW_PRIVATE_ADDR`|`false`|
|`BAO_ALLOW_OBJECT_SKIP_VERIFY`|`false`|
|`BAO_COPY_TOKEN_TO_PODS`|`true`, `false` will become the default in a later release|

### AWS

|Annotation|Environment variable|Default|Explanation|
|--------|-------|-----------|-----------|
|`aws-region`|`AWS_REGION`|`""`|The AWS region.|
|`aws-load-from-secret`|`AWS_LOAD_FROM_SECRET`|`false`|Read the AWS credentials from a Kubernetes Secret.|
|`credentials-namespace`|`AWS_CREDENTIALS_NAMESPACE`|The namespace of the object|The namespace of the credentials Secret.|
|`credentials-secret-name`|`AWS_CREDENTIALS_SECRET_NAME`|`aws-credentials`|The name of the credentials Secret. It must have the `aws_access_key_id` and `aws_secret_access_key` keys. The `aws_session_token` key is optional.|
|`aws-tls-secret-arn`|`AWS_TLS_SECRET_ARN`|`""`|The ARN of a certificate in AWS Certificate Manager.|
|-|`AWS_COPY_CREDENTIALS_TO_PODS`|`false`|Copy AWS credentials from the webhook into the Pods in plain text.|

Pods authenticate to AWS with their own identity. If you use a credentials Secret:

- The Secret must be in the namespace of the object, or it must be the one configured on the webhook with the `AWS_CREDENTIALS_NAMESPACE` and `AWS_CREDENTIALS_SECRET_NAME` environment variables.
- If the Secret is in the namespace of the Pod, the Pod refers to it with `secretKeyRef`.
- If the Secret configured on the webhook is in another namespace than the Pod, the webhook rejects the Pod, unless `AWS_COPY_CREDENTIALS_TO_PODS` is `true`. Create the Secret in the namespace of the Pod instead.

## Changes in v0.5.0

- Earlier versions copied the AWS credentials of the webhook into the Pods. This is now off by default, see `AWS_COPY_CREDENTIALS_TO_PODS`.
- The default of `AWS_CREDENTIALS_NAMESPACE` is the namespace of the object instead of `default`.
- `VAULT_COPY_TOKEN_TO_PODS` and `BAO_COPY_TOKEN_TO_PODS` are new.
- The [limits on templates]({{< relref "/docs/mutating-webhook/configuration.md#templating" >}}) and on `vault:login` apply, for `bao:login` as well.
- The [limits on registry lookups]({{< relref "/docs/mutating-webhook/deploy.md#upgrade-1-24" >}}) apply.
