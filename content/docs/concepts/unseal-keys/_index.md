---
title: Initialize Vault and store the root token and unseal keys
linktitle: Init and unseal Vault
weight: 100
aliases:
- /docs/unseal-keys/
---

Vault starts in an uninitialized state, which means it has to be initialized with an initial set of parameters. The response to the init request is the *root token* and *unseal keys*. After that, Vault becomes initialized, but remains in a *sealed* state.

Bank-Vaults stores the root token and the unseal keys in one of the following:

- AWS KMS keyring (backed by S3)
- Azure Key Vault
- Google Cloud KMS keyring (backed by GCS)
- Alibaba Cloud KMS (backed by OSS)
- Oracle Cloud KMS (backed by Object Storage)
- Another Vault instance (KV version 2)
- [HSM]({{< relref "/docs/operator/hsm/_index.md" >}}) (on the device, or encrypted in Kubernetes Secrets)

For development and testing purposes, the following solutions are also supported. Do not use these in production environments.

- Kubernetes Secrets (should be used only for development purposes)
- Dev Mode (useful for `vault server -dev` dev mode Vault servers)
- Files (backed by files, should be used only for development purposes)

## Keys stored by Bank-Vaults

Bank-Vaults stores the following keys:

- `vault-root`, which is Vault's root token.
- `vault-unseal-N` unseal keys, where `N` is a number, starting at 0 up to the maximum defined minus 1. For example, 5 unseal keys will be `vault-unseal-0 ... vault-unseal-4`.
- `vault-recovery-N` recovery keys, if Vault uses auto-unseal.
- `vault-test`, which Bank-Vaults writes before the initialization to check that it can access the storage.

HashiCorp [recommends revoking the root tokens](https://developer.hashicorp.com/vault/docs/concepts/tokens#root-tokens) after the initial set up of Vault has been completed.

> Note: The `vault-root` token is not needed to unseal Vault, but Bank-Vaults uses the stored token to apply the external configuration, and checks it when a new node joins a Raft cluster. Keep a valid root token in the storage while you use these features.

If you want to decrypt the root token for some reason, see {{% xref "/docs/concepts/unseal-keys/decrypt-root-token.md" %}}.

## Rotate the Google Cloud KMS key

Cloud KMS decrypts a value with the key version that encrypted it, so after you rotate the key the stored keys are still bound to the old version. The first time Bank-Vaults reads a key that isn't on the primary version, it encrypts every stored key (`vault-root`, `vault-test`, `vault-unseal-N` and `vault-recovery-N`) again with the primary version and writes them back, and logs a `re-encrypted key` line for each key it moved. Keys that are already on the primary version are skipped without a log line.

A healthy, unsealed cluster may not read any key for a long time, so start a pass yourself after the rotation, for example by restarting the configurer:

```bash
kubectl rollout restart deployment <vault-name>-configurer
```

If a key can't be moved, Bank-Vaults logs an `error re-encrypting stored keys with the primary key version` warning and leaves the key it read on the old version, so the next read starts another pass. Fix the cause the warning names (usually a missing permission), then restart the configurer again until there are no more warnings.

This needs the `cloudkms.cryptoKeyVersions.useToEncrypt` permission on the key and write access to the GCS bucket, in addition to what reading the keys needs. Re-encrypting overwrites the existing objects in the bucket, so the Storage Object Creator role isn't enough, use Storage Object User or a role that also grants `storage.objects.delete`. With a read-only service account the reads keep working, but every read logs a warning and the keys stay on the old version.

When every key has been moved, retire the old key version like this:

1. Disable the old key version, but don't destroy it yet.
2. Check that every key still decrypts, for example by restarting the configurer and a Vault pod and making sure Vault unseals and the configurer runs without errors.
3. Only then destroy the old key version. If something fails while it's disabled, enable it again and look at the logs first.

## Unseal Vault

> Unsealing is the process of constructing the master key necessary to read the decryption key to decrypt data, allowing access to Vault. ([From the official Vault documentation](https://developer.hashicorp.com/vault/docs/concepts/seal))

After initialization, Vault remains in a *sealed state*. In sealed state no secrets can reach or leave Vault until a person, possibly more people than one, unseals it with the required number of unseal keys.

Vault data and the unseal keys live together: if you delete a Vault instance installed by the operator, or if you delete the Helm chart, all your data and the unseal keys to that initialized state should remain untouched. For details, see the [official documentation](https://developer.hashicorp.com/vault/docs/concepts/seal).

{{< include-headless "note-unseal-config-change.md" >}}

## The Bank-Vaults Init and Unseal process

Bank-Vaults runs in an endless loop and does the following:

![Vault Unseal Flow](VaultUnsealFlow.png)

1. Bank-Vaults checks if Vault is initialized. If yes, it continues to step 2, otherwise Bank-Vaults:
    1. Calls Vault init, which returns the root token and the configured number of unseal keys.
    1. Encrypts the received token and keys with the configured KMS key.
    1. Stores the encrypted token and keys in the cloud provider's object storage.
    1. Flushes the root token and keys from its memory with explicit garbage control as soon as possible.
1. Bank-Vaults checks if Vault is sealed. If it isn't, it continues to step 3, otherwise Bank-Vaults:
    1. Reads the encrypted unseal keys from the cloud provider's object storage.
    1. Decrypts the unseal keys with the configured KMS key.
    1. Unseals Vault with the decrypted unseal keys.
    1. Flushes the keys from its memory with explicit garbage control as soon as possible.
1. If the [external configuration file]({{< relref "/docs/concepts/external-configuration/_index.md" >}}) was changed and an OS signal is received, then Bank-Vaults:
    1. Parses the configuration file.
    1. Reads the encrypted root token from the cloud provider's object storage.
    1. Decrypts the root token with the configured KMS key.
    1. Applies the parsed configuration on the Vault API.
    1. Flushes the root token from its memory with explicit garbage control as soon as possible.
1. Repeats from the second step after the configured time period.
