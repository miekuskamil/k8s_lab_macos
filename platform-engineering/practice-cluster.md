# The practice cluster in depth

> New to a term here, like kubeadm, kind or static pod? The [glossary](glossary.md#the-practice-cluster-and-the-security-modules) explains every term the practice cluster and the security modules use.

Modules 1.2 to 1.6, modules 4.1 to 4.6, and the six timed practice exams use a second environment: the practice cluster. The k3d lab is designed for exploring a running platform; it puts the shop, Istio and every UI on one k3s node that you control from your Mac. The application and security modules teach a different skill: diagnosing and fixing a stated problem on a live cluster, from a terminal and within a time limit. For that practice, the cluster should resemble one a team assembled by hand.

| | k3d lab (tracks 2, 3 and 5) | Practice cluster (tracks 1 and 4) |
|---|---|---|
| Cluster | k3d on your Mac, one k3s node, Istio and the shop | kubeadm on two kind nodes in Docker, no mesh |
| You work | from your Mac, with `kubectl` and the UIs | inside a node, with `kubectl`, `vim`, `systemctl` and `journalctl` |
| A module is | 30 to 60 minutes that explain one idea in depth | course-style theory, concepts and diagrams, then timed tasks of 3 to 10 minutes each |
| You finish when | you understand why the platform behaves as it does | you solve each task inside its time budget without opening the solution |

The practice cluster is built with kubeadm, the official tool for turning plain Linux machines into a Kubernetes cluster. kubeadm runs the control plane as **static pods**: the kubelet starts these pods from YAML files in `/etc/kubernetes/manifests`, without needing an API server. Many security tasks ask you to edit those files. The lab's k3s cluster keeps its control plane inside a single binary, so there are no equivalent manifests to edit there. See the [timed tasks page](timed-tasks.md) for how tasks work, and the [VM page](../README.md#the-vm-for-the-kernel-tasks) for the separate machine needed by module 4.7's kernel tasks.

## Two nodes in Docker

Many tasks change the node itself: they edit a static pod, restart the kubelet, add a systemd unit or inspect the journal. That calls for two Linux machines. Two full virtual machines would work, but they use more memory, take minutes to install and tie the course to one hypervisor. **kind** provides the same working environment inside the Docker engine already used by the k3d lab. It runs each node as a privileged container with systemd, containerd and the kubelet. From inside, each container behaves like a small Linux machine, and kubeadm builds the cluster as it would on two servers. On your Mac, you need only Docker and this repo.

![The practice cluster: two kind nodes, practice-control-plane and practice-worker, as containers in the Docker engine with the tools each one runs, and the Lima VM cks-lima with Cilium, AppArmor and WireGuard](../docs/diagrams/chapters/cks-practice-cluster.svg)

The diagram shows both nodes running inside the Docker engine on your Mac:

1. `practice-control-plane` runs the control plane components—the API server, etcd, scheduler and controller manager—as static pods. It also contains `etcdctl`, `trivy`, `kube-bench`, `kubesec`, `bom` and a small image policy service used by the supply chain tasks.
2. `practice-worker` runs workloads. It contains gVisor, a second container runtime for sandboxed pods, and Falco, which watches system calls.

Both nodes run Kubernetes 1.37.1, one patch release behind the latest 1.37. That gives the upgrade task a newer version to install. Calico 3.32.3 connects the pods and enforces NetworkPolicy. ingress-nginx 1.15.1 serves Ingress objects on NodePorts 30080 and 30443; those ports are also reachable from your Mac at `localhost:30080` and `localhost:30443`.

All the tools are packaged in one **node image**. kind publishes an image for each Kubernetes version; the newest image, for 1.37.0, is the base here. A Dockerfile in `platform-engineering/practice/cluster/kind/` installs kubeadm, kubelet and kubectl at 1.37.1 from the Kubernetes package repository. That lets `apt` upgrade them in module 4.2, as it would on a regular kubeadm node. The image also includes every scanner, runtime and helper used by the tasks. The first `./lab.sh practice up` builds the image. Docker caches it for later clusters, which then need to download only the Kubernetes images. The same toolbox image can run wherever Docker is available.

### Create, open, reset, delete

The [Practice cluster and timed tasks](../README.md#practice-cluster-and-timed-tasks) section of the guide lists the commands. `./lab.sh practice up` builds the node image if needed, then creates the cluster. `./lab.sh practice shell` opens a root shell on the control plane with the `k` alias set; `./lab.sh practice shell worker` opens one on the worker. `./lab.sh practice reset` replaces both nodes with a fresh cluster at 1.37.1. `./lab.sh practice down` removes the cluster and registry but leaves the cached node image in Docker.

On a Mac with 24 GB of memory and OrbStack, the initial `./lab.sh practice up` took 2 minutes 38 seconds. That included downloading kind's node image and building the practice image on top of it. Running `up` again on a completed cluster took 3 seconds; `./lab.sh practice reset` took between 64 and 95 seconds. Reset replaces the node containers with new ones from the cached image, which is quicker and cleaner than reversing each task by hand.

The practice cluster can run alongside the k3d lab. While idle, `practice-control-plane` used about 0.95 GB of memory and `practice-worker` about 0.6 GB; the k3d lab used between 3.3 and 4.0 GB. All of them ran inside OrbStack's Docker engine, which had an 11.7 GB limit. Across all 108 tasks in modules 1.2 to 1.6 and 4.1 to 4.6, the two practice nodes peaked at 2.6 GB together. The k3d lab and practice cluster therefore ran side by side throughout the test.

kind writes the cluster's kubeconfig to `~/.kube/practice-kind.yaml`, separate from your main kubeconfig. That keeps your Mac's current `kubectl` context on the k3d lab. You rarely need the new file because tasks run inside a node. From a toolbox shell, `kubectl --context kind-practice get nodes` reaches the practice cluster using a context the toolbox adds to its own kubeconfig. The kubeconfig appears in your Mac's home directory only if you run `./lab.sh practice up` on the Mac rather than in the toolbox; that happens when kubectl, helm and k3d are installed there.

### What a shared kernel changes

A kind node is a container, so its Linux kernel is shared by both nodes, the k3d lab and every other container on your Mac. Most security controls operate above the kernel and work as they would on a server. The shared kernel has four important consequences for the security modules:

- **AppArmor isn't available in the node kernel.** The kubelet accepts AppArmor fields in a pod but won't start it, reporting `Cannot enforce AppArmor: AppArmor is not enabled on the host`. AppArmor tasks therefore run on the [Lima VM](../README.md#the-vm-for-the-kernel-tasks), which has its own kernel.
- **WireGuard isn't available either.** Without its kernel module, Calico and Cilium node-to-node encryption can't run here. For pod-to-pod encryption, use Istio, which the course already runs, or the Lima VM.
- **Cilium would affect every container.** It loads eBPF programs into the shared kernel, so its tasks run on the Lima VM instead. The practice cluster uses Calico.
- **Falco observes beyond this cluster.** It sees system calls from the k3d lab and other containers too. Filter its output by `k8s.ns.name` or container name to focus on the practice cluster.

gVisor and Falco can still run on the worker. gVisor supplies a user-space kernel inside its sandbox, while Falco's eBPF probe watches system calls; neither needs a separate host kernel. Both passed every task in the test run. The [kernel and host page](../README.md#the-vm-for-the-kernel-tasks) lists the tasks that do require their own kernel.

Two kubeadm settings in `platform-engineering/practice/cluster/kind/cluster.yaml` account for the shared kernel. kube-proxy doesn't set the kernel's connection-tracking table size (`conntrack.maxPerCore: 0`), because a container can't change a setting shared by the whole kernel. The kubelet tolerates swap (`failSwapOn: false`) because the Docker engine's VM may have swap enabled, which every container sees.

## The application extras

![The application extras on the practice cluster: the two kind nodes with helm, podman and kubectl-convert in the node image, the local registry container, and metrics-server in the cluster](../docs/diagrams/chapters/ckad-practice-cluster.svg)

Application modules 1.2 to 1.6 use the same nodes as the security modules. Building and shipping an app also needs a few tools that cluster hardening doesn't:

1. On `practice-control-plane`, helm 4.3.1 installs charts, podman builds and pushes images, and `kubectl-convert` handles API version changes. All three are in the node image.
2. Beside the nodes, a local image registry at `registry.practice:5000` runs as the `practice-registry` container on kind's Docker network. Both nodes and every pod can reach it by that name, and containerd on both nodes pulls from it over plain HTTP.
3. In the cluster, metrics-server 0.9.1 makes `kubectl top` work.

`./lab.sh practice up` starts the registry as part of cluster setup. `extras.sh` therefore needs to install only metrics-server, while `app-extras/reset.sh` removes the resources created by application tasks and exams. The [Practice cluster and timed tasks](../README.md#practice-cluster-and-timed-tasks) section explains when to run each script.

In the test run, `extras.sh` took 25 seconds. Most of that time was spent waiting for metrics-server to report its first measurements.

The application and security modules share a cluster, so the cleanup keeps their work separate. Application-task namespaces carry the label `practice=task`; practice-exam namespaces use `practice=mock`. `reset.sh` finds and deletes both sets. Task-created cluster-wide objects use the `ckad-` prefix, and their Custom Resource Definitions belong to the `ckad.io` group, so the reset can find those too. It also empties the registry and removes metrics-server, which the security modules don't use. Tasks that need metrics-server install it again. The reset removes it only after deleting the namespaces: namespace deletion finishes only while every API group is responding, and the metrics API stops responding when metrics-server is removed. In the test run, reset took between 42 and 57 seconds.

`./lab.sh practice reset` rebuilds the cluster from scratch. Run `extras.sh` again afterward.

## Other platforms: OrbStack machines and your own VMs

The scripts can also run the same cluster on either of two other platforms. Both options create two Ubuntu 24.04 machines named `cks-cp` and `cks-w1`, install containerd and kubeadm, then run the same tasks and practice exams. Set one environment variable to choose the platform; `./lab.sh`, `task.sh` and `practice-exam.sh` all read it:

| `PRACTICE_PLATFORM` | The nodes | Reached with |
|---|---|---|
| `kind`, the default | two containers, `practice-control-plane` and `practice-worker` | `docker exec` |
| `orbstack` | two OrbStack Linux machines, `cks-cp` and `cks-w1` | `orb -m <node> -u root` |
| `vms` | two VMs you reach over SSH, `cks-cp` and `cks-w1` | `ssh` and `sudo` |

If the corresponding `PRACTICE_*` name is unset, the older names `CKS_PLATFORM`, `CKS_CP_HOST` and so on still work. Task scripts use the node names in `CP` and `W1`, variables provided to every node shell. That lets the same script work on all three platforms.

### OrbStack machines

An OrbStack machine is a lightweight Ubuntu system that shares OrbStack's kernel, so it has the same kernel limitations as kind. Each node is still a full Ubuntu installation, and it keeps its state across `orb stop` and `orb start`:

```bash
export PRACTICE_PLATFORM=orbstack
./lab.sh practice up              # creates cks-cp and cks-w1 and builds the cluster, about 4 minutes
./lab.sh practice shell           # the same as: orb -m cks-cp -u root
orb stop cks-cp cks-w1            # frees the memory; "orb start cks-cp cks-w1" brings the cluster back
./lab.sh practice reset           # kubeadm reset and a rebuild, machines and downloads kept
./lab.sh practice down --yes      # deletes both machines
```

In earlier test runs, `create.sh` took 3 minutes 45 seconds from a clean start, and `reset.sh` took 2 minutes 30 seconds. The machines used 1.1 GB and 0.7 GB of memory. On OrbStack, the application extras install helm, podman and kubectl-convert on `cks-cp`; the registry runs as the `practice-registry` systemd service on port 5000. After the move to kind, a sample of six tasks—1.2.1, 1.4.3, 4.1.4, 4.3.4, 4.4.4 and 4.6.2—still failed after setup and passed after applying the solution on OrbStack. The sample covers podman and the registry, a node label, Ingress, a systemd unit, gVisor and Falco.

## The practice cluster on Proxmox VMs

On Proxmox, the course runs in its own set of virtual machines. The toolbox VM `pe-lab` runs the lab and its kind practice cluster, as described in the [guide](../README.md#proxmox). Two more VMs, `cks-cp` and `cks-w1`, form a second practice cluster and have their own kernels. A third VM, `practice-cilium`, runs a one-node cluster with Cilium. Scripts on `pe-lab` send node commands to these VMs over `ssh` and `sudo`, so the tasks, checks and practice exams remain the same. The kernel on `cks-w1` supports AppArmor and loading modules, so it handles module 4.7's AppArmor and kernel-module tasks. Cilium tasks run on `practice-cilium`, which takes the place of the Mac's Lima VM.

### What you need

`proxmox/create-vms.sh cks` creates three VMs from the Ubuntu 24.04 cloud image:

- VM 221, `cks-cp`, at 192.168.1.221, with 2 CPUs, 3 GB of memory and 30 GB of disk.
- VM 222, `cks-w1`, at 192.168.1.222, with 2 CPUs, 2.5 GB of memory and 30 GB of disk.
- VM 223, `practice-cilium`, at 192.168.1.223, with 2 CPUs, 3 GB of memory and 30 GB of disk.

Each VM is configured with the user `ubuntu` and your public key. Their network must not overlap with the pod network `10.244.0.0/16` or the service network `10.96.0.0/12`. The VMs can start with any hostname: `create.sh` renames the first two to `cks-cp` and `cks-w1`, as expected by kubeadm and the tasks, while `cilium-vm.sh` names the third `practice-cilium`.

### Settings and commands

Run the following on `pe-lab`, inside `./lab.sh shell`. The toolbox reads settings from `lab.env` and mounts `~/.ssh` read-only. Put the VM private key at `~/.ssh/cks_proxmox` on `pe-lab`. These six variables tell the scripts how to reach the VMs; the comments show their defaults, except for the first variable:

```bash
PRACTICE_PLATFORM=vms                  # without it, the scripts use kind on pe-lab
PRACTICE_CP_HOST=192.168.1.221         # the address of cks-cp
PRACTICE_W1_HOST=192.168.1.222         # the address of cks-w1
PRACTICE_CILIUM_HOST=192.168.1.223     # the address of practice-cilium
PRACTICE_SSH_USER=ubuntu               # the login user on every VM
PRACTICE_SSH_KEY=~/.ssh/cks_proxmox    # the private key for that user
```

```bash
./lab.sh practice up             # builds the cluster on both VMs; safe to run again
./lab.sh practice shell          # ssh to cks-cp and sudo -i
./lab.sh practice reset          # back to a fresh cluster at 1.37.1
./lab.sh practice down --yes     # wipes the cluster with kubeadm reset and keeps both VMs
```

The Cilium VM has separate commands because it runs its own cluster, used only by the Cilium tasks. Over SSH, `cilium-vm.sh` follows the same steps as the Mac's `lima.sh`: it runs `node-prep.sh`, then `kubeadm init` for a single node and installs Cilium 1.20.4 with its command-line tool.

```bash
./lab.sh practice cilium up      # builds the one-node Cilium cluster on practice-cilium; safe to run again
./lab.sh practice cilium shell   # ssh to practice-cilium and sudo -i
./lab.sh practice cilium reset   # back to a fresh Cilium cluster
./lab.sh practice cilium down --yes   # wipes that cluster and keeps the VM
```

Here, `down` never deletes a VM; the VMs belong to your hypervisor. It runs `kubeadm reset` and reverses the task changes. The seventh variable, `PRACTICE_SSH_OPTS`, passes additional options to `ssh`, such as a separate known hosts file. Remove `PRACTICE_PLATFORM=vms` from `lab.env` to return to the kind cluster on `pe-lab`.

### What the test run measured

The test ran on a Proxmox host with an Intel i7-12700T and 15 GB of memory; the nodes therefore ran on amd64. On two new VMs, `create.sh` built the cluster in 3 minutes 26 seconds, including the wait for cloud-init to finish its first-boot package upgrade. `reset.sh` took between 2 minutes 35 seconds and 4 minutes 33 seconds. With the cluster idle, `cks-cp` used 1.0 GB of memory and `cks-w1` used 0.6 GB. All 65 security tasks and all three security practice exams passed in this setup. For a new `practice-cilium`, `./lab.sh practice cilium up` built the Cilium cluster in 81 seconds and `reset` took 3 minutes 27 seconds. The four Cilium tasks and task 3 of exams 5 and 6 failed after setup, then passed after applying the solution. If `apt` hangs on the VMs, change `http://` to `https://` in `/etc/apt/sources.list.d/ubuntu.sources`.

## Where each task runs

Some tasks need a machine with its own kernel. On a Mac, every module 4.7 task runs on the Lima VM `cks-lima`, built by the [guide](../README.md#the-vm-for-the-kernel-tasks). On Proxmox, AppArmor and kernel-module tasks use `cks-w1`, while Cilium tasks use `practice-cilium`:

| Task | On a Mac | On Proxmox |
|---|---|---|
| 4.7.1 to 4.7.3, Cilium policies | `cks-lima` | `practice-cilium` |
| 4.7.4, a kernel module | `cks-lima` | `cks-w1` |
| 4.7.5, WireGuard with Cilium | `cks-lima` | `practice-cilium` |
| 4.7.6 and 4.7.7, AppArmor | `cks-lima` | `cks-w1` |
| Practice exam 5 task 9, AppArmor | `cks-lima` | `cks-w1` |
| Practice exam 6 task 10, a kernel module | `cks-lima` | `cks-w1` |
| Practice exams 5 and 6, task 3, Cilium | `cks-lima` | `practice-cilium` |

Task instructions name `cks-lima`. For AppArmor and kernel-module tasks on Proxmox, use `cks-w1` instead: load the profile or write the modprobe rule there, and run `kubectl` on `cks-cp`. The control plane keeps its taint, so the pods land on `cks-w1` anyway. AppArmor confines a container only on a node where the profile has been loaded.

Cilium tasks require a cluster that uses Cilium as its network plugin; the practice cluster uses Calico. On Proxmox, the separate Cilium cluster runs on the third VM, `practice-cilium`. In those task instructions, use `practice-cilium` wherever they say `cks-lima`, and open its shell with `./lab.sh practice cilium shell`. Run `./lab.sh practice cilium up` before the first Cilium task. Until then, a task stops with a message naming that command. On a 16 GB host, `pe-lab` and all three small VMs cannot run together, so stop `cks-cp` and `cks-w1` while `practice-cilium` runs, as the [guide](../README.md#proxmox) explains.
