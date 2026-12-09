# Local cluster with Docker Desktop Kubernetes (macOS and Linux)

Docker Desktop has Kubernetes built in. It takes the fewest steps.

## macOS steps

You need [Homebrew](https://brew.sh).

```sh
brew install --cask docker-desktop
brew install kubectl
open -a Docker
```

Once Docker Desktop is running, continue with [Enable Kubernetes](#enable-kubernetes).

## Linux steps

Docker Desktop for Linux needs a desktop environment and KVM virtualisation.

1. Follow the [official install guide](https://docs.docker.com/desktop/setup/install/linux/) for your distribution. It covers the requirements and the package download.
2. Start it:

   ```sh
   systemctl --user start docker-desktop
   ```

3. Install `kubectl` (on ARM, replace `amd64` with `arm64`):
   
   ```sh
   cd /tmp
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
   echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
   sudo install -m 0755 kubectl /usr/local/bin/kubectl
   kubectl version --client
   ```

## Enable Kubernetes

Enable Kubernetes in **Settings → Kubernetes** and apply the change. If asked for a cluster type, `kubeadm` gives a single node and `kind` allows several. Wait until Kubernetes shows as running. Menu names vary a little between versions.

## Verify

```sh
kubectl config use-context docker-desktop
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

## Everyday tasks

- **Stop the cluster:** disable Kubernetes in Settings, or quit Docker Desktop.
- **Start over:** use the reset option in the Kubernetes settings. This deletes everything in the cluster.

## Troubleshooting

- **No `docker-desktop` context:** Kubernetes isn't enabled or hasn't finished starting.
- **Stuck on starting:** restart Docker Desktop, and check it has enough memory under **Settings → Resources**.
