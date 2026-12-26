# Module 1.1: setup

> New to a term? The [glossary](../glossary.md) explains every term in this course.

**Before this module:** the [quick start](../../README.md#quick-start), which builds the lab and opens a shell in the toolbox.

**You need:** Docker, git and a browser. The toolbox brings kubectl, helm, k3d, kind and istioctl, so nothing else needs installing on your machine.

The course uses two clusters inside one Docker engine. This module checks the main lab, opens its web UIs, and prepares a separate practice cluster for timed tasks. At the end, both are ready and you know which tracks use each one. It takes about 15 minutes.

![How the lab fits together: your terminal and browser, the toolbox, the k3d lab and the practice cluster in one Docker engine, Ollama on your machine, and the VM for module 4.7](../../docs/diagrams/chapters/lab-map.svg)

The picture shows the two clusters side by side. The lab, `k8s-lab`, holds the shop and every platform tool, and tracks 2, 3 and 5 run there. The practice cluster holds nothing but two kubeadm nodes, because tracks 1 and 4 hand you timed tasks that need a cluster built the way teams build one by hand.

## 1. Check the lab

**Command**

```bash
./lab.sh start               # safe to run any time, repairs the cluster after a reboot
```

**Result**

```text
Cluster k8s-lab is running and CoreDNS is healthy.
kubectl context is k3d-k8s-lab
Waiting for istio-cni and ztunnel
Waiting for every pod to become Ready (up to 3 minutes)
All pods are Ready. The shop is at http://localhost:8080. Run ./lab.sh ui for the other UIs.

```

**Command**

```bash
kubectl -n argocd get applications
```

**Result**

```text
NAME                    SYNC STATUS   HEALTH STATUS
alloy                   Synced        Healthy
cert-manager            Synced        Healthy
cert-manager-config     Synced        Healthy
headlamp                Synced        Healthy
istio-config            Synced        Healthy
kiali                   Synced        Healthy
kube-prometheus-stack   Synced        Healthy
loki                    Synced        Healthy
observability-config    Synced        Healthy
root                    Synced        Healthy
shop-apps               Synced        Healthy
shop-base               Synced        Healthy
```

**What you should see.** All twelve Applications show `Synced` and `Healthy`. ArgoCD installs every part of the lab from Git and reports any drift on this list, so one line in another state tells you which part to look at first.

## 2. Open the web UIs

Start the UIs in a spare terminal and leave it running, because Ctrl-C closes them:

**Command**

```bash
./lab.sh ui
```

**Result**

```text
ArgoCD      http://localhost:8081
Grafana     http://localhost:3000
Prometheus  http://localhost:9090
Alertmanager http://localhost:9093
Jaeger      http://localhost:16686
Kiali       http://localhost:20001
Headlamp    http://localhost:4466

Port-forwards are running. Press Ctrl-C to stop.
```

**What you should see.** Seven addresses, and each one opens in your browser. The [guide](../../README.md#logins-and-addresses) lists the logins. Keep Headlamp open in a tab, because it shows every pod with its logs and events in one place and needs no login.

## 3. Build the practice cluster

Tracks 1 and 4 run on the practice cluster. It takes about 3 minutes the first time, and running it again only checks that it is healthy:

**Command**

```bash
./lab.sh practice up
```

**Result**

```text
...
practice-control-plane   Ready    control-plane   101m   v1.37.1   ...
practice-worker          Ready    <none>          101m   v1.37.1   ...

Work on the control plane the way the exam does, from a shell on the node:
  ./lab.sh practice shell            # then: kubectl get nodes
  ./lab.sh practice shell worker     # for node tasks on the worker
```

The application modules of track 1 also build images and install charts, so add the application extras: podman and helm on the nodes, a local image registry, and metrics-server.

**Command**

```bash
./platform-engineering/practice/app-extras/extras.sh
```

**Result**

```text
=== 1/2 tools in the node image, and the registry container
helm v4.3.1+gc0d08d0, podman version 5.4.2, kubectl-convert present
{"repositories":[]}

=== 2/2 metrics-server 0.9.1
NAME                     CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
practice-control-plane   179m         1%       842Mi           7%
practice-worker          142m         0%       461Mi           3%

=== ready
```

**What you should see.** Two nodes at `Ready` on v1.37.1, then a `kubectl top` table with both nodes. That table proves metrics-server works, and the empty `repositories` list proves the registry answers. In the test run the extras took 26 seconds.

## 4. Run one task

Every module of tracks 1 and 4 hands you timed tasks with an id of three numbers, track, module and task, so `1.2.3` is task 3 of module 1.2. A dry run shows the loop you repeat for each one. `setup` prepares the starting state and prints what the task starts from, and `check` scores it:

**Command**

```bash
./lab.sh task setup 1.2.3
```

**Result**

```text
== setup task 1.2.3
...
```

**Command**

```bash
./lab.sh task check 1.2.3
```

**Result**

```text
== check task 1.2.3
  FAIL  pod web has an init container prepare
  FAIL  pod web is Ready
  FAIL  nginx serves 'ready from init'
== task 1.2.3: 0 passed, 3 failed
```

**What you should see.** Three `FAIL` lines, because nobody has solved the task yet. In a real attempt you now read the brief in [module 1.2](02-building-and-running-applications.md#task-3-an-init-container-prepares-the-content), solve it in `./lab.sh practice shell`, and check again. Here, let the reference solution do it:

**Command**

```bash
./lab.sh task solve 1.2.3
```

**Result**

```text
== solve task 1.2.3
```

**Command**

```bash
k apply -f /opt/apps/1.3/web.yaml
```

**Result**

```text
pod/web created
...
```

**Command**

```bash
./lab.sh task check 1.2.3
```

**Result**

```text
== check task 1.2.3
  PASS  pod web has an init container prepare
  PASS  pod web is Ready
  PASS  nginx serves 'ready from init'
== task 1.2.3: 3 passed, 0 failed
```

**What you should see.** The solution prints each command it runs on the node, then the check turns all three lines to `PASS`. In the test run the whole loop took 8 seconds. [Timed tasks and exam preparation](../timed-tasks.md) has the terminal habits that save the most time.

## Where to go next

Each track starts from here and needs no other track, so pick the one that matches what you want to learn. Track 1 continues with [module 1.2](02-building-and-running-applications.md). The [guide's course tables](../../README.md#the-course) list every track with the cluster it runs on.

## Clean up

Nothing to clean. Both clusters keep running in Docker after you close the shell, and `./lab.sh stop` frees the lab's memory until `./lab.sh start` brings it back.
