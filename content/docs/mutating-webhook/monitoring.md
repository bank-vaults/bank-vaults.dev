---
title: Monitoring the Webhook with Grafana and Prometheus
linktitle: Monitoring
weight: 300
---

To monitor the webhook with Prometheus and Grafana, complete the following steps.

## Prerequisites

- An already deployed and configured mutating webhook. For details, see {{% xref "/docs/mutating-webhook/_index.md" %}}.

## Steps

1. Install the Prometheus Operator Bundle:

    ```bash
    kubectl create -f https://raw.githubusercontent.com/prometheus-operator/prometheus-operator/main/bundle.yaml
    ```

1. Install the webhook with monitoring and Prometheus Operator ServiceMonitor enabled:

    ```bash
    helm upgrade --wait --install vault-secrets-webhook \
        oci://ghcr.io/bank-vaults/helm-charts/vault-secrets-webhook \
        --namespace vault-infra \
        --set metrics.enabled=true \
        --set metrics.serviceMonitor.enabled=true
    ```

1. Create the `prometheus` ServiceAccount and its RBAC resources, as described in the [Prometheus Operator documentation](https://prometheus-operator.dev/docs/platform/platform-guide/).

1. Create a Prometheus instance which monitors the components of Bank-Vaults:

    ```bash
    kubectl apply -f - <<EOF
    apiVersion: monitoring.coreos.com/v1
    kind: Prometheus
    metadata:
      name: prometheus
    spec:
      serviceAccountName: prometheus
      serviceMonitorSelector: {}
      serviceMonitorNamespaceSelector: {}
    EOF
    ```

1. Create a Grafana instance and expose it:

    ```bash
    kubectl create deployment grafana --image grafana/grafana
    kubectl expose deployment grafana --port 3000 --type LoadBalancer
    ```

1. Fetch the external IP address of the Grafana instance, and open it in your browser on port 3000.

    ```bash
    kubectl get service grafana
    ```

1. [Create a Prometheus Data Source](https://prometheus.io/docs/visualization/grafana/#creating-a-prometheus-data-source) in this Grafana instance which grabs data from http://prometheus-operated:9090/.

1. [Import](https://prometheus.io/docs/visualization/grafana/#importing-pre-built-dashboards-from-grafana-com) the [Kubewebhook admission webhook dashboard](https://grafana.com/grafana/dashboards/7088) to Grafana (created by Xabier Larrakoetxea).

1. Select the previously created Data Source to feed this dashboard.
