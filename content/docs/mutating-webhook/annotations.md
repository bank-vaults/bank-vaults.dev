---
title: Annotations
weight: 40
---

The mutating webhook reads the following PodSpec, Secret, ConfigMap, and CRD annotations. You can change most of the defaults with the [environment variables]({{< relref "/docs/mutating-webhook/environment-variables.md" >}}) of the webhook.

For the annotations of the sidecars, see [Vault Agent]({{< relref "/docs/mutating-webhook/vault-agent-templating.md#podspec" >}}) and [Consul Template]({{< relref "/docs/mutating-webhook/consul-template.md#podspec" >}}).

|Annotation    |default     |Explanation |
|--------------|------------|------------|
`vault.security.banzaicloud.io/vault-addr`|`"https://vault:8200"`|Same as VAULT_ADDR. The webhook accepts only its own `VAULT_ADDR` and the addresses in `VAULT_ADDR_ALLOWLIST`, see [Vault addresses and TLS verification in annotations]({{< relref "/docs/mutating-webhook/configuration.md#annotation-limits" >}}).|
`vault.security.banzaicloud.io/vault-image`|`"hashicorp/vault:latest"`|Vault agent image|
`vault.security.banzaicloud.io/vault-image-pull-policy`|`IfNotPresent`|the Pull policy for the vault agent container|
`vault.security.banzaicloud.io/vault-role`|`""`|The Vault role to use. If not specified, it is the name of the ServiceAccount for Pods, and `default` for other resources. It can be a Go template that uses the `authmethod`, `name`, `namespace`, `path`, and `serviceaccount` fields, for example, `"{{ .namespace }}"`.|
`vault.security.banzaicloud.io/vault-path`|`"kubernetes"`|The mount path of the auth method|
`vault.security.banzaicloud.io/vault-skip-verify`|`"false"`|Same as VAULT_SKIP_VERIFY. The webhook ignores this annotation unless its `VAULT_ALLOW_OBJECT_SKIP_VERIFY` environment variable is `true`.|
`vault.security.banzaicloud.io/vault-tls-secret`|`""`|Name of the Kubernetes Secret holding the CA certificate for Vault, under the `ca.crt` key. For Pods, the Secret must be in the namespace of the Pod. For other resources, it must be in the namespace of the webhook.|
`vault.security.banzaicloud.io/vault-ignore-missing-secrets`|`"false"`|When enabled will only log warnings when Vault secrets are missing. Applies to Pods.|
`vault.security.banzaicloud.io/vault-client-timeout`|`"10s"`|Timeout of the Vault client in `vault-env`|
`vault.security.banzaicloud.io/vault-agent`|`"false"`|Log in to Vault with a Vault Agent init container instead of `vault-env`|
`vault.security.banzaicloud.io/service-account-token-volume-name`|`"/var/run/secrets/kubernetes.io/serviceaccount"`|The mount path of the ServiceAccount token volume to mount into the Vault Agent container|
`vault.security.banzaicloud.io/transit-key-id`|`""`|The key ID for [transit encryption]({{< relref "/docs/mutating-webhook/transit-encryption.md" >}})|
`vault.security.banzaicloud.io/transit-path`|`""`|The mount path of the transit secrets engine. If empty, `transit` is used.|
`vault.security.banzaicloud.io/transit-batch-size`|`"25"`|The number of transit encrypted values to decrypt in one request|
`vault.security.banzaicloud.io/vault-env-passthrough`|`""`|Comma separated list of `VAULT_*` related environment variables to pass through to `vault-env` to the main process. E.g. `VAULT_ADDR,VAULT_ROLE`.|
`vault.security.banzaicloud.io/vault-env-daemon`|`"false"`|Run `vault-env` as a daemon instead of replacing itself with the main process. For details, see {{% xref "/docs/mutating-webhook/deploy.md#daemon-mode" %}}.|
`vault.security.banzaicloud.io/vault-env-delay`|`""`|Time to wait before `vault-env` starts the main process, for example, `"5s"`|
`vault.security.banzaicloud.io/vault-env-image`|`"ghcr.io/bank-vaults/vault-env:latest"`|vault-env image. The Helm chart sets the default to a released version.|
`vault.security.banzaicloud.io/vault-env-image-pull-policy`|`IfNotPresent`|the Pull policy for the vault-env container|
`vault.security.banzaicloud.io/enable-json-log`|`"false"`|Log in JSON format in `vault-env`|
`vault.security.banzaicloud.io/log-level`|`"info"`|Log level of `vault-env`. A `VAULT_LOG_LEVEL` environment variable in the container overrides it.|
`vault.security.banzaicloud.io/mutate`|`""`|Defines the mutation of the given resource, possible values: `"skip"` which prevents it.|
`vault.security.banzaicloud.io/mutate-probes`|`"false"`|Mutate the ENV passed to a liveness, readiness, or startup probe. Applies only to `exec` probes.|
`vault.security.banzaicloud.io/registry-skip-verify`|`"false"`|Skip the TLS verification of the image registry. The webhook ignores this annotation unless its `REGISTRY_ALLOW_OBJECT_SKIP_VERIFY` environment variable is `true`.|
`vault.security.banzaicloud.io/vault-env-from-path`|`""`|Comma-delimited list of vault paths to pull in all secrets as environment variables, which also supports versioning (since `vault-env` v1.21.1). For more details, see {{% xref "/docs/mutating-webhook/configuration.md#mount-all-keys" %}}.|
`vault.security.banzaicloud.io/token-auth-mount`|`""`|`{volume:file}` to be injected as `.vault-token`. |
`vault.security.banzaicloud.io/vault-auth-method`|`"jwt"`| The [Vault authentication method](https://developer.hashicorp.com/vault/docs/auth) to be used, one of `["kubernetes", "aws-ec2", "aws-iam", "gcp-gce", "gcp-iam", "jwt", "azure", "namespaced"]`|
`vault.security.banzaicloud.io/vault-serviceaccount`|`""`| The ServiceAccount in the objects namespace to use, useful for non-pod resources |
`vault.security.banzaicloud.io/vault-namespace`|`""`|The [Vault Namespace](https://developer.hashicorp.com/vault/docs/enterprise/namespaces) secrets will be pulled from. This annotation sets the `VAULT_NAMESPACE` environment variable.|
`vault.security.banzaicloud.io/run-as-non-root`|`"false"`|When enabled will add `runAsNonRoot: true` to the `securityContext` of all injected containers|
`vault.security.banzaicloud.io/run-as-user`|`"0"`|Set the UID (`runAsUser`) for all injected containers. The default value of `"0"` means that no modifications will be made to the `securityContext` of injected containers.|
`vault.security.banzaicloud.io/run-as-group`|`"0"`|Set the GID (`runAsGroup`) for all injected containers. The default value of `"0"` means that no modifications will be made to the `securityContext` of injected containers.|
`vault.security.banzaicloud.io/readonly-root-fs`|`"false"`|When enabled will add `readOnlyRootFilesystem: true` to the `securityContext` of all injected containers|
`vault.security.banzaicloud.io/psp-allow-privilege-escalation`|`"false"`|Sets `allowPrivilegeEscalation` in the `securityContext` of all injected containers|

The webhook itself adds the `vault.security.banzaicloud.io/vault-agent-generated-config` annotation to Pods that use a Vault Agent without a ConfigMap. Do not set it.
