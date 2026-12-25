# flux-infra

A beginner-friendly, GitOps-managed NGINX deployment for a local Minikube cluster. Kubernetes desired state lives in this repository; Flux continuously reconciles the cluster from the `main` branch.

## Architecture

```text
GitHub repository
        |
        v
Flux source-controller
  Fetches Git content and creates a source artifact
        |
        v
GitRepository resource (flux-system)
        |
        v
Flux kustomize-controller
  Reconciles clusters/minikube
        |
        v
clusters/minikube/apps.yaml
  Defines the Flux Kustomization named nginx
        |
        v
Flux kustomize-controller
  Builds ./apps/nginx and applies its resources
        |
        v
Kubernetes API Server
  +-- Namespace: nginx
  +-- Deployment: nginx (two pods)
  +-- Service: nginx (ClusterIP)
```

The source-controller fetches Git content and makes a revision available as an artifact. The GitRepository describes that source. The kustomize-controller consumes the artifact, builds the cluster-level Kustomize configuration, and applies its resources. The `nginx` Flux Kustomization then instructs that controller to build and reconcile `./apps/nginx`.

## Repository structure

```text
.
├── README.md
├── apps
│   └── nginx
│       ├── deployment.yaml
│       ├── kustomization.yaml
│       ├── namespace.yaml
│       └── service.yaml
└── clusters
    └── minikube
        ├── apps.yaml
        ├── kustomization.yaml
        └── flux-system
            └── kustomization.yaml
```

Flux bootstrap generates and maintains `clusters/minikube/flux-system/gotk-components.yaml` and `gotk-sync.yaml`. Those generated files must not be hand-authored. During the initial bootstrap, `flux-system/kustomization.yaml` references only `gotk-components.yaml`, because bootstrap installs the components before it creates `gotk-sync.yaml`. After bootstrap has generated both files, add `gotk-sync.yaml` to that Kustomize resource list and push the change so Flux also reconciles its sync configuration from Git.

## Prerequisites

- Minikube running and the intended cluster selected in the current kubeconfig context.
- `kubectl` and the Flux v2 CLI installed and available in PowerShell.
- A GitHub repository named `flux-infra`, with the `main` branch, and permission to push to it.
- Git configured locally. GitHub authentication should use your established secure Git/Flux method; do not put a personal access token, password, or other credential in this repository.

This repository does not create cluster infrastructure or install Flux manually. Flux bootstrap installs the controllers in the cluster and commits their generated manifests to GitHub.

## Kustomize file versus Flux Kustomization

A standard `kustomization.yaml` is a Kustomize build configuration. It lists Kubernetes resources in a directory (for example, `apps/nginx/kustomization.yaml` lists the namespace, Deployment, and Service). The cluster root lists `flux-system` and `apps.yaml`; the nested `flux-system` Kustomize configuration lists the bootstrap-generated files.

A Flux `Kustomization` is a Kubernetes custom resource (`kind: Kustomization`, API `kustomize.toolkit.fluxcd.io/v1`) interpreted by Flux's kustomize-controller. It tells Flux which source and path to build, and how often and with what lifecycle policy to reconcile it. `clusters/minikube/apps.yaml` defines this resource for NGINX. Its inclusion by `clusters/minikube/kustomization.yaml` is what causes Flux to create it.

## Bootstrap Flux

Run bootstrap only after the initial repository content has been pushed to GitHub. Replace `GITHUB_USERNAME` with your GitHub account or organization owner:

```powershell
flux bootstrap github `
  --owner=GITHUB_USERNAME `
  --repository=flux-infra `
  --branch=main `
  --path=clusters/minikube `
  --personal
```

Bootstrap uses your configured GitHub authentication, installs Flux controllers into the cluster, and commits the generated Flux manifests and synchronization configuration to the repository. It configures Flux to watch the repository's `main` branch at `clusters/minikube`. The command does not require credentials to be stored in Git.

After bootstrap completes, update the local checkout to obtain Flux's generated files:

```powershell
git pull --ff-only origin main
```

If bootstrap was run from a different checkout or machine, pull the resulting commit here before making further changes. Then add `- ./gotk-sync.yaml` to `clusters/minikube/flux-system/kustomization.yaml`, commit, and push it. Do not replace `gotk-components.yaml` or `gotk-sync.yaml` with manually written manifests.

### Recover from a bootstrap stopped during component installation

If bootstrap committed `gotk-components.yaml` but stopped with an error that `gotk-sync.yaml` is missing, the components commit is still on GitHub. Pull it, ensure `clusters/minikube/flux-system/kustomization.yaml` lists only `gotk-components.yaml`, push that correction, and rerun the same bootstrap command. Bootstrap can then install the components and generate the sync file. Once the command completes, pull its generated files and add `gotk-sync.yaml` to the Kustomize resource list as described above.

### What bootstrap creates

- **`flux-system` namespace:** isolates Flux's controllers and their source/reconciliation resources from application namespaces.
- **`gotk-components.yaml`:** generated Kubernetes resources for the Flux controllers and supporting components, such as source-controller and kustomize-controller. Its exact contents are maintained by Flux.
- **`gotk-sync.yaml`:** generated synchronization configuration, including a `GitRepository` source named `flux-system` and a Flux `Kustomization` that points at `clusters/minikube`.
- **GitRepository:** tells source-controller which Git repository, branch, and authentication configuration to fetch. source-controller produces an artifact from the fetched revision.
- **Flux Kustomization:** tells kustomize-controller which path in a source artifact to build and reconcile.

The nested `clusters/minikube/flux-system/kustomization.yaml` includes the generated components and, after bootstrap completes, the generated sync resources. The cluster-root Kustomize configuration includes that directory along with `apps.yaml`. This keeps Flux's own installation and sync configuration declarative and version-controlled: Flux reconciles its controller manifests from Git as well as managing application state from Git.

## NGINX reconciliation settings

`clusters/minikube/apps.yaml` defines the Flux Kustomization named `nginx` in `flux-system`:

- **`sourceRef`:** uses the `GitRepository` named `flux-system` in the same namespace (the default namespace for a source reference is the Kustomization's namespace). That is the Git artifact Flux will build.
- **`path`:** `./apps/nginx`, relative to the source artifact root; it resolves to a directory with a standard `kustomization.yaml`.
- **`interval`:** checks/reconciles on a one-minute interval.
- **`prune`:** removes resources previously managed by this Kustomization if they are removed from its rendered configuration.
- **`wait`:** waits for reconciled resources to become ready before reporting success.
- **`timeout`:** allows up to two minutes for an individual reconciliation to complete.

The NGINX Kustomize directory includes `namespace.yaml`, so the `nginx` namespace is declaratively managed alongside its application resources. The Kubernetes Deployment and Service specify that namespace; no manual namespace creation or application `kubectl apply` is needed.

## Deploy NGINX by pushing to GitHub

1. Make a change to the declarative files in `apps/nginx` or the cluster configuration.
2. Commit and push to `main` (PowerShell commands are shown below).
3. source-controller detects/fetches the changed Git revision and publishes its artifact.
4. kustomize-controller builds `clusters/minikube`, applies `apps.yaml`, then builds and reconciles `./apps/nginx`.
5. Kubernetes creates or updates the namespace, Deployment, and Service. Flux reports the reconciliation status.

Flux continuously reconciles; a manual reconcile command is only needed to request an immediate check, not to apply manifests yourself.

## Verify reconciliation and workload

Run these commands in PowerShell:

```powershell
flux check
flux get sources git -A
flux get kustomizations -A
kubectl get pods -n flux-system
kubectl get pods -n nginx
kubectl get svc -n nginx
```

- `flux check` checks Flux CLI/controller health and compatibility.
- `flux get sources git -A` lists GitRepository sources across namespaces and their fetch status.
- `flux get kustomizations -A` lists Flux Kustomizations and their reconciliation/readiness status.
- `kubectl get pods -n flux-system` shows Flux controller pods.
- `kubectl get pods -n nginx` shows the NGINX pods and their status.
- `kubectl get svc -n nginx` shows the internal NGINX Service.

Expect the `flux-system` source and root Kustomization to be ready, the `nginx` Kustomization to report ready, and two NGINX pods to become ready.

## Access NGINX locally

The Service is `ClusterIP`, which keeps it reachable inside the cluster without exposing it through a node port or external load balancer. Forward a local port to the Service:

```powershell
kubectl port-forward -n nginx svc/nginx 8080:80
```

Keep that command running, then open <http://localhost:8080> in a browser. Stop port-forwarding with `Ctrl+C`.

## Troubleshooting

```powershell
flux logs --all-namespaces --level=error
flux reconcile source git flux-system -n flux-system
flux reconcile kustomization flux-system -n flux-system --with-source
flux reconcile kustomization nginx -n flux-system --with-source
kubectl describe kustomization nginx -n flux-system
kubectl get events -n nginx --sort-by=.metadata.creationTimestamp
```

- `flux logs --all-namespaces --level=error` displays Flux controller errors.
- `flux reconcile source git flux-system -n flux-system` requests an immediate Git fetch for the source.
- `flux reconcile kustomization flux-system -n flux-system --with-source` requests a reconciliation of the bootstrap/root sync after refreshing its source.
- `flux reconcile kustomization nginx -n flux-system --with-source` requests an immediate NGINX reconciliation and source refresh.
- `kubectl describe kustomization nginx -n flux-system` shows the Flux custom resource details, conditions, and recent events.
- `kubectl get events -n nginx --sort-by=.metadata.creationTimestamp` lists namespace events in time order; useful for scheduling, image-pull, and readiness issues.

Also check that the current kube context points to Minikube, `flux-system` has a ready Git source, GitHub is reachable using the configured authentication, and the pushed branch is `main`. If a YAML or Kustomize build fails, check indentation, resource paths, and that bootstrap-generated files exist after bootstrap.

## Delete NGINX through GitOps

To remove the NGINX application while keeping Flux installed, remove `./apps.yaml` from `clusters/minikube/kustomization.yaml` and commit/push that change. The cluster-root Flux Kustomization will prune the `nginx` Flux Kustomization; its `prune: true` policy then removes its managed Namespace, Deployment, and Service. Do not manually delete the workload with `kubectl`.

## Useful commands

```powershell
flux get all -A
flux get sources all -A
kubectl get all -n nginx
kubectl describe deployment nginx -n nginx
```

- `flux get all -A` summarizes Flux sources and Kustomizations across namespaces.
- `flux get sources all -A` lists Flux source objects and their status.
- `kubectl get all -n nginx` summarizes namespaced workload and Service resources.
- `kubectl describe deployment nginx -n nginx` shows rollout details, conditions, and related events.

## Commit and push (PowerShell)

After reviewing the changes, run:

```powershell
git add README.md clusters/minikube apps/nginx
git commit -m "Add GitOps-managed NGINX for Minikube"
git push origin main
```

Run bootstrap separately as described above; it generates and pushes its own controller/sync manifests. Pull that generated commit into this checkout afterward.
