---
title: bank-vaults CLI
weight: 700
github_project_repo: "https://github.com/bank-vaults/bank-vaults"
cascade:
    github_project_repo: "https://github.com/bank-vaults/bank-vaults"
---

The [`bank-vaults` CLI](https://github.com/bank-vaults/bank-vaults/) tool is to help automate the setup and management of HashiCorp Vault.

Features:

- Initializes Vault and stores the root token and unseal keys in one of the followings:
  - AWS KMS keyring (backed by S3)
  - Azure Key Vault
  - Google Cloud KMS keyring (backed by GCS)
  - Alibaba Cloud KMS (backed by OSS)
  - Oracle Cloud KMS (backed by Object Storage)
  - Another Vault instance (KV version 2)
  - [HSM]({{< relref "/docs/operator/hsm/_index.md" >}}) (on the device, or encrypted in Kubernetes Secrets)
  - Kubernetes Secrets (should be used only for development purposes)
  - Dev Mode (useful for `vault server -dev` dev mode Vault servers)
  - Files (backed by files, should be used only for development purposes)
- Automatically unseals Vault with these keys
- {{< include-headless "external-config-intro.md" >}}
    <a name="example-external-vault-configuration" class="htmlanchor"></a>

    - If the configuration is updated, Vault will be reconfigured.
    - The external configuration supports configuring Vault secret engines, plugins, auth methods, policies, and more.

    For details, see {{% xref "/docs/concepts/external-configuration/_index.md" %}}.

## Select where the keys are stored

Use the `--mode` flag to select the storage. The default is `k8s`, so set the flag for every other storage.

| Mode | Storage |
|------|---------|
| `aws-kms-s3` | AWS KMS and S3 |
| `azure-key-vault` | Azure Key Vault |
| `google-cloud-kms-gcs` | Google Cloud KMS and GCS |
| `alibaba-kms-oss` | Alibaba Cloud KMS and OSS |
| `oci` | Oracle Cloud KMS and Object Storage |
| `vault` | Another Vault instance |
| `hsm` | On the HSM device |
| `hsm-k8s` | Kubernetes Secrets, encrypted with the HSM |
| `k8s` | Kubernetes Secrets |
| `dev` | Dev mode Vault server |
| `file` | Files |

To list the flags of a command, run it with `--help`, for example, `bank-vaults unseal --help`.

You can also set the flags in environment variables: use the `BANK_VAULTS_` prefix, uppercase letters, and underscores instead of hyphens. For example, `BANK_VAULTS_MODE` is the same as `--mode`.

## Permissions

The `bank-vaults` CLI command needs certain [cloud permissions]({{< relref "/docs/concepts/cloud-permissions/_index.md" >}}) to function properly (init, unseal, configuration).
