# PRSentry Platform

Deployment setup for [PRSentry](https://github.com/Pratyush10000/prsentry), an AI pull-request reviewer. The app code lives in the `prsentry` repo; this repo holds only how it runs (the usual GitOps split between an app repo and a config repo).

| Folder | What it is |
|---|---|
| [`charts/prsentry`](charts/prsentry) | Helm chart for PRSentry |
| [`argocd`](argocd) | Argo CD install values and the Application that deploys the chart |

## How a change reaches the cluster

```
push to prsentry main
  → CI: tests, then builds the image on an amd64 and an arm64 runner,
        scans each with Trivy and pushes it only if the scan passes,
        then publishes one multi-arch tag ghcr.io/pratyush10000/prsentry:<commit>
  → CI commits that tag to charts/prsentry/values.yaml in this repo
  → Argo CD notices the commit (it checks every 60 s) and rolls out the new pods
```

- **Git is the source of truth.** Argo CD keeps the cluster equal to this repo. A change made by hand (for example `kubectl scale`) is put back within seconds (self-heal), and objects removed from Git are removed from the cluster (prune).
- **Rollback is a Git revert:** `git revert <deploy commit> && git push`, and Argo CD deploys the previous image.
- **Least privilege for CI.** CI writes here with an SSH deploy key that can write to this one repo only. The key is an environment secret of the `production` environment in the app repo, and only jobs on `main` can use that environment, so pull requests never see it. CI never gets credentials for the cluster: Argo CD pulls from Git.
- **Forward only.** Before committing, CI checks that the new commit is newer than the deployed one, so an older CI run can never roll the cluster back by accident.

## The chart

A one-node [k3d](https://k3d.io) cluster (k3s in Docker) runs [`charts/prsentry`](charts/prsentry):

| Component | Kind | Notes |
|---|---|---|
| API | Deployment, 2 replicas | Webhooks, REST API, dashboard. Rolling updates start a new pod before stopping an old one. |
| Worker | Deployment, 1 replica | Runs review jobs from the queue. On shutdown it drains jobs for up to 30 s; Kubernetes waits 40 s before killing it. |
| MongoDB | StatefulSet + volume | Review history. |
| Redis | StatefulSet + volume | Job queue and live-update events. Append-only file on the volume, so queued jobs survive a restart. |
| Ingress | Traefik (built into k3s) | `http://localhost:8080` → API. Answers only for the host name `localhost`. |

Security and reliability choices:

- Every pod runs as a non-root user with a read-only root filesystem, no Linux capabilities, the default seccomp profile and no Kubernetes API token. The namespace enforces the Pod Security "restricted" level, so a pod without these settings is rejected.
- Network policies let only the API and worker pods talk to MongoDB and Redis, which have no passwords.
- The chart never contains secrets. It reads them from a Secret named `prsentry-secrets` that you create, and each pod gets only the keys it uses: the API gets `GITHUB_WEBHOOK_SECRET` and `ADMIN_TOKEN`, the worker gets `GITHUB_TOKEN` and `AI_API_KEY`.
- The API and worker wait for MongoDB and Redis before starting, so a fresh install has no crash-restarts. The API is "ready" only while MongoDB and Redis answer, and is restarted only if it stops answering HTTP itself.
- Updating the app image restarts only the API and worker pods, never the databases.

## Run it

Requirements: Docker Desktop running, Homebrew, git and kubectl.

```bash
brew install k3d helm argocd

k3d cluster create prsentry --servers 1 --agents 0 \
  --api-port 127.0.0.1:6550 -p "127.0.0.1:8080:80@loadbalancer" --wait

kubectl create namespace prsentry
kubectl label namespace prsentry pod-security.kubernetes.io/enforce=restricted

printf 'GITHUB_TOKEN=\nGITHUB_WEBHOOK_SECRET=\nAI_API_KEY=\nADMIN_TOKEN=\n' > .env.k3d
# fill in the four values in .env.k3d, then:
kubectl -n prsentry create secret generic prsentry-secrets --from-env-file=.env.k3d
rm .env.k3d

helm upgrade --install argocd oci://ghcr.io/argoproj/argo-helm/argo-cd --version 10.20.0 \
  -n argocd --create-namespace -f argocd/values.yaml --wait
kubectl apply -f argocd/prsentry.yaml

open http://localhost:8080
```

Argo CD v3.6.3 (chart 10.20.0) runs with Dex, notifications and the ApplicationSet controller turned off, and checks Git every 60 s. The chart's SHA-256 is `1b0a923d9deba35ea51058434c12c102ea03d6b24e6d496bf44f559b0da01dda` if you want to verify a `helm pull` first.

Image tags published by CI from step 3 on have amd64 and arm64 variants. The older tag `51bdaf8…` is amd64-only; to run it on an Apple Silicon Mac, build that commit and load it into the cluster: `git -C ../prsentry archive <tag> | docker build -t ghcr.io/pratyush10000/prsentry:<tag> -` and `k3d image import ghcr.io/pratyush10000/prsentry:<tag> -c prsentry`.

### Argo CD UI

```bash
kubectl -n argocd port-forward svc/argocd-server 8443:443
argocd admin initial-password -n argocd   # user: admin
```

Open https://localhost:8443 (self-signed certificate). After changing the password (`argocd account update-password`), delete the `argocd-initial-admin-secret` Secret. The UI is never exposed outside your Mac.

### Secrets

`.env.k3d` is git-ignored, but delete it once the Secret exists so the tokens don't sit in a file. To change a secret later, write `.env.k3d` again with all four values, then replace the Secret and restart the pods, because they read secrets only when they start:

```bash
kubectl -n prsentry create secret generic prsentry-secrets --from-env-file=.env.k3d \
  --dry-run=client -o yaml | kubectl apply -f -
rm .env.k3d
kubectl -n prsentry rollout restart deploy/prsentry-api deploy/prsentry-worker
```

### CI deploy key (one-time setup)

```bash
d=$(mktemp -d) && ssh-keygen -q -t ed25519 -N '' -C prsentry-ci-deploy -f "$d/key"
gh repo deploy-key add "$d/key.pub" --repo Pratyush10000/prsentry-platform --title 'prsentry CI deploy (write)' --allow-write
gh secret set PLATFORM_DEPLOY_KEY --env production --repo Pratyush10000/prsentry < "$d/key"
rm -rf "$d"
```

The `production` environment in the app repo allows only the `main` branch.

### Webhooks and stopping

GitHub cannot reach `localhost`. To receive real webhooks, forward them from a free [smee.io](https://smee.io) channel: `npx smee-client --url https://smee.io/<channel> --target http://localhost:8080/webhooks/github`.

Stop the cluster when you are done, and start it again later; data on the volumes is kept:

```bash
k3d cluster stop prsentry
k3d cluster start prsentry
```

## Plan

1. Trivy image scan in CI, failing the build on serious findings. Done in the app repo.
2. k3d cluster and Helm chart. Done.
3. Argo CD deploys this repo to the cluster. This step.
4. Prometheus and Grafana dashboards and alerts.
5. Worker autoscaling on queue length with KEDA.
6. Terraform for one-command setup.
7. Load test during a deploy and a pod-deletion test, with numbers.
