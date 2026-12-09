# Local cluster with minikube (macOS and Linux)

minikube runs a small Kubernetes cluster on your machine. It's good for learning and has built-in add-ons.

## macOS steps

You need [Homebrew](https://brew.sh) and Docker Desktop, installed and running (`docker info` shows a `Server` section without errors).

```sh
brew install kubectl
brew install minikube
minikube version
minikube start --driver=docker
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

### 3. minikube

Install minikube (on ARM, replace `amd64` with `arm64`):

```sh
cd /tmp
curl -Lo minikube https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install -m 0755 minikube /usr/local/bin/minikube
minikube version
```

### 4. Create the cluster

```sh
minikube start --driver=docker
```

On either system, the first start takes a few minutes while images download.

## Verify

```sh
minikube status
kubectl config current-context   # minikube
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

## Everyday commands

| Command | What it does |
|---|---|
| `minikube stop` | Stops the cluster and keeps its state |
| `minikube start` | Starts it again |
| `minikube delete` | Removes the cluster |
| `minikube dashboard` | Opens the web UI |
| `minikube addons list` | Shows available add-ons |

## Troubleshooting

- **Docker driver error:** check that Docker is running (Docker Desktop on macOS, `sudo systemctl start docker` on Linux).
- **Start fails or hangs:** run `minikube delete`, then start again. Use `minikube logs` for details.
- **`localhost:8080 was refused` from kubectl:** no cluster is selected. Run `kubectl config use-context minikube`.
