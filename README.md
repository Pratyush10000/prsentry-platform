# PRSentry Platform

Deployment setup for [PRSentry](https://github.com/Pratyush10000/prsentry), an AI pull-request reviewer. The app code lives in the `prsentry` repo; this repo holds only how it runs (the usual GitOps split between an app repo and a config repo).

| Path | What it is | Applied by |
|---|---|---|
| [`charts/prsentry`](charts/prsentry) | Helm chart for PRSentry | Argo CD, automatically |
| [`argocd/values.yaml`](argocd/values.yaml) | Settings for installing Argo CD itself | You, with `helm upgrade` |
| [`argocd/project.yaml`](argocd/project.yaml) | AppProject that limits what Argo CD may deploy for PRSentry | You, with `kubectl apply` |
| [`argocd/prsentry.yaml`](argocd/prsentry.yaml) | The Application: which path to deploy, where, and how | You, with `kubectl apply` |

## How a change reaches the cluster

```
push to prsentry main
  → CI: tests, then builds the image on an amd64 and an arm64 runner,
        scans each with Trivy and pushes it only if the scan passes,
        then publishes one multi-arch tag ghcr.io/pratyush10000/prsentry:<commit>
  → CI commits that tag to charts/prsentry/values.yaml in this repo
  → Argo CD picks up the commit (usually within 1-2 minutes) and rolls out the new pods
```

- **Git is the source of truth for the app.** Argo CD keeps everything rendered from `charts/prsentry` equal to the cluster. A change made by hand (for example `kubectl scale`, or deleting a NetworkPolicy) is put back within seconds (self-heal), and objects removed from the chart are removed from the cluster (prune). The files in `argocd/` set up Argo CD itself and are applied by hand: after editing them, run the `helm upgrade` and `kubectl apply` commands from "Run it" again.
- **Detection time.** Argo CD compares Git with the cluster every 60 s and caches the branch head for the same time, so a new commit is usually picked up within 1-2 minutes (measured: 17 to 102 s). GitHub can't send it a webhook because the cluster runs on a laptop.
- **Rollback is a Git revert:** `git revert <deploy commit> && git push`, and Argo CD deploys the previous image. That lasts until the next deploy from the app repo, so also revert or fix the bad commit in `prsentry`.
- **What CI can do.** CI never gets credentials for the cluster; Argo CD pulls from Git. CI writes here with an SSH deploy key that works for this one repo only. The key is an environment secret of the `production` environment in the app repo, and only jobs on `main` can use that environment, so pull requests never see it. If the key ever leaked, whoever held it could change this repo, and Argo CD would deploy what it finds under `charts/prsentry`. The `prsentry` AppProject limits that to this repo and the `prsentry` namespace: Argo CD refuses any other namespace and any cluster-wide object except the Namespace itself.
- **Forward only.** Before committing, CI checks that the new app commit is newer than the deployed one, so an older CI run can never roll the cluster back by accident. If the deployed commit is no longer in the app's history (for example after a history rewrite), the deploy job fails loudly instead of skipping.
- **Namespace security label.** Argo CD creates the `prsentry` namespace if needed and sets `pod-security.kubernetes.io/enforce=restricted` on every sync. It doesn't watch that label between syncs.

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

1. Create the cluster and the namespace:

   ```bash
   brew install k3d helm argocd
   git clone https://github.com/Pratyush10000/prsentry-platform.git && cd prsentry-platform

   k3d cluster create prsentry --servers 1 --agents 0 \
     --api-port 127.0.0.1:6550 -p "127.0.0.1:8080:80@loadbalancer" --wait

   kubectl create namespace prsentry
   kubectl label namespace prsentry pod-security.kubernetes.io/enforce=restricted
   printf 'GITHUB_TOKEN=\nGITHUB_WEBHOOK_SECRET=\nAI_API_KEY=\nADMIN_TOKEN=\n' > .env.k3d
   ```

2. Fill in the four values in `.env.k3d` (see `.env.example` in the app repo), then create the Secret and delete the file so the tokens don't sit on disk. The Secret has to exist before the pods start, which is why the namespace is created by hand:

   ```bash
   kubectl -n prsentry create secret generic prsentry-secrets --from-env-file=.env.k3d
   rm .env.k3d
   ```

3. Install Argo CD and hand PRSentry to it:

   ```bash
   helm upgrade --install argocd oci://ghcr.io/argoproj/argo-helm/argo-cd --version 10.20.0 \
     -n argocd --create-namespace -f argocd/values.yaml --wait
   kubectl apply -f argocd/project.yaml -f argocd/prsentry.yaml
   kubectl -n argocd wait application/prsentry --for=jsonpath='{.status.health.status}'=Healthy --timeout=5m
   open http://localhost:8080
   ```

Argo CD v3.6.3 (chart 10.20.0) runs with Dex, notifications and the ApplicationSet controller turned off. The chart's SHA-256 is `1b0a923d9deba35ea51058434c12c102ea03d6b24e6d496bf44f559b0da01dda` if you want to verify a `helm pull` first.

Image tags published by CI from step 3 on have amd64 and arm64 variants. The older tag `51bdaf8…` is amd64-only; to run it on an Apple Silicon Mac, clone `prsentry` next to this repo, build that commit and load it into the cluster: `git -C ../prsentry archive <tag> | docker build -t ghcr.io/pratyush10000/prsentry:<tag> -` and `k3d image import ghcr.io/pratyush10000/prsentry:<tag> -c prsentry`.

### Argo CD UI and admin password

In a second terminal, keep a port-forward open (the UI is never exposed outside your Mac):

```bash
kubectl -n argocd port-forward svc/argocd-server 8443:443
```

Then, in the first terminal:

```bash
argocd admin initial-password -n argocd          # user: admin
argocd login localhost:8443 --username admin --insecure
argocd account update-password
kubectl -n argocd delete secret argocd-initial-admin-secret
```

Open https://localhost:8443 (self-signed certificate) and log in with the new password.

### Changing a secret

Write `.env.k3d` again with all four values, then replace the Secret and restart the pods, because they read secrets only when they start:

```bash
kubectl -n prsentry create secret generic prsentry-secrets --from-env-file=.env.k3d \
  --dry-run=client -o yaml | kubectl apply -f -
rm .env.k3d
kubectl -n prsentry rollout restart deploy/prsentry-api deploy/prsentry-worker
```

### CI deploy key (one-time setup, needs the `gh` CLI)

Create the `production` environment in the app repo, allow only `main` to use it, then create the deploy key and store its private half as that environment's secret. The key files live in a temporary folder that is deleted at the end:

```bash
gh api -X PUT repos/Pratyush10000/prsentry/environments/production \
  -F 'deployment_branch_policy[protected_branches]=false' \
  -F 'deployment_branch_policy[custom_branch_policies]=true'
gh api -X POST repos/Pratyush10000/prsentry/environments/production/deployment-branch-policies \
  -f name=main -f type=branch

d=$(mktemp -d) && trap 'rm -rf "$d"' EXIT
ssh-keygen -q -t ed25519 -N '' -C prsentry-ci-deploy -f "$d/key" &&
  gh repo deploy-key add "$d/key.pub" --repo Pratyush10000/prsentry-platform \
    --title 'prsentry CI deploy (write)' --allow-write &&
  gh secret set PLATFORM_DEPLOY_KEY --env production --repo Pratyush10000/prsentry < "$d/key"
rm -rf "$d"
```

### Webhooks and stopping

GitHub cannot reach `localhost`. To receive real webhooks, forward them from a free [smee.io](https://smee.io) channel (needs Node.js): `npx smee-client --url https://smee.io/<channel> --target http://localhost:8080/webhooks/github`.

Stop the cluster when you are done, and start it again later; data on the volumes is kept:

```bash
k3d cluster stop prsentry
k3d cluster start prsentry
```

## Plan

1. Trivy image scan in CI, failing the build on serious findings. Done in the app repo.
2. k3d cluster and Helm chart. Done.
3. Argo CD deploys this repo to the cluster. Done.
4. Prometheus and Grafana dashboards and alerts.
5. Worker autoscaling on queue length with KEDA.
6. Terraform for one-command setup.
7. Load test during a deploy and a pod-deletion test, with numbers.
