# Data layer – GitOps

Desired state of the data layer on the university's OKD cluster.
Argo CD reads this repository and applies it. Change Git, not the cluster.

This repository is public: Argo CD reads it without a token.

## Structure

- `kustomization.yaml` (root) – read by the Paas application `paas-bootstrap`; lists the Argo CD Applications in `argocd/`.
- `argocd/` – Argo CD Applications: one per namespace (today only `group7-slowmill-dev`).
- `envs/inholland-okd/<env>/` – everything deployed to one namespace: a list of component overlays. The Application of that namespace points here.
- `k8s/<component>/base/` – the component, the same in every environment.
- `k8s/<component>/overlays/inholland-okd/<env>/` – differences for the university cluster, including the image tag (`newTag`). Only `dev` is used: dev, test and showcase share one quota.
- `k8s/<component>/overlays/aks/` – placeholder for the advised Azure (AKS) setup.

## Components

All components are listed in `envs/inholland-okd/dev/kustomization.yaml`.

- `kafka` – Kafka cluster `event-bus` (Strimzi): one node, controller and broker.
- `kafka-topics` – all Kafka topics of `event-bus`, one file per topic.
- `kafka-ui` – the Kafka UI.
- `plc-adapter` – the PLC adapter.
- `normaliser` – the normaliser.
- `external-data-connector` – the external data connector.
- `api-gateway` – the API gateway.
- `live-data-service` – the live data service.
- `azurite` – the Azurite blob storage emulator.
-  `network-policies` – by default, nobody can connect to a pod.

## How deployment works (Argo CD)

1. `paas-bootstrap` (managed by the teacher) reads the root `kustomization.yaml` and creates the Applications in `argocd/`.
2. `group7-slowmill-dev` reads `envs/inholland-okd/dev` and deploys everything in it to the namespace `group7-slowmill-dev`.
3. A merge to `main` is deployed automatically within a few minutes. Never run `oc apply` without `--dry-run` for this repository: change Git.

- Add a component: create `k8s/<component>/` and add its overlay to `envs/inholland-okd/dev/kustomization.yaml`.
- Use another namespace (test, showcase): create `envs/inholland-okd/<env>/`, add one Application to `argocd/` and list it in the root `kustomization.yaml`.
- The Applications have no `resources-finalizer`: deleting an Application leaves its objects running.
- Removing a line from `envs/inholland-okd/dev/kustomization.yaml` deletes that component from the cluster (prune).

Removing Kafka: remove `kafka-topics` first (one pull request), then `kafka` (next pull request).
The topic operator runs inside the Kafka cluster; without it, KafkaTopics stay in
"Terminating" because their finalizer is never removed.

## Kafka access

Every allowed client (slowmill teams) can read and write all topics, and create or delete topics.
New topics: pull request to `k8s/kafka-topics/`, never through the Kafka Admin API.

## Naming

- File names: lowercase with hyphens (`kafka-cluster.yaml`, `telemetry-v1.yaml`).
- Kafka topic names: dots between levels, hyphens inside a level, version at the
  end (`telemetry.raw.v1`, `external-data.v1`, `telemetry.dlq`).

## Check before you push

    oc kustomize envs/inholland-okd/dev
    oc apply --dry-run=server -k envs/inholland-okd/dev

The dry run checks the schema and permissions, but not the values inside
`config` (Kafka checks those only after deployment).

## CI

`.github/workflows/validate-manifests.yml` runs on every pull request and on `main`.
It runs kubeconform on every component overlay, every `envs/` folder and the root.
It catches unknown or misplaced fields. It does not check permissions, quotas or
immutable fields: keep running `oc apply --dry-run=server` before a pull request.