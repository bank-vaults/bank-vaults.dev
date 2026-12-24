---
title: Configuration examples and scenarios
linktitle: Configure the webhook
weight: 30
---

The following examples show you how to configure the mutating webhook to best suit your environment.

{{< include-headless "mutating-webhook-config-examples-basic.md"  >}}

## Vault addresses and TLS verification in annotations {#annotation-limits}

The webhook accepts the following annotations only if its configuration allows them:

- `vault.security.banzaicloud.io/vault-addr` must be the `VAULT_ADDR` of the webhook (by default, `https://vault:8200`), or one of the addresses in its `VAULT_ADDR_ALLOWLIST`. The scheme, the host, the port, and the path must all match: `https://vault:8200` and `https://vault.default:8200` are different addresses. Since v1.24.0, this applies to Pods as well.
- `vault.security.banzaicloud.io/vault-skip-verify` has an effect only if `VAULT_ALLOW_OBJECT_SKIP_VERIFY` is `true`. The safer solution is to keep the verification on, and set the CA certificate of Vault with the `vault.security.banzaicloud.io/vault-tls-secret` annotation.

For example, to use the addresses in the examples of this page, set the following in the Helm chart values of the webhook:

```yaml
env:
  VAULT_ADDR_ALLOWLIST: "https://vault.default:8200,https://vault.default.svc.cluster.local:8200"
```

For the other limits, see [Environment variables]({{< relref "/docs/mutating-webhook/environment-variables.md" >}}).

### If the webhook rejects an object {#failure-policy}

By default, the failure policy of the webhook is `Ignore`. If the webhook returns an error, for example, because the address is not allowed, Kubernetes creates the object without changes, and your application gets the `vault:` reference instead of the secret. The cause is in the logs of the webhook.

To make Kubernetes reject such objects, set the `podsFailurePolicy`, `secretsFailurePolicy`, `configMapFailurePolicy`, or `customResourcesFailurePolicy` Helm chart value to `Fail`. In this case, Kubernetes also rejects the objects while the webhook is not available.

## Prerequisites for inline injection to work

Vault needs to be properly configured for mutation to function; namely
`externalConfig.auth` and its `roles` (from the perspective of the
vault operator CR) need to be properly configured. If you're not using the vault
operator then you must make sure that your Vault configuration for `Kubernetes`
auth methods [are properly configured](https://developer.hashicorp.com/vault/docs/auth/kubernetes). This configuration is outside the scope
of this document. If you use the operator for managing Vault in your cluster, see the [Vault operator documentation]({{< relref "/docs/operator/_index.md" >}}).

## Inject secret into resources

The webhook can inject into any kind of resources, even into CRDs, for example:

```yaml
apiVersion: mysql.example.github.com/v1
kind: MySQLCluster
metadata:
  name: "my-cluster"
spec:
  caBundle: "vault:pki/cert/43138323834372136778363829719919055910246657114#ca"
```

To mutate custom resources, list their plural names in the `customResourceMutations` Helm chart value of the webhook. The list is empty by default. For example:

```yaml
customResourceMutations: ["mysqlclusters"]
```

## Inline mutation {#inline}

The webhook also supports inline mutation when your secret needs to be replaced somewhere inside a string.

```yaml
apiVersion: v1
kind: Secret
type: Opaque
metadata:
  name: aws-key-secret
  annotations:
    vault.security.banzaicloud.io/vault-addr: "https://vault.default:8200"
stringData:
  config.yaml: |
    foo: bar
    secret: ${vault:secret/data/mysecret#supersecret}
```

The address must be on the [allowlist of the webhook](#annotation-limits).

This works also for ConfigMap resources when `configMapMutation: true` is set in the webhook's Helm chart.

You can specify the version of the injected Vault secret as well in the special reference, the format is: `vault:PATH#KEY_OR_TEMPLATE#VERSION`

Example:

```yaml
        env:
        - name: AWS_SECRET_ACCESS_KEY
          value: vault:secret/data/accounts/aws#AWS_SECRET_ACCESS_KEY#2
```

## Define multiple inline-secrets in resources

You can also inject multiple secrets under the same key in a Secret/ConfigMap/Object. This means that you can use multiple Vault paths in a value, for example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: sample-configmap
  annotations:
    vault.security.banzaicloud.io/vault-addr: "https://vault.default:8200"
    vault.security.banzaicloud.io/vault-role: "default"
    vault.security.banzaicloud.io/vault-tls-secret: vault-tls
    vault.security.banzaicloud.io/vault-path: "kubernetes"
data:
  aws-access-key-id: "vault:secret/data/accounts/aws#AWS_ACCESS_KEY_ID"
  aws-access-template: "vault:secret/data/accounts/aws#AWS key in base64: ${.AWS_ACCESS_KEY_ID | b64enc}"
  aws-access-inline: "AWS_ACCESS_KEY_ID: ${vault:secret/data/accounts/aws#AWS_ACCESS_KEY_ID} AWS_SECRET_ACCESS_KEY: ${vault:secret/data/accounts/aws#AWS_SECRET_ACCESS_KEY}"
```

This example also shows how a CA certificate (created by the operator) can be used with the `vault.security.banzaicloud.io/vault-tls-secret: vault-tls` annotation to validate the TLS connection in case of a non-Pod resource. For non-Pod resources, the webhook reads this Secret from its own namespace, so copy the Secret there. The address must be on the [allowlist of the webhook](#annotation-limits).

## Request a Vault token

There is a special `vault:login` reference format to request a working Vault token into an environment variable to be later consumed by your application:

```yaml
        env:
        - name: VAULT_TOKEN
          value: vault:login
```

The name of the environment variable must be `VAULT_TOKEN`. This works only in Pods. In Secrets, ConfigMaps, and custom resources, the webhook refuses `vault:login`, and also the paths whose response contains its own token.

## Read a value from Vault

Values starting with `"vault:"` issue a `read` (HTTP GET) request towards the Vault API, this can be also used to request a [dynamic database username/password pair for MySQL](https://developer.hashicorp.com/vault/docs/secrets/databases/mysql-maria#usage):

***NOTE**: This feature takes advantage of secret caching since we need to access the `my-role` endpoint twice, but in the background, it is written only once in Vault:*

```yaml
    env:
    - name: MYSQL_USERNAME
      value: "vault:database/creds/my-role#username"
    - name: MYSQL_PASSWORD
      value: "vault:database/creds/my-role#password"
    - name: REDIS_URI
      value: "redis://${vault:database/creds/my-role#username}:${vault:database/creds/my-role#password}@127.0.0.1:6739"
```

## Write a value into Vault

Values starting with `">>vault:"` issue a `write` (HTTP POST/PUT) request towards the Vault API, some secret engine APIs should be `written` instead of `reading from` like the [Password Generator for HashiCorp Vault](https://github.com/sethvargo/vault-secrets-gen):

```yaml
    env:
    - name: MY_SECRET_PASSWORD
      value: ">>vault:gen/password#value"
```

Or with [Transit Secret Engine](https://developer.hashicorp.com/vault/api-docs/secret/transit#decrypt-data) which is a fairly complex example since we are using templates when rendering the response and send data in the write request as well, the format is: `vault:PATH#KEY_OR_TEMPLATE#DATA`

Example:

```yaml
    env:
    - name: MY_SECRET_PASSWORD
      value: '>>vault:transit/decrypt/mykey#${.plaintext | b64dec}#{"ciphertext":"vault:v1:/DupSiSbX/ATkGmKAmhqD0tvukByrx6gmps7dVI="}'
```

## Templating in values {#templating}

[Templating](https://golang.org/pkg/text/template/) is also supported on the secret sourced from Vault (in the key part, after the first `#`). The available functions depend on the resource:

- In Pods, you can use the same functions as in the Vault configuration and external configuration, including all [the Sprig functions](http://masterminds.github.io/sprig/).
- In Secrets, ConfigMaps, and custom resources, you can use only the Sprig functions that always return the same output for the same input. Since v1.24.0, the following functions are not available: `file`, `blob`, `awskms`, `gcpkms`, `accessor`, `env`, `expandenv`, `getHostByName`, `now`, `date` and its variants, the `rand*` functions, and `uuidv4`.

For example, in a Pod:

```yaml
    env:
    - name: DOCKER_USERNAME
      value: "vault:secret/data/accounts/dockerhub#My username on DockerHub is: ${title .DOCKER_USERNAME}"
```

In this case, an init-container will be injected into the given Pod. This container copies the `vault-env` binary into an in-memory volume and mounts that Volume to every container which has an environment variable definition like that. It also changes the `command` of the container to run `vault-env` instead of your application directly. When `vault-env` starts up, it connects to Vault to checks the environment variables. (By default, `vault-env` uses the [Kubernetes Auth method](https://developer.hashicorp.com/vault/docs/auth/kubernetes), but you can also [configure other authentication methods for the webhook](#webhook-auth).) The variables that have a reference to a value stored in Vault (`vault:secret/....`) are replaced with that value read from the Secret backend. After this, `vault-env` immediately executes (with `syscall.Exec()`) your process with the given arguments, replacing itself with that process (in non-daemon mode).

**If you use references directly in Pods, your secrets stored in Vault do not land in Kubernetes Secrets, thus in etcd.** If the webhook [mutates a Secret, ConfigMap, or custom resource](#mutate-secrets), the value is stored in etcd.

`vault-env` was designed to work in Kubernetes in the first place, but nothing stops you to use it outside Kubernetes as well. It can be configured with the standard Vault client's [environment variables](https://developer.hashicorp.com/vault/docs/commands#environment-variables) (because there is a standard Go Vault client underneath).

Currently, the Kubernetes Service Account-based Vault authentication mechanism is used by `vault-env`, so it requests a Vault token based on the Service Account of the container it is injected into.

- [GCP](https://developer.hashicorp.com/vault/docs/auth/gcp) and general [OIDC/JWT](https://developer.hashicorp.com/vault/docs/auth/jwt) authentication methods are supported as well, see [the GCP example](#webhook-auth).
- Kubernetes [Projected Service Account Tokens](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#service-account-token-volume-projection) work too, as shown in [this example](https://github.com/bank-vaults/vault-operator/blob/main/test/oidc-pod.yaml).

Kubernetes 1.12 introduced a feature called [APIServer dry-run](https://kubernetes.io/blog/2019/01/14/apiserver-dry-run-and-kubectl-diff/) which became beta as of 1.13. This feature requires some changes in webhooks with side effects. Kubernetes calls the Vault mutating admission webhook for dry-run requests as well, and the webhook handles them like any other request. If a Secret, ConfigMap, or custom resource has a `>>vault:` reference, the webhook writes to Vault during a dry run too.

## Mutate data from Vault and replace it in Kubernetes Secret {#mutate-secrets}

You can mutate Secrets (and ConfigMaps) as well if you set annotations and define proper Vault path in the `data` section:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: sample-secret
  annotations:
    vault.security.banzaicloud.io/vault-addr: "https://vault.default.svc.cluster.local:8200"
    vault.security.banzaicloud.io/vault-role: "default"
    vault.security.banzaicloud.io/vault-tls-secret: "vault-tls"
    vault.security.banzaicloud.io/vault-path: "kubernetes"
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: eyJhdXRocyI6eyJodHRwczovL2RvY2tlci5pbyI6eyJ1c2VybmFtZSI6InZhdWx0OnNlY3JldC9kYXRhL2RvY2tlcnJlcG8vI0RPQ0tFUl9SRVBPX1VTRVIiLCJwYXNzd29yZCI6InZhdWx0OnNlY3JldC9kYXRhL2RvY2tlcnJlcG8vI0RPQ0tFUl9SRVBPX1BBU1NXT1JEIiwiYXV0aCI6ImRtRjFiSFE2YzJWamNtVjBMMlJoZEdFdlpHOWphMlZ5Y21Wd2J5OGpSRTlEUzBWU1gxSkZVRTlmVlZORlVqcDJZWFZzZERwelpXTnlaWFF2WkdGMFlTOWtiMk5yWlhKeVpYQnZMeU5FVDBOTFJWSmZVa1ZRVDE5UVFWTlRWMDlTUkE9PSJ9fX0=
```

The address must be on the [allowlist of the webhook](#annotation-limits), and the `vault-tls` Secret must be in the namespace of the webhook.

In the example above the secret type is `kubernetes.io/dockerconfigjson` and the webhook can get credentials from Vault.
The base64 encoded data contain vault path in case of username and password for docker repository and you can create it with commands:

```bash
kubectl create secret docker-registry dockerhub --docker-username="vault:secret/data/dockerrepo#DOCKER_REPO_USER" --docker-password="vault:secret/data/dockerrepo#DOCKER_REPO_PASSWORD"
kubectl annotate secret dockerhub vault.security.banzaicloud.io/vault-addr="https://vault.default.svc.cluster.local:8200"
kubectl annotate secret dockerhub vault.security.banzaicloud.io/vault-role="default"
kubectl annotate secret dockerhub vault.security.banzaicloud.io/vault-tls-secret="vault-tls"
kubectl annotate secret dockerhub vault.security.banzaicloud.io/vault-path="kubernetes"
```

## Use charts without explicit container.command and container.args

The Webhook can determine the container's `ENTRYPOINT` and `CMD` with the help of image metadata queried from the image registry. This data is cached until the webhook Pod is restarted, except for images with the `latest` tag or the `Always` pull policy. If the registry is publicly accessible (without authentication) you don't need to do anything, but if the registry requires authentication the credentials have to be available in the Pod's `imagePullSecrets` section.

Some examples (apply `cr.yaml` from the operator samples first):

```bash
helm upgrade --install mysql stable/mysql \
  --set mysqlRootPassword=vault:secret/data/mysql#MYSQL_ROOT_PASSWORD \
  --set mysqlPassword=vault:secret/data/mysql#MYSQL_PASSWORD \
  --set "podAnnotations.vault\.security\.banzaicloud\.io/vault-addr"=https://vault:8200 \
  --set "podAnnotations.vault\.security\.banzaicloud\.io/vault-tls-secret"=vault-tls
```

## Registry access

You can also specify a default secret being used by the webhook for cases where a pod has no `imagePullSecrets` specified. To make this work you have to set the following environment variables when deploying the vault-secrets-webhook: `DEFAULT_IMAGE_PULL_SECRET`, `DEFAULT_IMAGE_PULL_SECRET_NAMESPACE` and `DEFAULT_IMAGE_PULL_SECRET_SERVICE_ACCOUNT`.

Have a look at the [values.yaml of the vault-secrets-webhook](https://github.com/bank-vaults/vault-secrets-webhook/blob/v{{< param "latest_vault_secrets_webhook" >}}/deploy/charts/vault-secrets-webhook/values.yaml) helm chart to see how this is done.

> Note:
> - If your EC2 nodes have the ECR instance role, the webhook can request an ECR access token through that role automatically, instead of an explicit `imagePullSecret`
> - If your workload is running on GCP nodes, the webhook automatically authenticates to GCR.

Since v1.24.0, the webhook refuses registry lookups to loopback, link-local, and cloud metadata addresses. If your registry is on such an address, set the `REGISTRY_ALLOW_LOCAL_ADDR` environment variable of the webhook to `true`. If a lookup fails, the cause is in the logs of the webhook, not in the admission error.

### Using a private image repository

```bash
# Docker Hub

kubectl create secret docker-registry dockerhub --docker-username=${DOCKER_USERNAME} --docker-password=$DOCKER_PASSWORD

helm upgrade --install mysql stable/mysql --set mysqlRootPassword=vault:secret/data/mysql#MYSQL_ROOT_PASSWORD --set "imagePullSecrets[0].name=dockerhub" --set-string "podAnnotations.vault\.security\.banzaicloud\.io/vault-tls-secret=vault-tls" --set image="private-repo/mysql"

# GCR

kubectl create secret docker-registry gcr \
--docker-server=gcr.io \
--docker-username=_json_key \
--docker-password="$(cat ~/json-key-file.json)"

helm upgrade --install mysql stable/mysql --set mysqlRootPassword=vault:secret/data/mysql#MYSQL_ROOT_PASSWORD --set "imagePullSecrets[0].name=gcr" --set-string "podAnnotations.vault\.security\.banzaicloud\.io/vault-tls-secret=vault-tls" --set image="gcr.io/your-repo/mysql"

# ECR

TOKEN=`aws ecr --region=eu-west-1 get-authorization-token --output text --query authorizationData[].authorizationToken | base64 --decode | cut -d: -f2`

kubectl create secret docker-registry ecr \
 --docker-server=https://171832738826.dkr.ecr.eu-west-1.amazonaws.com \
 --docker-username=AWS \
 --docker-password="${TOKEN}"

 helm upgrade --install mysql stable/mysql --set mysqlRootPassword=vault:secret/data/mysql#MYSQL_ROOT_PASSWORD --set "imagePullSecrets[0].name=ecr" --set-string "podAnnotations.vault\.security\.banzaicloud\.io/vault-tls-secret=vault-tls" --set image="171832738826.dkr.ecr.eu-west-1.amazonaws.com/mysql" --set-string imageTag=5.7
```

## Mount all keys from Vault secret to env {#mount-all-keys}

This feature is very similar to Kubernetes' standard `envFrom:` [construct](https://kubernetes.io/docs/concepts/configuration/secret/#use-case-as-container-environment-variables), but instead of a Kubernetes Secret/ConfigMap, all its keys are mounted from a Vault secret using the webhook and vault-env.

You can set the Vault secret to mount using the `vault.security.banzaicloud.io/vault-env-from-path` annotation.

Compared to the original environment variable definition in the Pod `env` construct, the only difference is that you won't see the actual environment variables in the definition, because they are dynamic, and are based on the contents of the Vault secret's, just like `envFrom:`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-secrets
spec:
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
        vault.security.banzaicloud.io/vault-env-from-path: "secret/data/accounts/aws"
    spec:
      initContainers:
      - name: init-ubuntu
        image: ubuntu
        command: ["sh", "-c", "echo AWS_ACCESS_KEY_ID: $AWS_ACCESS_KEY_ID && echo initContainers ready"]
      containers:
      - name: alpine
        image: alpine
        command: ["sh", "-c", "echo AWS_SECRET_ACCESS_KEY: $AWS_SECRET_ACCESS_KEY && echo going to sleep... && sleep 10000"]
```

Since `vault-env` v1.21.1 (which is the default since `vault-secrets-webhook` v1.21.0) you can specify the version of
the injected Vault secret as well, the format is: `PATH#VERSION`

Example:

```yaml
      annotations:
        vault.security.banzaicloud.io/vault-env-from-path: "secret/data/accounts/aws#1"
```

## Authenticate the webhook to Vault {#webhook-auth}

By default, the webhook uses Kubernetes [ServiceAccount-based authentication](https://developer.hashicorp.com/vault/docs/auth/kubernetes) in Vault. Use the `vault.security.banzaicloud.io/vault-auth-method` annotation to request different authentication types from the following supported types: **"kubernetes", "aws-ec2", "aws-iam", "gcp-gce", "gcp-iam", "jwt", "azure"**.

> Note: GCP IAM authentication (**gcp-iam**) only allows for authentication with the 'default' service account of the caller, and a new token is generated at every request.
> Note: Azure MSI authentication (**azure**) a new token is generated at every request.

The following deployment - if running on a GCP instance - will automatically receive a signed JWT token from the metadata server of the cloud provider, and use it to authenticate against Vault. The same goes for `vault-auth-method: "aws-ec2"`, when running on an EC2 node with the right instance-role.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vault-env-gcp-auth
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: vault-env-gcp-auth
  template:
    metadata:
      labels:
        app.kubernetes.io/name: vault-env-gcp-auth
      annotations:
        # These annotations enable Vault GCP GCE auth, see:
        # https://developer.hashicorp.com/vault/docs/auth/gcp#gce-login
        vault.security.banzaicloud.io/vault-addr: "https://vault:8200"
        vault.security.banzaicloud.io/vault-tls-secret: vault-tls
        vault.security.banzaicloud.io/vault-role: "my-role"
        vault.security.banzaicloud.io/vault-path: "gcp"
        vault.security.banzaicloud.io/vault-auth-method: "gcp-gce"
    spec:
      containers:
        - name: alpine
          image: alpine
          command:
            - "sh"
            - "-c"
            - "echo $MYSQL_PASSWORD && echo going to sleep... && sleep 10000"
          env:
            - name: MYSQL_PASSWORD
              value: vault:secret/data/mysql#MYSQL_PASSWORD
```
