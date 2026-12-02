# SlowMill data layer – GitOps

Desired state of the data layer on the university's OKD cluster.
Argo CD reads this repository and applies it. Change Git, not the cluster.

## Structure

- `argocd/` – Argo CD Applications: what to deploy and where.
- `k8s/<component>/base/` – the component, the same in every environment.
- `k8s/<component>/overlays/inholland-okd/<env>/` – differences for the university cluster. Only `dev` is used: dev, test and showcase share one quota.
- `k8s/<component>/overlays/aks/` – placeholder for the advised Azure (AKS) setup.
- `docs/runbooks/` – step-by-step guides for recurring tasks.
- `kustomization.yaml` (root) – lists all Argo CD Applications of this repository.

## Components

- `kafka` – Kafka cluster `event-bus` (Strimzi): one node, controller and broker.
- `kafka-topics` – all Kafka topics of `event-bus`, one file per topic.

Delete order: delete the `kafka-topics-dev` application **before** `kafka-dev`.
The topic operator runs inside the Kafka cluster; without it, KafkaTopics stay in
"Terminating" because their finalizer is never removed.

## How to register an application (Argo CD)

Automatic (desired setup): the Paas points Argo CD to this repository. Argo CD reads
the root `kustomization.yaml`, which lists every file in `argocd/`. To add an
application, add its file to `argocd/` and list it in the root `kustomization.yaml`.

Manual (until the Paas points here): apply the Application yourself. Argo CD needs
read access to this private repository first (see `docs/runbooks/`).

    oc apply -n group7-slowmill-argocd -f argocd/<application>.yaml

## Naming

- File names: lowercase with hyphens (`kafka-cluster.yaml`, `telemetry-v1.yaml`).
- Kafka topic names: dots between levels, hyphens inside a level, version at the
  end (`telemetry.raw.v1`, `external-data.v1`, `telemetry.dlq`).
- Root `kustomization.yaml`: lists all Argo CD Applications in this repository.

## Check before you push

    oc kustomize k8s/<component>/overlays/inholland-okd/dev
    oc apply --dry-run=server -k k8s/<component>/overlays/inholland-okd/dev

The dry run checks the schema and permissions, but not the values inside
`config` (Kafka checks those only after deployment).