# Local Kubernetes deployment

The kind cluster has one control-plane node and two workers. The Deployment
starts three Gradebook Pods, with a preference for spreading them across nodes.
The Service selects ready Pods with the label `app: gradebook` and maps its
port 80 to app port 8000. kind forwards localhost port 30080 to the NodePort.

This stage demonstrates scheduling, probes, and deployment mechanics with
in-memory storage. Each Pod has its own empty repository. Shared Gradebook
records and login across replicas require PostgreSQL and a shared signing key.

## Create the cluster

Keep Docker Desktop running. From the repository root in PowerShell:

```powershell
kind create cluster --name gradebook --config k8s/kind/cluster.yaml --wait 180s
kubectl --context kind-gradebook get nodes -o wide
```

Expect three Ready nodes. The cluster definition is read by kind. Kubernetes
resources are kept separately under `k8s/manifests`.

## Deploy the app

```powershell
docker build -t gradebook:k8s-v1 .
kind load docker-image gradebook:k8s-v1 --name gradebook
kubectl --context kind-gradebook apply -f k8s/manifests/namespace.yaml
kubectl --context kind-gradebook apply -f k8s/manifests/
kubectl --context kind-gradebook -n gradebook rollout status deployment/gradebook --timeout=180s
kubectl --context kind-gradebook -n gradebook get pods -o wide
Invoke-RestMethod http://127.0.0.1:30080/health
Invoke-RestMethod http://127.0.0.1:30080/ready
```

Building refreshes the app image. Loading copies it into the kind nodes'
container runtimes. The explicit pull policy uses that local image.
Applying the namespace first ensures it exists before the namespaced resources.
Expect three Running Pods, each Ready 1/1. Health reports `k8s-v1`.
The owner initially deployed two replicas, demonstrated Pod replacement, then
scaled to three. The manifest now preserves that desired count.

## Rolling-update demonstration

Build and load a separately tagged image with a version label:

```powershell
docker build --label org.opencontainers.image.version=k8s-v2 -t gradebook:k8s-v2 .
kind load docker-image gradebook:k8s-v2 --name gradebook
```

The application code is the same in this demonstration image. Its image label
identifies the demo version. The rollout patch changes the image reference
and sets `APP_VERSION=k8s-v2` in the Pod template as one update. Start continuous
HTTP checks in another terminal before applying it:

```powershell
kubectl --context kind-gradebook -n gradebook patch deployment gradebook --type strategic --patch-file k8s/rollout/v2-patch.yaml
kubectl --context kind-gradebook -n gradebook rollout status deployment/gradebook --timeout=180s
Invoke-RestMethod http://127.0.0.1:30080/health
```

The health response should report `k8s-v2`. Continuous HTTP requests through
NodePort supply availability evidence during the rollout.

## Roll back the demo

```powershell
kubectl --context kind-gradebook -n gradebook rollout history deployment/gradebook
kubectl --context kind-gradebook -n gradebook rollout undo deployment/gradebook
kubectl --context kind-gradebook -n gradebook rollout status deployment/gradebook --timeout=180s
Invoke-RestMethod http://127.0.0.1:30080/health
kubectl --context kind-gradebook -n gradebook get pods -o wide
```

Undo restores the previous Pod template, including the original image and
version settings. Expect three ready Pods and `k8s-v1` in the health response.
The base manifests already describe this version with three replicas.
After verifying rollback, reapply `k8s/manifests/` to synchronize the
last-applied configuration with the base manifests.

The [evidence index](../docs/evidence/README.md) links scaling, rollout HTTP
requests, and rollback output. These paths correspond to the course's
`protokoll-scale.txt`, `protokoll-rollout.txt`, and `protokoll-rollback.txt`.

## Health and update policy

Liveness calls `/health` after five seconds and then every ten seconds.
Three failed checks trigger a restart. Readiness calls `/ready` after three
seconds and then every five seconds. An unready Pod stops receiving regular
Service traffic. Both probes have a two-second timeout.

The update policy allows one additional Pod and zero unavailable replicas.
New Pods must remain ready for five seconds before they count as available.
Availability during a real update must still be checked with continuous requests.

The runtime uses UID/GID 10001, matching the Docker image, with a read-only
root filesystem and a writable temporary volume for Gunicorn. Requests and
limits bound the resources used by each Pod.

### Why readiness matters during an update

A running process may still be initializing or waiting for a dependency.
Readiness checks whether it can serve requests. Kubernetes sends regular
Service traffic only to ready endpoints. Our readiness probe calls `/ready`
every five seconds, starting after three seconds. The app's in-memory backend
is ready immediately, while a configured PostgreSQL backend checks connectivity.

During a rolling update, `maxUnavailable: 0` keeps the desired number of
available replicas as Kubernetes replaces the old Pods. `maxSurge: 1` allows
one extra Pod to start before an old one is removed. A new Pod must remain
ready for five seconds before counting as available. This combines replacement
capacity with a check that the new instance can receive traffic.

Liveness answers a different operational question. Our `/health` endpoint
checks that the app responds independently of PostgreSQL. If liveness depended
on the database, a database outage could restart every otherwise functioning
app Pod. Readiness instead removes affected instances from normal traffic.

The owner recorded 120 successful HTTP requests through NodePort during the
demonstration update. That is evidence for the observed interval. Readiness
and the update policy still depend on working endpoints and sufficient cluster
capacity during future updates.
