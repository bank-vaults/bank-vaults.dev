---
title: Startup secrets
weight: 700
aliases:
- /docs/external-configuration/startup-secrets/
---

Allows writing some secrets to Vault (useful for development purposes). For details,
see the [Key-Value secrets engine](https://developer.hashicorp.com/vault/docs/secrets/kv).

```yaml
startupSecrets:
  - type: kv
    path: secret/data/accounts/aws
    data:
      data:
        AWS_ACCESS_KEY_ID: secretId
        AWS_SECRET_ACCESS_KEY: s3cr3t
```

To limit the number of versions that Vault keeps of a secret, set `max_versions` next to `path`. This needs a KV version 2 engine that is in the `secrets` section of the configuration with `version: 2` in its `options`.

## Read the values from Kubernetes Secrets

Use `secretKeyRef` instead of `data` to read the values from Kubernetes Secrets. The Secrets must be in the namespace that is set in the `NAMESPACE` environment variable of Bank-Vaults. You can't use `data` and `secretKeyRef` in the same startup secret.

```yaml
startupSecrets:
  - type: kv
    path: secret/data/accounts/aws
    data:
      secretKeyRef:
        - name: aws-account-secret
          key: AWS_ACCESS_KEY_ID
        - name: aws-account-secret
          key: AWS_SECRET_ACCESS_KEY
```

## Import a CA certificate

Use the `pki` type to import an existing CA certificate and its private key to a PKI secrets engine. In this case you don't need the `root/generate` section in the configuration of the engine.

```yaml
startupSecrets:
  - type: pki
    path: pki/config/ca
    data:
      secretKeyRef:
        - name: external-cert
          key: ca.crt
        - name: external-cert
          key: ca.key
```
