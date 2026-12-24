---
title: Fully or partially purging unmanaged configuration in Vault
linktitle: Purge unmanaged configuration 
weight: 100
aliases:
- /docs/external-configuration/purge-unmanaged-configuration/
---

Bank-Vaults gives you a full control over Vault in a declarative style by removing any unmanaged configuration.

By enabling `purgeUnmanagedConfig` you keep Vault configuration up-to-date.
So if you added a policy using Bank-Vaults then removed it from the configuration,
Bank-Vaults will remove it from Vault too. In other words, if you enabled `purgeUnmanagedConfig`
then the audit devices, auth methods, groups, group aliases, plugins, policies, and secrets engines
that are not in the Bank-Vaults configuration will be removed (including the ones added manually).
Roles, users, and other settings inside a managed auth method or secrets engine are not removed.

> WARNING:
> 
> This feature is `destructive`, so be careful when you enable it especially for the first time
> **because it can delete all data in your Vault**. Always test it a non-production environment first.

This feature is disabled by default and it needs to be enabled explicitly in your configuration.

## Mechanism

Bank-Vaults handles unmanaged configuration by simply comparing what in Bank-Vaults configuration (the desired state)
and what's already in Vault (the actual state), then it removes any differences that are not in Bank-Vaults
configuration.

## Fully purge unmanaged configuration

You can remove **all** unmanaged configuration by enabling the purge option as following:

```yaml
purgeUnmanagedConfig:
  enabled: true
```

## Purge with multiple configuration files

If you use more than one configuration file (`--vault-config-file`), then the purge:

- is enabled if any of the files enables it,
- keeps everything that any of the files declares, and
- is suspended while any of the files is empty or invalid.

## Partially purge unmanaged configuration

You can also enable the purge feature for some of the config by excluding any config that
you don't want to purge its unmanaged config.

It could be done by explicitly exclude the Vault configuration that you don't want to mange:

```yaml
purgeUnmanagedConfig:
  enabled: true
  exclude:
    secrets: true
```

This will remove any unmanaged or manual changes in Vault but it will leave `secrets` untouched.
So if you enabled a new secret engine manually (and it's not in Bank-Vaults configuration),
Bank-Vaults will not remove it.

## Purge unmanaged secrets engine roles

By default the purge only removes whole secrets engines, it leaves the roles inside a managed engine alone, so roles created by Terraform or by hand survive. To also delete the roles that no configuration file declares, switch it on with `secrets-engine-roles`:

```yaml
purgeUnmanagedConfig:
  enabled: true
  secrets-engine-roles: true
```

This covers the `roles` of the `aws`, `azure`, `consul`, `database`, `kubernetes`, `pki` and `ssh` engines, and the `static-roles` of the `database` engine, and only collections that at least one configuration file declares. Other collections, such as the static roles of the `aws` engine, are left alone. Bank-Vaults checks the type of the mount in Vault before it lists anything, and skips the path if any configuration entry for it has a different type or no type. Role names are compared case-insensitively, since some engines (for example `azure` and `kubernetes`) store them in lower case. An empty list such as `roles: []` declares no roles, so every role in that collection is deleted.

To keep the roles while the switch is on in another configuration file, exclude them:

```yaml
purgeUnmanagedConfig:
  exclude:
    secrets-engine-roles: true
```
