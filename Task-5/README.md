# Task 5: Health Checks, Zero-Downtime Releases & GitOps with Argo CD

The Task 3 Helm chart taken to production: probes, a rolling update that never drops below 2 ready Pods, a PodDisruptionBudget, and Argo CD deploying the chart from Git.

**GitOps repository:** [github.com/AyaHamdy/webapp-gitops](https://github.com/AyaHamdy/webapp-gitops)

Git push -> Argo CD (inside the cluster) pulls the chart -> applies it to `webapp-stack`
A manual change in the cluster is reverted; `git revert` is the rollback

## Environment

- minikube, 3 nodes, Docker driver, Calico CNI, Ingress Controller (from Task 3)
- Namespace `webapp-stack`
- Images `webapp-api:task3`, `webapp-api:task5`, `webapp-mysql:task3`
- Argo CD chart `argo/argo-cd` version `10.20.12`, namespace and release `argocd`

## Structure

| Path | Purpose |
|---|---|
| `chart-changes/charts/webapp-stack/` | the chart files I changed or added (full chart in the GitOps repo) |
| `chart-changes/environments/dev/values.yaml` | the dev values (only what differs) |
| `chart-changes/argocd/application.yaml` | the Argo CD Application `webapp` |
| `screenshots/` | proof for each step |

## What changed in the chart

| File | Change |
|---|---|
| `values.yaml` | `app.readinessPath: /ready`, `app.pdb.minAvailable: 1` |
| `06-webapp.yaml` | startup (`/health`, 2 s × 30), liveness (`/health`, 10 s × 3), readiness (`{{ .Values.app.readinessPath }}`, 5 s × 2); `RollingUpdate` with `maxSurge: 1`, `maxUnavailable: 0`; `terminationGracePeriodSeconds: 30`; `preStop: sleep 5`; env `APP_VERSION` from the image tag |
| `04-mysql-write.yaml`, `05-mysql-read.yaml` | startup (`mysqladmin ping`, 5 s × 36), liveness (`mysqladmin ping`), readiness (`SELECT 1`), all `exec` through `sh -c` so `$MYSQL_ROOT_PASSWORD` is read from the Secret |
| `pdb.yaml` | new: PodDisruptionBudget `webapp-api`, `minAvailable` from values |

## Steps

### 1. Cluster and images

```bash
minikube start
kubectl config use-context minikube
docker build -t webapp-api:task5 ./webapp       # from task-session-5/
minikube image load webapp-api:task5
minikube image ls | grep webapp
```

### 2. Probes, zero-downtime settings and PDB

```bash
helm lint webapp-stack
helm template webapp webapp-stack -n webapp-stack | grep -E "kind:|Probe|preStop|maxSurge|minAvailable"
```

![helm template](screenshots/01-helm-template.png)

### 3. GitOps repository

```bash
git init -b main
git add . && git commit -m "webapp-stack chart, dev on task3"
git remote add origin git@github.com:AyaHamdy/webapp-gitops.git
git push -u origin main
```

`environments/dev/values.yaml` started on `tag: task3` with `readinessPath: /health`, because the task3 image has no `/ready`.

### 4. Hand over from Helm to Argo CD

```bash
helm uninstall webapp -n webapp-stack
kubectl get all -n webapp-stack                           # empty
minikube ssh -n minikube-m02 -- ls /data/webapp-mysql     # read  write (data kept)

helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd -n argocd --create-namespace --version 10.20.12
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

Argo CD UI on port 8443, because 8080 is used by the Ingress port-forward.

### 5. The Application

```bash
kubectl apply -f argocd/application.yaml       # the last kubectl apply for the app
kubectl get application webapp -n argocd       # Synced, Healthy
```

`repoURL` uses https (public repo, no credentials), and `valueFiles` is relative to the chart folder (`../../environments/dev/values.yaml`).

The Application went from `OutOfSync / Missing` to `Synced / Healthy` while MySQL started:

![application sync](screenshots/02a-application-sync.png)
![argo cd](screenshots/02-argocd-synced-healthy.png)

### 6. Release task5 through Git

`environments/dev/values.yaml`: `tag: task5`, `readinessPath: /ready`, commit and push, then refresh:

```bash
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
```

The loop shows `task3`, a few mixed lines while old and new Pods both serve traffic, then only `task5`, and no `FAILED` line.

![release loop](screenshots/03-release-loop.png)

### 7. Self-heal

```bash
kubectl scale deploy webapp-api -n webapp-stack --replicas=5
kubectl get deploy webapp-api -n webapp-stack -w
```

`2/5` for less than a second, then Argo CD puts it back to `2/2`.

![self heal](screenshots/04-self-heal.png)

### 8. Rollback with git revert

```bash
git revert --no-edit HEAD && git push
git log --oneline
```

Back to `task3`; the release and its revert are both commits. Kubernetes reused the old ReplicaSet (same Pod hash `b4c879b87`). Then task5 was released again by reverting the revert.

![git revert](screenshots/05-git-revert.png)

### 9. Drain a node

`webapp-api` ran on `minikube-m02` and `minikube-m03`. I drained `minikube-m03` (not `m02`, where the MySQL data is pinned):

![pods before drain](screenshots/06a-pods-before-drain.png)

```bash
kubectl get pdb webapp-api -n webapp-stack       # ALLOWED DISRUPTIONS 1
kubectl drain minikube-m03 --ignore-daemonsets --delete-emptydir-data
kubectl get pods -n webapp-stack -l app=webapp-api -o wide
kubectl uncordon minikube-m03
```

The evicted Pod came back on `minikube` in 11 seconds, and the curl loop kept running with no `FAILED` line during the drain. The drain also moved three Argo CD Pods, which restarted on other nodes.

![drain](screenshots/06-drain.png)

## Verification

| # | Check | Result |
|---|---|---|
| 1 | Argo CD Pods | all 7 Running |
| 2 | Application | Synced, Healthy |
| 3 | `helm list -n webapp-stack` | empty |
| 4 | App probes | `/ready /health` |
| 5 | MySQL probes | Liveness, Readiness, Startup, all exec |
| 6 | Rollout | `maxSurge: 1`, `maxUnavailable: 0` |
| 7 | preStop | `["sleep","5"]` |
| 8 | `/ready` | `{"status":"ready"}` |
| 9 | Version | `task5` |
| 10 | Zero downtime | no `FAILED` line during the release |
| 11 | Self-heal | back to 2/2 |
| 12 | Rollback in Git | release commit and its `Revert` commit |
| 13 | PDB | MIN AVAILABLE 1, ALLOWED DISRUPTIONS 1 |
| 14 | Drain | no `FAILED` line during the drain; all nodes Ready, none SchedulingDisabled |
| 15 | Data kept | the Task 3 messages (`hello` from `student`) are still there |

![verify](screenshots/07-verify.png)

## Problems I faced

1. **YAML indentation on paste.** My editor added spaces when I pasted the probes, so `livenessProbe` ended up inside `startupProbe`. The three probes must start at the same column as `env:`.
2. **`Repository not found` on the first push.** The GitHub repository did not exist yet. After creating it (public, empty), `git push -u origin main` worked without redoing the commit.
3. **Port 8080 used twice.** The Argo CD notes suggest port-forwarding to 8080, but the Ingress uses 8080 for the curl loop, so Argo CD runs on 8443.
4. **Pods not ready after `minikube start`.** After the restart, MySQL and one app Pod were `0/1` for about a minute; they became ready on their own.

## What I learned

- Liveness asks "is it alive?" (restart), readiness asks "can it take traffic?" (removed from the Service), startup holds both back while the app boots. Never check the database in liveness.
- `maxSurge: 1` with `maxUnavailable: 0` and a readiness probe that checks MySQL is what makes the release zero-downtime; `preStop: sleep 5` covers the moment the Ingress still sends traffic to a stopping Pod.
- A PDB protects against voluntary disruptions such as a drain, not against a node crash.
- With Argo CD, Git is the source of truth: a push is a release, `git revert` is a rollback, and manual changes are reverted by self-heal.
