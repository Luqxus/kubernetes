# Kubernetes architecture notes

How the pieces of a Kubernetes cluster fit together and how information flows between them.

![Kubernetes architecture](kubernetes-architecture.svg)

> Keep `kubernetes-architecture.svg` in the same folder as this file so the diagram shows up.

---

## 1. The big picture

A cluster has two halves:

- **Control plane**: the "brain". It stores what you want, decides where things run, and keeps fixing things until reality matches what you asked for. Its parts are the API server, etcd, the scheduler and the controller manager (plus the cloud controller manager on cloud providers).
- **Worker nodes**: the machines that actually run your apps. Each one runs a kubelet, a container runtime and kube-proxy, and hosts pods.

### The golden rule

**Every component talks only to the API server. Nothing else talks to anything else directly.**

- Only the API server reads and writes etcd. Not you, not the kubelets, not the scheduler.
- Kubelets don't talk to each other or to etcd.
- No component ever gives another one an order. Each one **watches** the API server for changes it cares about, does its job, and **writes the result back**. Other components see that change and react in turn.

This "watch → act → write back" loop is the heart of Kubernetes, and it's what makes it self-healing.

### Desired state vs actual state

- **Desired state (the spec)** is what you asked for, e.g. "4 replicas of my web app, image v2".
- **Actual state (the status)** is what is really happening, e.g. "3 pods running, 1 crashed".

Both are stored in etcd. Most of Kubernetes is just loops that compare the two and close the gap. This is called **reconciliation**.

---

## 2. kubectl (the client)

`kubectl` is the command-line tool on **your** machine. It is not part of the cluster.

- It turns commands and YAML files into HTTPS requests to the API server.
- `kubectl apply -f deploy.yaml` means "here is my desired state, please store it".
- It reads its connection details and credentials from a kubeconfig file (`~/.kube/config` by default).

> ⚠️ Common mix-up: **kubectl** is the client you use. **kubelet** is the agent running on each node. The names are similar but the jobs are completely different.

### Commands

```bash

# Get pods running in namespace
kubectl get pods -n NAMESPACE

# List namespaces available run
kubectl get namespace

# create a namespace
kubectl create namespace demo # Use shorthand ns for namespace

# List pods in the current namespace, with their status (Running, Pending,
# CrashLoopBackOff...), ready count, restarts and age. Shows all pods, not only running ones.
# "pod", "pods" and "po" all work. Add -n <namespace> for another namespace, or -A for all.
kubectl get pod

# get mode info on pod
kubectl get pod nginx -o wide

# Show detailed info about one resource: its spec, current status, conditions and,
# at the bottom, recent Events (scheduling, image pulls, probe failures, restarts).
# The first place to look when a pod won't start. For the app's own output, use `kubectl logs`.
kubectl describe RESOURCE RESOURCE_NAME   # e.g. kubectl describe pod web-7d4b9c


# Create a new resource. Fails if it already exists (unlike apply).
# Use it with a file (-f) or a subcommand, e.g.:
#   kubectl create deployment web --image=nginx   # creates a Deployment, which then creates the pods
# Note: to start a single bare pod from an image, the command is `kubectl run`.
kubectl create

# Send the desired state in a YAML file to the API server: create the resources
# if they don't exist, or update them to match the file if they do.
# Works for any resource in the file (Deployments, Services...), not only pods.
# Goes into the namespace set in the file, otherwise the current namespace.
kubectl apply -f filename.yml

# Create pod inside a specific namespace
kubectl apply -f filename.yml -n NAMESPACE
# Delete pod by filename
kubectl delete -f filename.yml

# Delete resource by name (eg. kubectl pod nginx)
kubectl delete RESOURCE RESOURCE_NAME
```

---

## 3. Control plane components

### 3.1 API server (`kube-apiserver`)

The front door and central hub of the cluster. It's an HTTPS REST API.

**What it does with every request:**

1. **Authentication**: who are you? (certificates, tokens, OIDC…)
2. **Authorization**: are you allowed to do this? (usually RBAC)
3. **Admission control**: should this be changed or rejected? (e.g. set defaults, enforce policies, inject sidecars)
4. **Validation**: is the object well-formed?
5. **Persist**: write it to etcd.

**How components communicate through it:**

- It is **not a message bus**. The scheduler never sends a message to a kubelet. It writes "pod X → node 1" to the API server, which stores it in etcd, and the kubelet later picks it up.
- Components use **watches**: a long-lived HTTP connection that says "tell me whenever pods change". At startup a component lists everything it cares about, then keeps a watch open and the API server streams changes to it.
- The API server keeps a **watch cache** filled from etcd, so it can serve many watchers without querying etcd for every request.

**The exception:** for `kubectl logs`, `kubectl exec` and `kubectl port-forward`, the API server connects _to_ the kubelet on the relevant node and relays the stream back to you. This is the main case where the API server reaches out to a component instead of the component coming to it.

### 3.2 etcd

A distributed, consistent **key-value database** that holds the entire cluster state: every Deployment, Pod, Service, Secret, node record, and both the desired and the actual state.

- Only the API server talks to it.
- It's usually run as 3 or 5 members, using the **Raft** consensus algorithm, so it survives losing a minority of members.
- It is the single source of truth. **Back it up.** Losing etcd means losing the cluster's memory of everything you've deployed.

### 3.3 Scheduler (`kube-scheduler`)

Decides **where** each pod runs. Nothing more.

- It watches for pods that have **no node assigned**.
- For each one it works in two phases:
  1. **Filtering**: rule out nodes that can't run the pod (not enough free CPU or memory, a `nodeSelector` that doesn't match, taints the pod doesn't tolerate, port conflicts…).
  2. **Scoring**: rank the remaining nodes (spread pods out, prefer nodes that already have the image, honour affinity and anti-affinity preferences…).
- It writes the winning node name onto the pod (a **binding**) through the API server.

The scheduler **does not start anything**. It decides _where_; the kubelet on that node does the starting.

It schedules by resource **requests** (what a pod says it needs), not by actual live usage.

### 3.4 Controller manager (`kube-controller-manager`)

A single process that runs many **controllers**. Each controller is a loop that never stops:

```
loop forever:
    desired = what the spec says
    actual  = what currently exists
    if they differ: act to close the gap
```

Examples of built-in controllers:

| Controller                 | Watches           | Does                                                                              |
| -------------------------- | ----------------- | --------------------------------------------------------------------------------- |
| Deployment                 | Deployments       | Creates/updates ReplicaSets; runs rolling updates                                 |
| ReplicaSet                 | ReplicaSets, Pods | Keeps exactly N pods in existence (creates or deletes pod records)                |
| Node                       | Nodes             | Notices nodes that stop reporting; marks them unhealthy so their pods get evicted |
| Job                        | Jobs              | Runs pods until a task completes successfully                                     |
| EndpointSlice              | Services, Pods    | Keeps each Service's list of healthy pod IPs up to date                           |
| ServiceAccount / Namespace | …                 | Housekeeping: default accounts, cleaning up deleted namespaces                    |

Key point: a controller works only with **records in the API server**. When the ReplicaSet controller "creates a pod", it creates a pod _object_ with no node assigned and nothing running yet.

### 3.5 Cloud controller manager (on cloud providers)

Separates out the parts that talk to a cloud provider's API (AWS, GCP, Azure…):

- **Node**: checks with the cloud whether a VM still exists; labels nodes with zone/instance type.
- **Route**: sets up network routes between nodes.
- **Service**: when you create a `Service` of type `LoadBalancer`, it provisions a real cloud load balancer.

You won't have this on a local cluster (minikube, kind) unless you add one.

---

## 4. Worker node components

### 4.1 kubelet

The agent on **every** node. It is responsible for **running pods on its own node**.

- It watches the API server for pods **assigned to its node**.
- It sets up each pod's network (via the CNI plugin) and volumes, then tells the container runtime to start the containers.
- It **restarts containers** that exit, according to the pod's `restartPolicy`.
- It runs **health probes** (see 5.4).
- It reports pod status and node status (capacity, conditions, heartbeats) back to the API server.
- It serves logs/exec/port-forward when the API server asks.

**Resource usage:** the kubelet does **not** ask the pod for CPU or memory figures. It reads them from the container runtime and Linux **cgroups**, which track every container's usage. **Limits are enforced by the kernel**: a container over its CPU limit is throttled, and one over its memory limit is killed (`OOMKilled`). The kubelet then sees the container died and reports or restarts it.

The kubelet's view stops at its own node. It knows nothing about pods elsewhere.

### 4.2 Container runtime

The software that actually pulls images and runs containers, e.g. **containerd** or **CRI-O**.

- The kubelet talks to it through a standard interface called the **CRI** (Container Runtime Interface), so Kubernetes doesn't care which runtime you use.
- Under the hood it uses Linux namespaces and cgroups to isolate containers.

### 4.3 kube-proxy

Makes **Services** work on each node (see section 7).

- It watches Services and EndpointSlices through the API server.
- It programs the node's networking rules (iptables, nftables or IPVS) so that traffic sent to a Service's virtual IP gets forwarded to one of the real pod IPs behind it.
- It doesn't sit in the traffic path itself. It just writes the rules the kernel follows.
- Some network plugins (e.g. Cilium) can replace kube-proxy entirely.

### 4.4 CNI plugin (networking)

Not a box in the diagram, but every cluster needs one (e.g. Calico, Cilium, Flannel).

- It gives every pod its **own IP address**.
- It makes sure **every pod can reach every other pod** across nodes without NAT. This is the core Kubernetes network rule.
- The kubelet calls it when setting up each pod's network.

---

## 5. Pods

A pod is the smallest thing Kubernetes schedules. It wraps **one or more containers** that are meant to run together.

### 5.1 What "being a wrapper" means: shared stuff

Containers in the same pod behave like processes on the same small machine:

- **Network**: one IP for the whole pod. Containers reach each other on `localhost`, and two containers can't listen on the same port. (A tiny hidden "pause" container holds the network namespace, and the others join it.)
- **Storage**: volumes are declared at pod level and can be mounted into any of its containers. One container can write files that another reads.
- **Location and lifetime**: all containers in a pod always land on the **same node**, start together, and are removed together. The scheduler places pods, never individual containers.

### 5.2 What the pod adds on top

- **Init containers**: run to completion, one after another, _before_ the main containers start (e.g. "wait for the database", "download config").
- **Sidecar containers**: helper containers that run alongside the main app for the pod's whole life.
- **Restart policy**: `Always` (the default, and the only option for Deployments), `OnFailure`, or `Never`.
- **Resources**: CPU/memory **requests** (used by the scheduler) and **limits** (enforced by the kernel).
- **Labels**: key-value tags that controllers and Services use to find pods.
- **Service account**: the identity the pod uses when talking to the API server.

### 5.3 Why put more than one container in a pod?

Most pods have **one** container. Add a second only when it's tightly coupled to the main one:

- A logging sidecar reading the app's log files from a shared volume.
- A proxy (e.g. a service-mesh sidecar) handling the app's traffic over `localhost`.

If two things could run on different machines and talk over the network, put them in **separate pods**.

### 5.4 Health probes (run by the kubelet)

Each probe can be an HTTP GET to a path (expects a 2xx/3xx response), a TCP connection to a port, or a command run inside the container (expects exit code 0).

| Probe         | Question                          | If it fails                                        |
| ------------- | --------------------------------- | -------------------------------------------------- |
| **Liveness**  | Is the container alive?           | kubelet restarts the container                     |
| **Readiness** | Can it take traffic right now?    | Pod is removed from Service endpoints (no restart) |
| **Startup**   | Has a slow app finished starting? | Holds off the other probes until it passes         |

### 5.5 Pods are disposable

A pod is **never moved or repaired**. If its node dies, the pod is gone, and a controller creates a **new** pod (new name, new IP, maybe a different node). That's why you:

- rarely create pods directly, and use **Deployments** (or other workload objects) instead;
- never rely on a pod's IP, and use a **Service** to get a stable address.

---

## 6. Workload objects (what you usually create)

You describe _what you want_; a controller creates and manages the pods for you.

| Object          | Use it for                                                                                                    | Managed by                         |
| --------------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| **Deployment**  | Stateless apps (web servers, APIs). Rolling updates and rollbacks.                                            | Deployment controller → ReplicaSet |
| **ReplicaSet**  | Keeps N identical pods running. Rarely created by hand; Deployments create them.                              | ReplicaSet controller              |
| **StatefulSet** | Databases and other stateful apps: stable names (`db-0`, `db-1`), stable storage per pod, ordered start/stop. | StatefulSet controller             |
| **DaemonSet**   | Exactly one pod **per node** (log collectors, monitoring agents, CNI agents).                                 | DaemonSet controller               |
| **Job**         | Run a task until it succeeds, then stop.                                                                      | Job controller                     |
| **CronJob**     | Run a Job on a schedule.                                                                                      | CronJob controller                 |

**Deployment → ReplicaSet → Pods:** when you update a Deployment (e.g. new image), it creates a **new** ReplicaSet and gradually scales it up while scaling the old one down. That's a rolling update. Keeping the old ReplicaSet around is what makes `kubectl rollout undo` possible.

---

## 7. Networking: Services, DNS and Ingress

### 7.1 Service

A stable virtual IP and DNS name in front of a changing set of pods.

- It picks its pods using a **label selector** (e.g. `app: web`).
- The **EndpointSlice controller** keeps the list of matching, _ready_ pod IPs up to date.
- **kube-proxy** on every node routes traffic sent to the Service IP to one of those pods.

Service types:

| Type                  | Reachable from          | Notes                                                     |
| --------------------- | ----------------------- | --------------------------------------------------------- |
| `ClusterIP` (default) | Inside the cluster only | Most internal service-to-service traffic                  |
| `NodePort`            | `<any node IP>:<port>`  | Opens the same port (30000–32767) on every node           |
| `LoadBalancer`        | The outside world       | Cloud controller manager provisions a cloud load balancer |
| `ExternalName`        | —                       | A DNS alias to an outside hostname                        |

### 7.2 CoreDNS

A cluster add-on that runs as ordinary pods. It gives every Service a DNS name:

```
<service>.<namespace>.svc.cluster.local
```

So your app can call `http://orders` (same namespace) or `http://orders.shop` (another namespace) instead of an IP.

### 7.3 Ingress and Gateway API

HTTP(S) routing from outside the cluster to Services, based on hostname and path (e.g. `shop.example.com/api` → `api` Service).

- An **Ingress** or **Gateway API** object is just a set of rules. You need a **controller** installed (e.g. a proxy like NGINX, Envoy or Traefik) that reads the rules and does the routing.
- **Gateway API** is the newer, more expressive successor to Ingress.

---

## 8. Configuration and storage

### 8.1 ConfigMap and Secret

Keep configuration out of your container images.

- **ConfigMap**: non-sensitive settings (feature flags, config files).
- **Secret**: sensitive values (passwords, tokens, TLS keys).
- Either can be injected as **environment variables** or **mounted as files**.
- ⚠️ Secrets are only **base64-encoded**, not encrypted, by default. Turn on encryption at rest for etcd and restrict access with RBAC.

### 8.2 Volumes, PersistentVolumes and PersistentVolumeClaims

Container filesystems are wiped when a container restarts. For data that must survive:

- **Volume**: storage attached to a pod (some types, like `emptyDir`, live only as long as the pod).
- **PersistentVolume (PV)**: a piece of real storage in the cluster (a cloud disk, an NFS share…).
- **PersistentVolumeClaim (PVC)**: a pod's _request_ for storage ("10Gi, read-write by one node").
- **StorageClass**: describes a _kind_ of storage. With dynamic provisioning, creating a PVC automatically creates the matching PV (e.g. a new cloud disk).

Flow: **Pod → uses PVC → bound to PV → backed by real storage.** The PV outlives the pod.

---

## 9. Organising and securing things

- **Namespaces**: virtual partitions inside a cluster (e.g. `dev`, `staging`, `team-a`). Names only have to be unique within a namespace. You can apply quotas and permissions per namespace.
- **Labels and selectors**: key-value tags (`app: web`, `env: prod`) on any object. Selectors are how Services find pods, how ReplicaSets count their pods, and how you filter with `kubectl get pods -l app=web`.
- **RBAC**: rules for who can do what. `Role`/`ClusterRole` define permissions, and `RoleBinding`/`ClusterRoleBinding` grant them to users, groups or service accounts.
- **ServiceAccount**: an identity for pods, so an app running in the cluster can call the API server with limited permissions.

---

## 10. Observability and scaling add-ons

- **metrics-server**: collects CPU and memory usage from every kubelet. Powers `kubectl top` and autoscaling. Not installed by default on every cluster.
- **HorizontalPodAutoscaler (HPA)**: a controller that changes a Deployment's replica count based on metrics (e.g. "keep average CPU at 70%").
- **Cluster autoscaler / Karpenter** (cloud): adds or removes _nodes_ when pods can't be scheduled or nodes sit idle.

---

## 11. End-to-end: what happens when you deploy 4 replicas

`kubectl apply -f web-deployment.yaml` (replicas: 4)

1. **kubectl → API server.** It authenticates, authorizes, validates, and stores the Deployment in etcd.
2. **Deployment controller** sees a new Deployment and creates a **ReplicaSet**.
3. **ReplicaSet controller** sees "desired 4, actual 0" and creates **4 pod records**. These have _no node assigned and nothing running_; they are just entries in etcd.
4. **Scheduler** sees 4 unassigned pods, filters and scores the nodes, and writes a node name onto each pod.
5. **kubelet** on each chosen node sees "a pod has been assigned to me". It sets up networking (CNI) and volumes, and tells the **container runtime** to pull the image and start the containers.
6. **kubelet** runs the probes and reports `Running` / `Ready` back to the API server.
7. **EndpointSlice controller** adds the ready pods' IPs to the Service; **kube-proxy** on every node updates its routing rules. Traffic starts flowing.

Who decides what:

- **Controller**: decides **how many** pods should exist.
- **Scheduler**: decides **where** each one runs.
- **Kubelet**: decides nothing. It **runs** what it's been given and reports back.

---

## 12. When things fail: two levels of "restart"

|              | Kubelet                                                        | Controller                                                                            |
| ------------ | -------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| What failed  | A **container** inside a pod exited                            | A whole **pod** is gone (deleted, evicted, node died)                                 |
| What happens | Restarts the container in the **same pod**, same node, same IP | Creates a **brand-new pod**; scheduler may place it on a different node with a new IP |
| Driven by    | The pod's `restartPolicy`                                      | The desired count ("want 4, see 3")                                                   |

**Scenario A: your app crashes with a bug**

- The kubelet restarts the container straight away. The pod's restart count goes up.
- If it keeps crashing, the kubelet waits longer and longer between attempts; this is the `CrashLoopBackOff` status.
- The controller does **nothing**, because the pod still exists and it still counts 4.

**Scenario B: a worker node loses power**

- The kubelet on that node is gone too, so nothing local can restart anything.
- The node controller notices the node has stopped sending heartbeats and marks it `NotReady`.
- After a grace period (about 5 minutes by default), the pods on that node are evicted.
- The ReplicaSet controller counts 3 of 4 and creates a replacement pod record.
- The scheduler places it on a healthy node, and that node's kubelet starts it.

**Rule of thumb:** the kubelet handles quick local fixes; controllers handle anything the kubelet can't, including the kubelet itself being gone.

---

## 13. Who does what: cheat sheet

| Component                | Runs on         | Responsible for                                                         | Talks to                      |
| ------------------------ | --------------- | ----------------------------------------------------------------------- | ----------------------------- |
| kubectl                  | Your machine    | Sending your desired state                                              | API server                    |
| API server               | Control plane   | Auth, validation, storing state, serving watches                        | etcd; everyone connects to it |
| etcd                     | Control plane   | Storing all cluster state                                               | API server only               |
| Scheduler                | Control plane   | Choosing a node for each unassigned pod                                 | API server                    |
| Controller manager       | Control plane   | Making actual state match desired state (counts, rollouts, node health) | API server                    |
| Cloud controller manager | Control plane   | Cloud load balancers, routes, node lifecycle                            | API server, cloud API         |
| kubelet                  | Every node      | Running assigned pods: containers, restarts, probes, status             | API server, container runtime |
| Container runtime        | Every node      | Pulling images, running containers                                      | kubelet (via CRI)             |
| kube-proxy               | Every node      | Routing Service traffic to pod IPs                                      | API server, kernel networking |
| CNI plugin               | Every node      | Pod IPs and pod-to-pod networking                                       | kubelet                       |
| CoreDNS                  | Pods in cluster | DNS names for Services                                                  | API server                    |

---

## 14. Misconceptions cleared up

- **"The kubelet is what I use to connect to the cluster."** No, that's **kubectl**. The kubelet is the agent on each node.
- **"Kubelets talk to etcd and to each other."** No. Only the API server talks to etcd, and kubelets only talk to the API server.
- **"I write the desired state to etcd."** You send it to the **API server**, which checks it and writes it to etcd. Nothing else touches etcd.
- **"Components keep asking the API server for state."** They list once and then **watch**: the API server streams changes to them as they happen.
- **"Information only flows from the control plane to the nodes."** It flows both ways. The controller writes pod records, the scheduler writes node assignments, the kubelet writes status. Every write goes through the API server into etcd and back out to whoever is watching.
- **"The scheduler decides, then the controller starts pods on nodes."** The order is: the controller creates pod _records_ → the scheduler assigns nodes → the **kubelet** starts them. The controller never starts anything and doesn't care where pods land.
- **"The controller restarts crashed containers."** That's the **kubelet**, inside the same pod. The controller only replaces pods that are gone entirely.
- **"The kubelet = containers, the controller = pods."** Close. More precisely: the kubelet runs pods **on its own node**; the controllers make sure the right pods **exist across the cluster**.
