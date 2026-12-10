# Data layer – GitOps

Desired state of the data layer on the university's OKD cluster.
Argo CD reads this repository and applies it. Change Git, not the cluster.

This repository is public: Argo CD reads it without a token.

## Structure

- `argocd/` – Argo CD Applications: what to deploy and where.
- `k8s/<component>/base/` – the component, the same in every environment.
- `k8s/<component>/overlays/inholland-okd/<env>/` – differences for the university cluster. Only `dev` is used: dev, test and showcase share one quota.
- `k8s/<component>/overlays/aks/` – placeholder for the advised Azure (AKS) setup.
- `kustomization.yaml` (root) – lists all Argo CD Applications of this repository.

## Components

- `kafka` – Kafka cluster `event-bus` (Strimzi): one node, controller and broker.
- `kafka-topics` – all Kafka topics of `event-bus`, one file per topic.
- `plc-adapter` – the PLC adapter.
- `normaliser` – the normaliser.
- `external-data-connector` – the external data connector.
- `api-gateway` – the API gateway.
- `live-data-service` – the live data service.

Delete order: delete the `kafka-topics-dev` application **before** `kafka-dev`.
The topic operator runs inside the Kafka cluster; without it, KafkaTopics stay in
"Terminating" because their finalizer is never removed.

## Kafka access

Every allowed client (slowmill teams) can read and write all topics, and create or delete topics.
New topics: pull request to `k8s/kafka-topics/`, never through the Kafka Admin API.

## How to register an application (Argo CD)

Desired setup: the Paas points Argo CD to this repository. Argo CD reads the root
`kustomization.yaml`, which lists every file in `argocd/`. To add an application,
add its file to `argocd/` and list it in the root `kustomization.yaml`.

## Naming

- File names: lowercase with hyphens (`kafka-cluster.yaml`, `telemetry-v1.yaml`).
- Kafka topic names: dots between levels, hyphens inside a level, version at the
  end (`telemetry.raw.v1`, `external-data.v1`, `telemetry.dlq`).

## Check before you push

    oc kustomize k8s/<component>/overlays/inholland-okd/dev
    oc apply --dry-run=server -k k8s/<component>/overlays/inholland-okd/dev

The dry run checks the schema and permissions, but not the values inside
`config` (Kafka checks those only after deployment). Never run `oc apply` on `k8s/` without `--dry-run`.

## CI
`.github/workflows/validate-manifests.yml` runs on every pull request and on `main`:

It catches unknown or misplaced fields, It does not check permissions, quotas or immutable fields: keep running `oc apply --dry-run=server` before a PR.