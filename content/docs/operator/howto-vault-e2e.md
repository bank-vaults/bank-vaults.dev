---
title: Running Vault with external end to end encryption
linktitle: External encryption
weight: 10
---

This document assumes you have a working Kubernetes cluster which has a:

- Working install of Vault.
- That you have a working knowledge of Kubernetes.
- A working install of helm
- A working knowledge of Kubernetes ingress
- A valid external (www.example.com) SSL certificate, verified by your provider as a Kubernetes secret.

## Background

The bank-vaults operator takes care of creating and maintaining internal cluster communications but if you wish to use your vault install
outside of your Kubernetes cluster what is the best way to maintain a secure state. Creating a standard Ingress object will reverse proxy
these requests to your vault instance but this is a hand off between the external SSL connection and the internal one. This might not be acceptable
under some circumstances, for example, if you have to adhere to strict security standards.

## Workflow

Here we will create a separate TCP listener for vault using a custom SSL certificate on an external domain of your choosing. We will then
install a unique ingress-nginx controller allowing SSL pass through. SSL Pass through comes with a performance hit, so you would not use this
on a production website or ingress-controller that has a lot of traffic.

## Install

### ingress-nginx

> Note: The ingress-nginx project is [retired](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) and does not get security fixes anymore. For new deployments, use an ingress controller that is maintained and supports TLS passthrough. The following example shows the settings for ingress-nginx.

values.yaml

```yaml
controller:
  electionID: vault-ingress-controller-leader
  ingressClass: nginx-vault
  extraArgs:
    enable-ssl-passthrough:
  publishService:
    enabled: true
  scope:
    enabled: true
  replicaCount: 2
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
          - key: app.kubernetes.io/instance
            operator: In
            values: ["vault-ingress"]
        topologyKey: kubernetes.io/hostname
```

### Install ingress-nginx via helm

Because of the `scope` setting, the controller watches only its own namespace, so install it into the namespace of Vault:

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install vault-ingress ingress-nginx/ingress-nginx --namespace secrets -f values.yaml
```

## Configuration

### SSL Secret example:

```yaml
apiVersion: v1
data:
  tls.crt: LS0tLS1......=
  tls.key: LS0tLS.......==
kind: Secret
metadata:
  labels:
    ssl: "true"
    tls: "true"
  name: wildcard.example.com
type: Opaque
```

### CR Vault Config:

```yaml
---
apiVersion: "vault.banzaicloud.com/v1alpha1"
kind: "Vault"
metadata:
  name: "vault"
  namespace: secrets
spec:
  size: 3
  image: hashicorp/vault:2.0.1

  # This ServiceAccount must have permission to manage Secrets in the namespace of Vault
  serviceAccount: vault

  volumeClaimTemplates:
    - metadata:
        name: vault-raft
      spec:
        accessModes:
          - ReadWriteOnce
        volumeMode: Filesystem
        resources:
          requests:
            storage: 1Gi

  # A YAML representation of a final vault config file.
  # See https://developer.hashicorp.com/vault/docs/configuration for more information.
  config:
    disable_mlock: true
    storage:
      raft:
        path: "/vault/file"
    listener:
      - tcp:
          address: "0.0.0.0:8200"
          tls_cert_file: /vault/tls/server.crt
          tls_key_file: /vault/tls/server.key
      - tcp:
          address: "0.0.0.0:8300"
          tls_cert_file: /etc/ingress-tls/tls.crt
          tls_key_file: /etc/ingress-tls/tls.key
    api_addr: https://vault.secrets:8200
    cluster_addr: "https://${.Env.POD_NAME}:8201"
    ui: true
```

### CR Service:

```yaml
  # Specify the Service's type where the Vault Service is exposed
  serviceType: ClusterIP
  servicePorts:
    api-port: 8200
    cluster-port: 8201
    ext-api-port: 8300
    ext-clu-port: 8301
```

### Mount the secret into your vault pod

```yaml
  volumes:
    - name: wildcard-ssl
      secret:
        defaultMode: 420
        secretName: wildcard.example.com

  volumeMounts:
    - name: vault-raft
      mountPath: /vault/file
    - name: wildcard-ssl
      mountPath: /etc/ingress-tls
```

### CR Ingress:

```yaml
  # Request an Ingress controller with the default configuration
  ingress:
    annotations:
      kubernetes.io/ingress.allow-http: "false"
      kubernetes.io/ingress.class: "nginx-vault"
      nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
      nginx.ingress.kubernetes.io/ssl-passthrough: "true"
      nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
      nginx.ingress.kubernetes.io/whitelist-source-range: "127.0.0.1"

    spec:
      rules:
        - host: vault.example.com
          http:
            paths:
              - path: /
                pathType: Prefix
                backend:
                  service:
                    name: vault
                    port:
                      number: 8300
```
