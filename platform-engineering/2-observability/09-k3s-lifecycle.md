# Module 2.9: k3s certificates, backups and upgrades

> New to a term here, like VirtualService or waypoint? The [glossary](../glossary.md) explains every Istio resource and term in this course.

**Before this module:** [module 2.8](08-nodes-and-cleanup.md) helps. This module covers plain Kubernetes operations, except for one surprise in step 4.

**You need:** the lab running (`./lab.sh start` starts or repairs it), `openssl`, and internet access for the newer k3s image. Steps 2 and 4 restart k3s, and step 4 breaks the mesh on purpose until step 5 repairs it. Finish other modules' exercises first.

Certificates, backups, and upgrades all affect whether a cluster remains usable over time. A certificate can expire, a backup may not restore, and even a patch upgrade can expose a dependency that was hidden before. This module checks and renews k3s certificates, backs up and restores its datastore, then upgrades the lab and repairs the mesh disruption that follows.

**The upgrade is one-way.** After step 4 the lab runs k3s v1.31.14, and the rest of the course works on it. To return to the course version, rebuild: `./lab.sh down --yes && ./lab.sh up`.

Time: about 60 minutes.

## Concept: where k3s keeps its state

k3s packs a whole Kubernetes control plane into one binary, and on the lab's node it keeps its state in these places:

| What | Where | Notes |
|---|---|---|
| Cluster state, every object | `/var/lib/rancher/k3s/server/db/state.db` | SQLite, the default for a single server |
| The server token | `/var/lib/rancher/k3s/server/token` | encrypts parts of the datastore. A backup is useless without it |
| Certificates and keys | `/var/lib/rancher/k3s/server/tls/` | client and server certificates, and the CAs that signed them |
| containerd's config | `/var/lib/rancher/k3s/agent/etc/containerd/config.toml` | k3s writes it on every start. You'll read it in step 4 |

The backup method depends on the datastore:

- With several servers, k3s switches to embedded etcd (`--cluster-init`), and `k3s etcd-snapshot save` takes the backups.
- With SQLite, a backup is a copy of the `db` folder and the token, taken while k3s stays down.

## Concept: certificates in k3s

| Certificate | Lifetime | Renewal |
|---|---|---|
| CAs (client CA, server CA) | 10 years | not automatic |
| Client and server certificates | 1 year | automatic: k3s renews any certificate within 120 days of expiry every time it starts |

So a k3s node that restarts at least once every eight months never sees an expired certificate, because any restart in the last 120 days of a certificate's year renews it. A node that runs for a year without a restart does see one, and then kubelets lose contact with the API server and `kubectl` gets `x509: certificate has expired`. As an early warning, k3s raises a Kubernetes Warning event, `CertificateExpirationWarning`, within 120 days of expiry.

`k3s certificate rotate` is a different tool, which replaces the keys, as you need after a key leaks. Step 2 shows what it changes and what it leaves alone.

## The bigger picture: why clusters fall behind

At the time of the test run for this module, the newest stable k3s was v1.37.2, while the lab ran v1.31. Each Kubernetes minor version gets patches for about 14 months, and you may move only one minor version at a time, so a cluster six versions behind needs six upgrades in a row, each with its own deprecations.

Clusters fall behind through a loop:

1. Every upgrade carries risk, so teams postpone it.
2. The next upgrade gets bigger and riskier.
3. Teams postpone that one too, and the loop starts again.

The way out is the same as for Istio in module 3.19: upgrade often, in small steps, with automation and a rehearsed rollback. In k3s and RKE2 the automation is the **system-upgrade-controller**, which works like this:

1. You write a `Plan` with a target version.
2. The controller cordons one node.
3. The controller upgrades that node, then moves on to the next one.

The upgrade in this module shows the other half of the job, knowing what depends on what. The lab's Istio 1.24 supports Kubernetes 1.28 to 1.31, so the lab may take any 1.31 patch, but not 1.32 until Istio moves first.

## Concept: how a pod gets its network, and how one missing file stops it

Step 4 breaks pod networking, so you need this picture first. A new pod has no network until a chain of small programs, the Container Network Interface (CNI) plugins, sets it up, and containerd runs the chain every time it creates a pod sandbox, the small container that holds the pod's network:

1. containerd reads the CNI config.
2. containerd runs each plugin in the config as a separate program, in order, from its plugin directory.
3. On the lab's node, flannel runs first and gives the pod an IP address.
4. istio-cni runs last and sets up ambient redirection.

Removing a sandbox runs the same chain backwards, with the command `DEL` instead of `ADD`. Here is what happens when the istio-cni plugin file is missing:

![The CNI chain stops when the istio-cni plugin file is missing, and flannel's lease stays](../../docs/diagrams/chapters/2.9-cni-chain.svg)

1. flannel's `ADD` succeeds, handing the pod an address and writing a lease file for it.
2. istio-cni's `ADD` fails, because the plugin isn't in the directory.
3. containerd cleans up by running `DEL` backwards, and it fails again at istio-cni.
4. The chain stops there, so flannel's `DEL` never runs, and the lease stays.

That leftover lease matters, because flannel's IP manager, called host-local IPAM (IP address management), keeps one file per handed-out address, and the node's range holds 254 addresses. Think of a hotel with 254 rooms where guests check in but never check out, so sooner or later no rooms are left. A missing plugin therefore does two kinds of damage:

- No new pod starts.
- Every failed attempt keeps an address.

Pods that already run keep working, because CNI runs only when a sandbox starts or stops. In k3d, though, a k3s restart restarts the whole node container, so every pod on that node needs a new sandbox at once.

## Why this way

**Why stop k3s for a backup?** SQLite keeps recent changes in a write-ahead log (`state.db-wal`) next to the main file, so if you copy the files while k3s writes to them, the log and the main file in your backup may not match. While k3s stays down, the three files (`state.db`, `-wal`, `-shm`) form a consistent set, while with etcd, `k3s etcd-snapshot save` takes a consistent snapshot while the cluster runs.

**Why does a restore rewind everything?** The datastore holds every object, from Deployments and Secrets to ArgoCD's Applications, so restoring it puts the whole cluster back to the moment of the backup and anything created afterwards disappears. That's why GitOps matters too, because with this lab's config in Git, ArgoCD re-applies the desired state after a restore.

**Why does the upgrade run as a privileged Job?** The Job replaces the k3s binary on the node itself and restarts k3s, so it mounts the node's file system and runs with host namespaces, which needs those rights. In k3d, k3s is the container's main process, so when k3s restarts, Docker restarts the whole node container.

## Do it

### 1. Check the certificates

**Command**

```bash
docker exec k3d-k8s-lab-server-0 k3s certificate check --output table
```

**Result**

```text
time="2026-11-15T11:22:42Z" level=info msg="Server detected, checking agent and server certificates"

CERTIFICATE                      SUBJECT                                             STATUS  EXPIRES
-----------                      -------                                             ------  -------
client-kubelet.crt               CN=system:node:k3d-k8s-lab-server-0,O=system:nodes  OK      2027-11-15T11:16:03Z
client-kubelet.crt               CN=k3s-client-ca@1794741362                         OK      2036-11-12T11:16:02Z
...
client-controller.crt            CN=system:kube-controller-manager                   OK      2027-11-15T11:16:02Z
client-controller.crt            CN=k3s-client-ca@1794741362                         OK      2036-11-12T11:16:02Z

```

**Command**

```bash
kubectl config view --raw -o jsonpath='{.users[?(@.name=="admin@k3d-k8s-lab")].user.client-certificate-data}' | base64 -d | openssl x509 -noout -subject -enddate
```

**Result**

```text
subject=O=system:masters, CN=system:admin
notAfter=Nov 15 11:16:02 2027 GMT

```

**Command**

```bash
kubectl get events -A --field-selector reason=CertificateExpirationWarning
```

**Result**

```text
No resources found
```

**What you should see.** A table of every certificate file with its subject and expiry date, where client and server certificates expire a year from the day the lab was built and the CAs in ten years. The columns differ between k3s versions, and after the upgrade in step 4 the same command adds `RESIDUAL TIME` and `STATUS`. Your kubeconfig's admin certificate shows the same one-year date, and you see no warning events yet.

### 2. Rotate them

**Command**

```bash
key() { docker exec k3d-k8s-lab-server-0 cat /var/lib/rancher/k3s/server/tls/$1 | openssl x509 -noout -pubkey | openssl sha256; }
```

**Result**

```text
No output.
```

**Command**

```bash
key client-admin.crt; key client-ca.crt
```

**Result**

```text
SHA2-256(stdin)= 17f2b93c3aad80743e17948de0ea187ff073c1c3c77f4c8a8ed430179717d71c
SHA2-256(stdin)= ef0e4e73ad333dd189bc0bb08d0d7a849ef02a2580e9c3028b53caaf181695b5

```

**Command**

```bash
docker exec k3d-k8s-lab-server-0 k3s certificate rotate
```

**Result**

```text
time="2026-11-15T11:22:42Z" level=info msg="Server detected, rotating agent and server certificates"
time="2026-11-15T11:22:42Z" level=info msg="Rotating dynamic listener certificate"
...
time="2026-11-15T11:22:42Z" level=info msg="Successfully backed up certificates to /var/lib/rancher/k3s/server/tls-1794741762, please restart k3s server or agent to rotate certificates"

```

**Command**

```bash
docker restart k3d-k8s-lab-server-0
```

**Result**

```text
k3d-k8s-lab-server-0

```

**Command**

```bash
./lab.sh start
```

**Result**

```text
Restarting cluster k8s-lab through k3d so it can repair CoreDNS
kubectl context is k3d-k8s-lab
Waiting for istio-cni and ztunnel
Recreating observability/alertmanager-kube-prometheus-stack-alertmanager-0: its network came up before the mesh was ready
...
Waiting for every pod to become Ready (up to 3 minutes)
All pods are Ready. The shop is at http://localhost:8080. Run ./lab.sh ui for the other UIs.

```

**Command**

```bash
key client-admin.crt; key client-ca.crt
```

**Result**

```text
SHA2-256(stdin)= 1e7da96ab8227410a160a6c0da030ba243a9482ca2308b642f3e9aea5db8744c
SHA2-256(stdin)= ef0e4e73ad333dd189bc0bb08d0d7a849ef02a2580e9c3028b53caaf181695b5

```

**Command**

```bash
docker exec k3d-k8s-lab-server-0 k3s certificate check --output table | grep "system:admin"
```

**Result**

```text
time="2026-11-15T11:24:56Z" level=info msg="Server detected, checking agent and server certificates"
client-admin.crt                 CN=system:admin,O=system:masters                    OK      2027-11-15T11:22:53Z

```

**Command**

```bash
kubectl get nodes
```

**Result**

```text
NAME                   STATUS   ROLES                  AGE     VERSION
k3d-k8s-lab-server-0   Ready    control-plane,master   8m52s   v1.31.5+k3s1
```

**What you should see.** Three things stand out:

- The admin certificate has a new key.
- The client CA keeps its old key.
- `kubectl` still works, because a trusted CA still signs your kubeconfig's certificate.

The expiry date didn't move in the test run, though, because rotation and renewal are different jobs: rotation replaces keys, while renewal extends dates and happens at startup within 120 days of expiry. The old certificates sit in a backup folder, `/var/lib/rancher/k3s/server/tls-<timestamp>`.

### 3. Back up and restore the datastore

**Command**

```bash
B=/tmp/k3s-backup; rm -rf $B; mkdir -p $B
```

**Result**

```text
No output.
```

**Command**

```bash
kubectl -n default create configmap before-backup --from-literal=note="made before the backup"
```

**Result**

```text
configmap/before-backup created

```

**Command**

```bash
k3d cluster stop k8s-lab
```

**Result**

```text
INFO[0000] Stopping cluster 'k8s-lab'
INFO[0020] Stopped cluster 'k8s-lab'

```

**Command**

```bash
docker cp k3d-k8s-lab-server-0:/var/lib/rancher/k3s/server/db $B/
```

**Result**

```text
Successfully copied 72.7MB to /tmp/k3s-backup/

```

**Command**

```bash
docker cp k3d-k8s-lab-server-0:/var/lib/rancher/k3s/server/token $B/token
```

**Result**

```text
Successfully copied 97B (transferred 2.05kB) to /tmp/k3s-backup/token

```

**Command**

```bash
ls -la $B/db
```

**Result**

```text
total 142040
drwx------@ 6 test  wheel       192 Nov 15 11:16 .
drwxr-xr-x@ 4 test  wheel       128 Nov 15 11:25 ..
drwx------@ 3 test  wheel        96 Nov 15 11:16 etcd
-rw-r--r--@ 1 test  wheel  65568768 Nov 15 11:25 state.db
-rw-r--r--@ 1 test  wheel     32768 Nov 15 11:25 state.db-shm
-rw-r--r--@ 1 test  wheel   7119392 Nov 15 11:25 state.db-wal

```

**Command**

```bash
k3d cluster start k8s-lab && ./lab.sh start
```

**Result**

```text
INFO[0000] Using the k3d-tools node to gather environment information
INFO[0000] Starting new tools node...
INFO[0000] Starting node 'k3d-k8s-lab-tools'
...
Recreating shop/waypoint-b9b76876f-x97ch: its network came up before the mesh was ready
Waiting for every pod to become Ready (up to 3 minutes)
All pods are Ready. The shop is at http://localhost:8080. Run ./lab.sh ui for the other UIs.
```

Now change the cluster, as if something went wrong:

**Command**

```bash
kubectl -n default create configmap after-backup --from-literal=note="made after the backup"
```

**Result**

```text
configmap/after-backup created

```

**Command**

```bash
kubectl -n default delete configmap before-backup
```

**Result**

```text
configmap "before-backup" deleted
```

Then restore the backup:

**Command**

```bash
k3d cluster stop k8s-lab
```

**Result**

```text
INFO[0000] Stopping cluster 'k8s-lab'
INFO[0020] Stopped cluster 'k8s-lab'

```

**Command**

```bash
docker cp $B/db/. k3d-k8s-lab-server-0:/var/lib/rancher/k3s/server/db/
```

**Result**

```text
Successfully copied 72.7MB (transferred 72.7MB) to k3d-k8s-lab-server-0:/var/lib/rancher/k3s/server/db/

```

**Command**

```bash
docker cp $B/token k3d-k8s-lab-server-0:/var/lib/rancher/k3s/server/token
```

**Result**

```text
Successfully copied 97B (transferred 2.05kB) to k3d-k8s-lab-server-0:/var/lib/rancher/k3s/server/token

```

**Command**

```bash
k3d cluster start k8s-lab && ./lab.sh start
```

**Result**

```text
INFO[0000] Using the k3d-tools node to gather environment information
INFO[0000] Starting new tools node...
INFO[0000] Starting node 'k3d-k8s-lab-tools'
...
Recreating shop/waypoint-b9b76876f-x97ch: its network came up before the mesh was ready
Waiting for every pod to become Ready (up to 3 minutes)
All pods are Ready. The shop is at http://localhost:8080. Run ./lab.sh ui for the other UIs.

```

**Command**

```bash
kubectl -n default get configmaps | grep backup
```

**Result**

```text
before-backup        1      4m22s
```

**What you should see.** The backup folder holds `state.db` (about 70 MB in the test run) plus `state.db-wal` and `state.db-shm`. After the restore, `before-backup` is back and `after-backup` is gone, because the cluster returned to the moment of the backup. Clean up with `kubectl -n default delete configmap before-backup`.

### 4. Upgrade k3s, and watch the mesh break

Keep the shop in view in a second terminal:

**Command**

```bash
while true; do echo "$(date +%T) $(curl -s -o /dev/null -m 3 -w '%{http_code}' http://localhost:8080/api/orders)"; sleep 1; done
```

**Result**

```text
11:29:18 200
11:29:19 200
...
11:29:39 200
11:29:40 000
11:29:41 000
11:29:42 000
...
11:30:08 000
```

The loop prints one line per second until you press Ctrl-C, and the transcript shows an excerpt from the whole of step 4, where the lines turned from `200` to `000` about 20 seconds after the plan started.

Install the system-upgrade-controller and give it a plan:

**Command**

```bash
SUC=https://github.com/rancher/system-upgrade-controller/releases/download/v0.20.2
```

**Result**

```text
No output.
```

**Command**

```bash
kubectl apply -f $SUC/crd.yaml -f $SUC/system-upgrade-controller.yaml
```

**Result**

```text
customresourcedefinition.apiextensions.k8s.io/plans.upgrade.cattle.io created
namespace/system-upgrade created
serviceaccount/system-upgrade created
role.rbac.authorization.k8s.io/system-upgrade-controller created
clusterrole.rbac.authorization.k8s.io/system-upgrade-controller created
clusterrole.rbac.authorization.k8s.io/system-upgrade-controller-drainer created
rolebinding.rbac.authorization.k8s.io/system-upgrade created
clusterrolebinding.rbac.authorization.k8s.io/system-upgrade created
clusterrolebinding.rbac.authorization.k8s.io/system-upgrade-drainer created
configmap/default-controller-env created
deployment.apps/system-upgrade-controller created

```

**Command**

```bash
kubectl -n system-upgrade rollout status deploy/system-upgrade-controller
```

**Result**

```text
deployment "system-upgrade-controller" successfully rolled out

```

**Command**

```bash
kubectl apply -f platform-engineering/manifests/2.9-upgrade-plan.yaml
```

**Result**

```text
plan.upgrade.cattle.io/server-plan created

```

**Command**

```bash
kubectl -n system-upgrade get plans,jobs
```

**Result**

```text
NAME                                 IMAGE                 CHANNEL   VERSION         COMPLETE   MESSAGE
plan.upgrade.cattle.io/server-plan   rancher/k3s-upgrade             v1.31.14+k3s1   False

NAME                                                                        STATUS    COMPLETIONS   DURATION   AGE
job.batch/apply-server-plan-on-k3d-k8s-lab-server-0-with-c1647c0365-7d8fe   Running   0/1           8s         8s

```

**Command**

```bash
kubectl get nodes -w            # watch the version change, then Ctrl-C
```

**Result**

```text
NAME                   STATUS                     ROLES                  AGE   VERSION
k3d-k8s-lab-server-0   Ready,SchedulingDisabled   control-plane,master   13m   v1.31.5+k3s1
```

Here the watch stopped by itself when the upgrade restarted the API server, before the new version showed, so run `kubectl get nodes` again to see `v1.31.14+k3s1`.

**What you should see.** A Job named `apply-server-plan-on-...` runs, and within about 20 seconds the node reports `v1.31.14+k3s1` and the plan shows `Complete`, so the upgrade looks like a success.

Now look at the second terminal and at the pods:

**Command**

```bash
kubectl get pods -A | grep -vE "Running|Completed"
```

**Result**

```text
NAMESPACE        NAME                                                              READY   STATUS              RESTARTS       AGE
argocd           argocd-repo-server-9dbff86d5-6vmhb                                0/1     Unknown             0              4m40s
kube-system      coredns-5c5cd8fc79-545ss                                          0/1     ContainerCreating   0              4s
kube-system      coredns-ccb96694c-ztsn2                                           1/1     Terminating         1 (11s ago)    4m39s
kube-system      local-path-provisioner-5cf85fd84d-zp9nt                           0/1     Terminating         1 (11s ago)    4m38s
kube-system      local-path-provisioner-646d4d78cb-9tdc5                           0/1     ContainerCreating   0              4s
kube-system      metrics-server-564cb4ff68-dbv56                                   0/1     ContainerCreating   0              4s
kube-system      metrics-server-5985cbc9d7-rdr47                                   0/1     Terminating         1 (11s ago)    4m38s
kube-system      svclb-shop-gateway-istio-3f04f073-jms8r                           0/2     Terminating         10 (11s ago)   12m
observability    alertmanager-kube-prometheus-stack-alertmanager-0                 0/2     Unknown             0              106s
observability    prometheus-kube-prometheus-stack-prometheus-0                     0/2     Unknown             0              106s
shop-ingress     shop-gateway-istio-67ddbc7479-7zhpc                               0/1     ContainerCreating   0              2s
shop             waypoint-7f8ffdcbcb-krpcw                                         0/1     ContainerCreating   0              2s
system-upgrade   apply-server-plan-on-k3d-k8s-lab-server-0-with-c1647c0365-8x4q6   0/1     Init:0/1            0              1s
system-upgrade   apply-server-plan-on-k3d-k8s-lab-server-0-with-c1647c0365-dxdrd   0/1     Unknown             0              24s

```

**Command**

```bash
docker logs --since 3m k3d-k8s-lab-server-0 2>&1 | grep -o 'failed (add): [^"]*' | sort | uniq -c
```

**Result**

```text
   6 failed (add): failed to find plugin \
   2 failed (add): failed to find plugin \\\
  78 failed (add): unable to push CNI event (status code 500): partial add error: no ztunnel connection
  26 failed (add): unable to push CNI event (status code 500): partial add error: no ztunnel connection\\n\
```

**What you should see.** The shop stops answering, pods hang in `ContainerCreating` and `Terminating`, and the node's log repeats two errors:

- `failed to find plugin "istio-cni"`
- a little later, `no IP addresses available in range set: 10.42.0.1-10.42.0.254`

In the run above, the log was read early, so it already showed the missing plugin, plus `no ztunnel connection` while ztunnel restarted, but the addresses had not run out yet.

### 5. Find out why, and repair it

Compare where containerd looks for CNI plugins with where Istio put its plugin:

**Command**

```bash
docker exec k3d-k8s-lab-server-0 grep -n "bin_dir" /var/lib/rancher/k3s/agent/etc/containerd/config.toml
```

**Result**

```text
31:  bin_dirs = ["/var/lib/rancher/k3s/data/cni"]

```

**Command**

```bash
helm -n istio-system get values istio-cni -o json | grep -o '"cniBinDir":"[^"]*"'
```

**Result**

```text
"cniBinDir":"/bin"
```

**What you should see.** containerd now searches `/var/lib/rancher/k3s/data/cni`, written as `bin_dirs = [...]`, which is containerd 2's format, while Istio's plugin still sits in `/bin`, where k3s 1.31.5 used to look. The patch release moved the plugin directory and left Istio's plugin behind, and the damage then follows the chain from the concept section:

1. Every pod start and stop calls a plugin that isn't there.
2. Each half-finished attempt keeps an IP address.
3. Sooner or later, flannel runs out of all 254 addresses.

Repair it in three steps:

**Command**

```bash
./lab.sh up            # re-reads the plugin directory and moves istio-cni there
```

**Result**

```text

==> Checking prerequisites
 ok  kubectl found at /usr/local/bin/kubectl
 ok  helm found at /opt/homebrew/bin/helm
 ok  k3d found at /opt/homebrew/bin/k3d
 ok  git found at /usr/bin/git
...
  HBONE tunnel 15008, ztunnel metrics 15020, istiod xDS 15012, istiod metrics 15014

Next steps
  ./lab.sh test                                 send 100 requests and print the version split
  kubectl apply -f manifests/scenarios/a-canary-httproute.yaml
  README.md is the guide: everyday commands, the course, and help when something breaks

```

**Command**

```bash
./platform-engineering/fix-ip-leases.sh         # frees the IPs that no pod holds
```

**Result**

```text
IP leases on k3d-k8s-lab-server-0: 250 before, 32 after (pods hold 32)

```

**Command**

```bash
./lab.sh start                # recreates mesh pods that came up during the outage
```

**Result**

```text
Cluster k8s-lab is running and CoreDNS is healthy.
kubectl context is k3d-k8s-lab
Waiting for istio-cni and ztunnel
Waiting for every pod to become Ready (up to 3 minutes)
Waiting again (up to 3 minutes)
Still not ready:
  system-upgrade/apply-server-plan-on-k3d-k8s-lab-server-0-with-c1647c0365-dxdrd
```

**What you should see.** Each script shows its effect:

1. `provision.sh` reports `containerd searches /var/lib/rancher/k3s/data/cni for CNI plugins`.
2. The lease script frees the leaked addresses.
3. After `start.sh`, the shop answers `200` again.

In the test runs the lease count dropped to 35 and to 32, each time exactly the addresses that running pods held. In the run above, `start.sh` still listed the upgrade Job's old pod, stuck in `Unknown`, and exited with an error, but that pod belongs to the finished plan, not to the shop, which answered `200` again.

## Investigate

1. Your production cluster upgrades with the same Plan. Which three things would have caught this outage before it reached users?
2. Why did the system-upgrade-controller report the upgrade as `Complete`, while every new pod failed?
3. A colleague wants to restore last night's datastore backup to undo one deleted Deployment. What's wrong with that plan?
4. Your nodes run for 14 months without a restart. What happens, and how do you find out in advance?

<details>
<summary>Answers</summary>

1. Three things would have caught it:
   - A staging cluster that takes every upgrade a week earlier, with the same Istio version.
   - The release notes of every patch in between, which list component updates such as containerd.
   - A check after each node's upgrade that a new pod on that node starts and serves traffic, before the plan moves to the next node. With `concurrency: 1`, a failed check stops the damage at one node.
2. The plan's job was to replace the k3s binary and get the node back to `Ready`, and both happened, while nothing in the plan checks the workloads. "Upgrade done" and "cluster healthy" are separate checks, and only the second one matters to users.
3. A datastore restore rewinds the whole cluster, so every change since the backup disappears, not just the deleted Deployment. To bring back one object, re-apply it from Git, which ArgoCD would do here on its own, or restore it with a tool that backs up individual objects, such as Velero.
4. The client and server certificates expire after 12 months, because k3s renews them only at startup, so kubelets lose contact with the API server and `kubectl` fails with `x509: certificate has expired`. To find out in advance, use one of these:
   - Watch for `CertificateExpirationWarning` events.
   - Alert on certificate expiry from Prometheus.
   - Restart (or upgrade) each node more often than every eight months.

</details>

## Clean up

**Command**

```bash
./platform-engineering/reset.sh
```

**Result**

```text
Removing course rules from the shop namespace
Applying the baseline Istio config from manifests/istio
Turning off the backend experiment settings
Asking ArgoCD to sync istio-config from Git
Done. Baseline: 100% of backend traffic to v1, no faults, no extra rules.
```

This removes the backup marker ConfigMaps, while the k3s upgrade stays, so to return to v1.31.5 you rebuild the lab.
