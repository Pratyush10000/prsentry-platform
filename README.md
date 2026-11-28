# PRSentry Platform

Deployment setup for [PRSentry](https://github.com/Pratyush10000/prsentry), an AI pull-request reviewer. The app code lives in the `prsentry` repo; this repo holds only how it runs (the usual GitOps split between an app repo and a config repo).

## Step 2: PRSentry on a local Kubernetes cluster

A one-node [k3d](https://k3d.io) cluster (k3s in Docker) runs the Helm chart in [`charts/prsentry`](charts/prsentry):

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

### Run it

Requirements: Docker Desktop running, Homebrew, git, kubectl, and the app repo cloned next to this one.

```bash
brew install k3d helm
git clone https://github.com/Pratyush10000/prsentry ../prsentry

k3d cluster create prsentry --servers 1 --agents 0 \
  --api-port 127.0.0.1:6550 -p "127.0.0.1:8080:80@loadbalancer" --wait

# CI publishes linux/amd64 images only (arm64 comes in step 3), so on an
# Apple Silicon Mac build the same commit locally and load it into the cluster:
SHA=$(grep '^  tag:' charts/prsentry/values.yaml | awk '{print $2}')
git -C ../prsentry archive "$SHA" | docker build -t ghcr.io/pratyush10000/prsentry:$SHA -
k3d image import ghcr.io/pratyush10000/prsentry:$SHA -c prsentry
docker rmi ghcr.io/pratyush10000/prsentry:$SHA

kubectl create namespace prsentry
kubectl label namespace prsentry pod-security.kubernetes.io/enforce=restricted

printf 'GITHUB_TOKEN=\nGITHUB_WEBHOOK_SECRET=\nAI_API_KEY=\nADMIN_TOKEN=\n' > .env.k3d
# fill in the four values in .env.k3d, then:
kubectl -n prsentry create secret generic prsentry-secrets --from-env-file=.env.k3d
rm .env.k3d

helm upgrade --install prsentry charts/prsentry -n prsentry --wait
open http://localhost:8080
```

`.env.k3d` is git-ignored, but delete it once the Secret exists so the tokens don't sit in a file.

To change a secret later, write `.env.k3d` again with all four values, then replace the Secret and restart the pods, because they read secrets only when they start:

```bash
kubectl -n prsentry create secret generic prsentry-secrets --from-env-file=.env.k3d \
  --dry-run=client -o yaml | kubectl apply -f -
rm .env.k3d
kubectl -n prsentry rollout restart deploy/prsentry-api deploy/prsentry-worker
```

GitHub cannot reach `localhost`. To receive real webhooks, forward them from a free [smee.io](https://smee.io) channel: `npx smee-client --url https://smee.io/<channel> --target http://localhost:8080/webhooks/github`.

Stop the cluster when you are done, and start it again later; data on the volumes is kept:

```bash
k3d cluster stop prsentry
k3d cluster start prsentry
```

## Plan

1. Trivy image scan in CI, failing the build on serious findings. Done in the app repo.
2. k3d cluster and Helm chart. This step.
3. Argo CD deploys this repo to the cluster.
4. Prometheus and Grafana dashboards and alerts.
5. Worker autoscaling on queue length with KEDA.
6. Terraform for one-command setup.
7. Load test during a deploy and a pod-deletion test, with numbers.
