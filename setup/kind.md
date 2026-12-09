# Local cluster with kind (macOS and Linux)

kind ("Kubernetes in Docker") runs each cluster node as a container. It's good for fast, disposable clusters.

## macOS steps

You need [Homebrew](https://brew.sh) and Docker Desktop, installed and running (`docker info` shows a `Server` section without errors). Podman also works.

```sh
brew install kubectl
brew install kind
kind version
kind create cluster
```

## Linux steps

### 1. Docker

Install Docker Engine by following the [official guide](https://docs.docker.com/engine/install/) for your distribution, then let your user run it without `sudo`:

```sh
sudo systemctl enable --now docker
sudo usermod -aG docker $USER   # this group has root-level access
newgrp docker                   # or log out and back in
docker info
```

### 2. kubectl

Install `kubectl` (on ARM, replace `amd64` with `arm64`):

```sh
cd /tmp
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
sudo install -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

### 3. kind

Install kind (on ARM, replace `amd64` with `arm64`):

```sh
cd /tmp
curl -Lo kind https://github.com/kubernetes-sigs/kind/releases/latest/download/kind-linux-amd64
sudo install -m 0755 kind /usr/local/bin/kind
kind version
```

### 4. Create the cluster

```sh
kind create cluster
```

On either system, this creates a cluster named `kind`.

## Verify

```sh
kubectl config current-context   # kind-kind
kubectl get nodes                # STATUS should be Ready
```

## Try the nginx pod

Run from the repository root:

```sh
kubectl apply -f pods/nginx-pod.yml
kubectl get pods
kubectl port-forward pod/nginx 8080:80
```

Open <http://localhost:8080>, then press `Ctrl+C` to stop forwarding.

```sh
kubectl delete -f pods/nginx-pod.yml
```

## Optional: more than one node

Save this as `kind-config.yml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

```sh
kind create cluster --name multi --config kind-config.yml
kubectl get nodes
```

## Everyday commands

| Command | What it does |
|---|---|
| `kind get clusters` | Lists clusters |
| `kind delete cluster` | Removes the cluster named `kind` |
| `kind delete cluster --name multi` | Removes a named cluster |
| `kind load docker-image <image>` | Copies a locally built image into the cluster |

## Troubleshooting

- **Cannot connect to the Docker daemon:** start Docker Desktop (macOS) or run `sudo systemctl start docker` (Linux).
- **Cluster creation fails:** run `kind create cluster --retain`, then `kind export logs` to inspect.
- **Wrong cluster:** run `kubectl config use-context kind-kind`.
