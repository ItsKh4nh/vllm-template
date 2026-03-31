# Self-Hosting vLLM Models

This guide walks you through deploying AI models on your own server using Kubernetes (K8s). No prior Kubernetes knowledge needed.

---

## What is Kubernetes?

Kubernetes is a system that manages running applications inside containers. Think of it like a smart process manager — you describe what you want to run and it handles the rest (starting, restarting, resource allocation).

Key terms you'll encounter:
- **Pod** — a running instance of your app (in this case, a vLLM server)
- **Deployment** — tells Kubernetes how to run and maintain a pod
- **Service** — exposes a pod so other apps can reach it over the network
- **PVC (PersistentVolumeClaim)** — disk storage that survives pod restarts (used to cache downloaded models)
- **Secret** — a secure way to store sensitive values like API tokens

---

## Prerequisites

Before you start, make sure you have:

- A Linux server with NVIDIA GPU(s)
- [Docker](https://docs.docker.com/engine/install/) installed
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed
- A Kubernetes cluster running locally — [k3s](https://k3s.io/) is the easiest option for a single machine:
  ```bash
  curl -sfL https://get.k3s.io | sh -
  ```
- NVIDIA GPU Operator installed in your cluster:
  ```bash
  helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
  helm repo update
  helm install gpu-operator nvidia/gpu-operator
  ```
- A [HuggingFace account](https://huggingface.co) with an access token (needed to download models)

---

## Step 1: Add Your HuggingFace Token

This stores your HuggingFace token securely in the cluster. Replace `<your_token_here>` with your actual token from [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).

```bash
kubectl create secret generic hf-token-secret \
  --namespace=default \
  --from-literal=token="<your_token_here>"
```

You only need to do this once. The token is used by the pods to download models from HuggingFace on first boot.

---

## Scenario A: Two GPUs (Production Server)

This is the setup for a server with 2 GPUs. Each model runs on its own dedicated GPU:

| Model | GPU | Port |
|-------|-----|------|
| Qwen2.5-Coder-7B-Instruct-AWQ | GPU 0 | 80 |
| GPT-OSS-20B | GPU 1 | 80 |

### Deploy Qwen2.5-Coder-7B

```bash
kubectl apply -f qwen/Qwen2.5-Coder-7B-Instruct-AWQ/pvc.yaml
kubectl apply -f qwen/Qwen2.5-Coder-7B-Instruct-AWQ/deployment.yaml
kubectl apply -f qwen/Qwen2.5-Coder-7B-Instruct-AWQ/service.yaml
```

### Deploy GPT-OSS-20B

```bash
kubectl apply -f openai/gpt-oss-20b/pvc.yaml
kubectl apply -f openai/gpt-oss-20b/deployment.yaml
kubectl apply -f openai/gpt-oss-20b/service.yaml
```

---

## Scenario B: One GPU (Home / Local Server)

If you only have one GPU, you can only run one model at a time. The Qwen2.5-Coder-7B-AWQ model is the best fit for a single consumer GPU (requires ~12GB VRAM).

> GPT-OSS-20B requires ~20GB VRAM and is not recommended for single-GPU home setups.

### Deploy Qwen2.5-Coder-7B only

```bash
kubectl apply -f qwen/Qwen2.5-Coder-7B-Instruct-AWQ/pvc.yaml
kubectl apply -f qwen/Qwen2.5-Coder-7B-Instruct-AWQ/deployment.yaml
kubectl apply -f qwen/Qwen2.5-Coder-7B-Instruct-AWQ/service.yaml
```

No changes to the manifest files are needed — the deployment already targets GPU 0 by default.

---

## Step 3: Check Everything is Running

After applying the manifests, check the status of your pods:

```bash
kubectl get pods
```

You should see something like:

```
NAME                               READY   STATUS    RESTARTS   AGE
qwen2-5-coder-7b-xxxxxxxxx-xxxxx   1/1     Running   0          2m
gpt-oss-20b-xxxxxxxxx-xxxxx        1/1     Running   0          2m
```

**Status meanings:**
- `ContainerCreating` — pod is starting up, normal on first run
- `Running` — healthy and ready
- `CrashLoopBackOff` — something went wrong, check logs (see below)

### Watch startup progress

The first boot takes longer because the model is being downloaded from HuggingFace (~5-15 mins depending on your internet speed). Follow the logs to see progress:

```bash
# Qwen
kubectl logs -f deployment/qwen2-5-coder-7b

# GPT-OSS-20B
kubectl logs -f deployment/gpt-oss-20b
```

The model is ready when you see a line like:
```
INFO:     Application startup complete.
```

---

## Step 4: Test the API

Both models expose an OpenAI-compatible API. Test with a quick curl from inside the cluster, or port-forward to your local machine first:

```bash
# Forward Qwen to localhost:8000
kubectl port-forward service/qwen2-5-coder-7b 8000:80

# Forward GPT-OSS-20B to localhost:8001
kubectl port-forward service/gpt-oss-20b 8001:80
```

Then test:

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen2.5-Coder-7B-Instruct-AWQ",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

---

## Troubleshooting

### Pod stuck in `Pending`
Usually means not enough GPU resources available.
```bash
kubectl describe pod <pod-name>
```
Look for `Insufficient nvidia.com/gpu` in the events section.

### Pod in `CrashLoopBackOff`
Check the logs:
```bash
kubectl logs <pod-name> --previous
```

### Check resource usage
```bash
kubectl top pods
```

### Delete and redeploy a model
```bash
kubectl delete deployment qwen2-5-coder-7b
kubectl apply -f qwen/Qwen2.5-Coder-7B-Instruct-AWQ/deployment.yaml
```

### Wipe everything and start fresh
```bash
kubectl delete -f qwen/Qwen2.5-Coder-7B-Instruct-AWQ/
kubectl delete -f openai/gpt-oss-20b/
```

> Note: Deleting the PVC will also delete the cached model files, meaning the next deployment will re-download the model.
