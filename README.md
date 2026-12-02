# SlowMill data layer – GitOps

Desired state of the data layer on the school's OKD cluster.
Argo CD reads this repository and applies it. Change Git, not the cluster.

## Structure

- `argocd/` – Argo CD Applications: what to deploy and where.
- `k8s/<component>/base/` – the component, the same in every environment.
- `k8s/<component>/overlays/inholland-okd/<env>/` – differences for the school cluster (dev, test, showcase).
- `k8s/<component>/overlays/aks/` – placeholder for the advised Azure (AKS) setup.
- `docs/runbooks/` – step-by-step guides for recurring tasks.

## How to register an application (Argo CD)

Automatic (target setup): the Paas points Argo CD to this repository. Argo CD reads
the root `kustomization.yaml`, which lists every file in `argocd/`. To add an
application, add its file to `argocd/` and list it in the root `kustomization.yaml`.

Manual (until the Paas points here): apply the Application yourself.

    oc apply -n group7-slowmill-argocd -f argocd/<application>.yaml
