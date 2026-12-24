---
title: Environment variables
weight: 45
---

You can configure the defaults of the webhook with environment variables. Set them in the `env` section of the [Helm chart values](https://github.com/bank-vaults/vault-secrets-webhook/blob/v{{< param "latest_vault_secrets_webhook" >}}/deploy/charts/vault-secrets-webhook/values.yaml), for example:

```yaml
env:
  VAULT_ADDR: "https://vault.default:8200"
  VAULT_COPY_TOKEN_TO_PODS: "false"
```

If a setting has an [annotation]({{< relref "/docs/mutating-webhook/annotations.md" >}}) as well, the annotation on the object overrides the environment variable. The exceptions are the settings that need an opt-in, see [Vault addresses and TLS verification in annotations]({{< relref "/docs/mutating-webhook/configuration.md#annotation-limits" >}}).

## Vault connection

|Variable|Default|Explanation|
|--------|-------|-----------|
|`VAULT_ADDR`|`https://vault:8200`|The address of Vault. Objects can always use this address in their `vault-addr` annotation.|
|`VAULT_SKIP_VERIFY`|`false`|Skip the TLS verification of the Vault server certificate.|
|`VAULT_TLS_SECRET`|`""`|Name of the Kubernetes Secret holding the CA certificate for Vault, under the `ca.crt` key.|
|`VAULT_PATH`|`kubernetes`|The mount path of the auth method.|
|`VAULT_AUTH_METHOD`|`jwt`|The Vault authentication method.|
|`VAULT_ROLE`|`""`|The Vault role. If empty, it is the name of the ServiceAccount for Pods, and `default` for other resources.|
|`VAULT_SERVICEACCOUNT`|`""`|The ServiceAccount in the namespace of the object to log in with when mutating Secrets, ConfigMaps, and custom resources.|
|`VAULT_NAMESPACE`|`""`|The Vault Namespace to read secrets from.|
|`VAULT_CLIENT_TIMEOUT`|`10s`|Timeout of the Vault client.|
|`VAULT_IGNORE_MISSING_SECRETS`|`false`|Only log a warning when a Vault secret is missing. Applies to Pods.|
|`TRANSIT_KEY_ID`|`""`|The key ID for [transit encryption]({{< relref "/docs/mutating-webhook/transit-encryption.md" >}}).|
|`TRANSIT_PATH`|`""`|The mount path of the transit secrets engine. If empty, `transit` is used.|
|`TRANSIT_BATCH_SIZE`|`25`|The number of values to decrypt in one request.|

## Limits and opt-ins

|Variable|Default|Explanation|
|--------|-------|-----------|
|`VAULT_ADDR_ALLOWLIST`|`""`|Comma-separated list of the addresses that objects can use in their `vault-addr` annotation, in addition to `VAULT_ADDR`.|
|`VAULT_ALLOW_PRIVATE_ADDR`|`false`|Accept loopback, link-local, private, and shared (100.64.0.0/10) IP addresses in the `vault-addr` annotation. The address must be on the allowlist as well. Not needed for hostnames.|
|`VAULT_ALLOW_OBJECT_SKIP_VERIFY`|`false`|Honor the `vault-skip-verify` annotation.|
|`VAULT_COPY_TOKEN_TO_PODS`|`true`|If the webhook has a `VAULT_TOKEN`, copy it into the mutated Pods in plain text. Set it to `false` to keep the token out of the Pods, which then log in with their own identity. `false` will become the default in a later release.|
|`REGISTRY_ALLOW_OBJECT_SKIP_VERIFY`|`false`|Honor the `registry-skip-verify` annotation.|
|`REGISTRY_ALLOW_LOCAL_ADDR`|`false`|Allow image registry lookups to loopback, link-local, and cloud metadata addresses.|

## Image registry

|Variable|Default|Explanation|
|--------|-------|-----------|
|`REGISTRY_SKIP_VERIFY`|`false`|Skip the TLS verification of image registries.|
|`DEFAULT_IMAGE_PULL_SECRET`|`""`|The image pull secret to use for Pods without `imagePullSecrets`. Works only if the following two variables are set as well.|
|`DEFAULT_IMAGE_PULL_SECRET_NAMESPACE`|`""`|The namespace of the default image pull secret.|
|`DEFAULT_IMAGE_PULL_SECRET_SERVICE_ACCOUNT`|`""`|The ServiceAccount to use with the default image pull secret.|

## vault-env

|Variable|Default|Explanation|
|--------|-------|-----------|
|`VAULT_ENV_IMAGE`|`ghcr.io/bank-vaults/vault-env:latest`|The `vault-env` image. The Helm chart sets it from the `vaultEnv.repository` and `vaultEnv.tag` values.|
|`VAULT_ENV_PULL_POLICY`|`IfNotPresent`|The pull policy of the `vault-env` container.|
|`VAULT_ENV_DAEMON`|`false`|Run `vault-env` in [daemon mode]({{< relref "/docs/mutating-webhook/deploy.md#daemon-mode" >}}).|
|`VAULT_ENV_DELAY`|`""`|Time to wait before `vault-env` starts the main process, for example, `5s`.|
|`VAULT_ENV_PASSTHROUGH`|`""`|Comma-separated list of `VAULT_*` environment variables to pass through to the main process.|
|`VAULT_ENV_LOG_SERVER`|`""`|Address of a remote syslog server (UDP) for the logs of `vault-env`.|
|`VAULT_ENV_CPU_REQUEST`|`100m`|CPU request of the `copy-vault-env` init container, and of the Vault Agent init container. The default is lowered to the limit if the limit is smaller.|
|`VAULT_ENV_CPU_LIMIT`|`500m`|CPU limit of the same containers.|
|`VAULT_ENV_MEMORY_REQUEST`|`256Mi`|Memory request of the same containers. The default is lowered to the limit if the limit is smaller.|
|`VAULT_ENV_MEMORY_LIMIT`|`256Mi`|Memory limit of the same containers.|

## Vault Agent and Consul Template

|Variable|Default|Explanation|
|--------|-------|-----------|
|`VAULT_AGENT`|`false`|Log in to Vault with a Vault Agent init container instead of `vault-env`.|
|`VAULT_IMAGE`|`hashicorp/vault:latest`|The Vault Agent image.|
|`VAULT_IMAGE_PULL_POLICY`|`IfNotPresent`|The pull policy of the Vault Agent container.|
|`SERVICE_ACCOUNT_TOKEN_VOLUME_NAME`|`/var/run/secrets/kubernetes.io/serviceaccount`|The mount path of the ServiceAccount token volume to mount into the Vault Agent container.|
|`VAULT_CT_IMAGE`|`hashicorp/consul-template:0.32.0`|The Consul Template image.|
|`VAULT_CT_PULL_POLICY`|`IfNotPresent`|The pull policy of the Consul Template container.|

## Security context of the injected containers

|Variable|Default|Explanation|
|--------|-------|-----------|
|`RUN_AS_NON_ROOT`|`false`|Add `runAsNonRoot: true`.|
|`RUN_AS_USER`|`0`|Set `runAsUser`. `0` means no change.|
|`RUN_AS_GROUP`|`0`|Set `runAsGroup`. `0` means no change.|
|`READONLY_ROOT_FS`|`false`|Set `readOnlyRootFilesystem`.|
|`PSP_ALLOW_PRIVILEGE_ESCALATION`|`false`|Set `allowPrivilegeEscalation`.|

## Logs and metrics

|Variable|Default|Explanation|
|--------|-------|-----------|
|`LOG_LEVEL`|`info`|Log level of the webhook and of `vault-env`: `debug`, `info`, `warn`, or `error`. If you set `debug: true` in the Helm chart values, the chart sets it to `debug`.|
|`ENABLE_JSON_LOG`|`false`|Log in JSON format in the webhook and in `vault-env`.|
|`TELEMETRY_LISTEN_ADDRESS`|`""`|Serve the metrics on this address without TLS, for example, `:8080`. If empty, the metrics are available on the address of the webhook, under `/metrics`.|
