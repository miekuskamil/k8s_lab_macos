# Timed practice exam 6: security, a broken control plane

> New to a term here? The [glossary](../glossary.md#the-practice-cluster-and-the-security-modules) explains every term the security modules use.

**Before this practice exam:** complete [practice exam 5](practice-exam-5.md) under time, then reset the [practice cluster](../practice-cluster.md) and the [Lima VM](../../README.md#the-vm-for-the-kernel-tasks).

This is the hardest of the three exams. At the start, the API server will not start, the scheduler and controller manager have crashed, every caller is cluster-admin, and Secrets are encrypted with a key you must retire. The task list does not tell you what to fix first. Use the dependencies between the layers to choose an order. You have 2 hours for 17 tasks worth 100 points across the OrbStack cluster and the Lima VM.

## Rules

1. Start with clean clusters. Run both reset commands and setup from your Mac:

**Command**

```bash
./lab.sh practice reset && ./platform-engineering/practice/cluster/lima.sh reset
```

**Result**

```text
   Deleting cluster "practice" ...
   ...
   === 1/6 node image practice-node:v1.37.1
   ...
   === 6/6 ingress-nginx 1.15.1 on NodePorts 30080 and 30443
   ...
   === ready
   ...
   === wiping the cluster on cks-lima
   ...
   === 4/4 Cilium 1.20.4
   ...
   cluster ready
```

**Command**

```bash
./lab.sh exam setup 6
```

**Result**

```text
   == setting up task 11: Rotate to a new provider
   == setting up task 2: One port range, two selectors
   ...
   Ready. The clock runs from now: 2 hours. Open platform-engineering/4-security/practice-exam-6.md.
   Score yourself at any time with ./lab.sh exam score 6
```

   In the final test run, the practice cluster reset took 95 seconds, the Lima reset took 2 minutes 6 seconds, and setup took 1 minute 26 seconds. Setup breaks the control plane in its last steps, so it does not wait for pods to start.

   On [Proxmox](../practice-cluster.md#the-practice-cluster-on-proxmox-vms), run the same steps in `./lab.sh shell` on `pe-lab`, replacing the Lima reset with `./lab.sh practice cilium reset`. Setup needs `cks-cp`, `cks-w1`, the Cilium VM `practice-cilium` and `pe-lab` running together, using about 17 GB of memory. Task 3 runs on `practice-cilium`.

2. The timer starts when `setup.sh` ends. `score.sh` reports the elapsed time in minutes.
3. Work only on the nodes, using `./lab.sh practice shell`, `./lab.sh practice shell worker` and `./platform-engineering/practice/cluster/lima.sh shell`. On Proxmox, use `./lab.sh practice cilium shell`. Use only the documentation allowed in the exam.
4. Do not open the solutions while the timer is running. The score is useful only if you worked without them.
5. Score from your Mac with `./lab.sh exam score 6`. To score selected tasks, run a command such as `./lab.sh exam score 6 1 13`.

## Tasks

| # | Task | Points | Module | Host |
|---|---|---|---|---|
| 1 | Pods stay Pending | 8 | 39 | practice-control-plane |
| 2 | One port range, two selectors | 5 | 38 | practice-control-plane |
| 3 | Keep a job off the internet | 6 | 38 | cks-lima |
| 4 | CIS findings and etcd TLS | 6 | 38 | practice-control-plane |
| 5 | An Ingress for two hosts | 4 | 38 | practice-control-plane |
| 6 | A role that grows by itself | 6 | 39 | practice-control-plane |
| 7 | Old tokens and mounted ones | 5 | 39 | practice-control-plane |
| 8 | Everyone is admin | 5 | 39 | practice-control-plane |
| 9 | SSH the right way | 4 | 40 | practice-worker |
| 10 | Kernel modules nobody needs | 4 | 40 | cks-lima |
| 11 | Rotate to a new provider | 8 | 41 | practice-control-plane |
| 12 | gVisor where it exists | 5 | 41 | practice-control-plane |
| 13 | The API server doesn't start | 8 | 42 | practice-control-plane |
| 14 | Delete what's vulnerable | 5 | 42 | practice-control-plane |
| 15 | Tune Falco and act on it | 8 | 43 | practice-worker, practice-control-plane |
| 16 | An audit policy for one team | 7 | 43 | practice-control-plane |
| 17 | seccomp and a read-only root | 6 | 43 | practice-worker, practice-control-plane |

### Task 1: Pods stay Pending (8 points)

**Host:** `practice-control-plane`.

> Deployment `shop` in namespace `m3-app` must scale to 4 replicas, and the new pods never appear. Repair the control plane. Don't change what the components did before somebody edited them.

<details>
<summary>Solution</summary>

At first, `kubectl` fails because of task 13. Fix that task, then inspect the control-plane pods:

**Command**

```bash
k -n kube-system get pods -l tier=control-plane
```

**Result**

```text
NAME                             READY   STATUS             RESTARTS      AGE
etcd-practice-control-plane                      1/1     Running            10            9m37s
kube-apiserver-practice-control-plane            1/1     Running            0             4s
kube-controller-manager-practice-control-plane   0/1     CrashLoopBackOff   1 (10s ago)   27s
kube-scheduler-practice-control-plane            0/1     CrashLoopBackOff   5 (68s ago)   9m37s
```

**Command**

```bash
k -n kube-system logs kube-controller-manager-practice-control-plane | tail -2
```

**Result**

```text
I1115 21:06:14.835680       1 leaderelection.go:304] "Failed to renew lease" lock="kube-system/kube-controller-manager" err="context canceled"
E1115 21:06:14.835729       1 controllermanager.go:413] "leaderelection lost/stopped"
```

**Command**

```bash
k -n kube-system logs kube-scheduler-practice-control-plane | tail -2
```

**Result**

```text
Error: invalid argument "127.0.0.1:10259" for "--bind-address" flag: failed to parse IP: "127.0.0.1:10259"
```

The scheduler reported this in the test run:

```
Error: invalid argument "127.0.0.1:10259" for "--bind-address" flag: failed to parse IP: "127.0.0.1:10259"
```

After the API server returned, the controller manager reported:

```
"Error building controllers" err="error parsing root-ca-file at /etc/kubernetes/pki/ca.pem: open /etc/kubernetes/pki/ca.pem: no such file or directory"
```

Someone added a second `--bind-address` line with a port. The last copy of a flag wins, and a bind address accepts only an IP address, so the scheduler exits. Remove that line from `kube-scheduler.yaml`. In `kube-controller-manager.yaml`, set `--root-ca-file=/etc/kubernetes/pki/ca.crt`. Fix the controller manager first: without it, the Deployment cannot create ReplicaSet pods, and new namespaces do not get a `default` ServiceAccount. Then run `k -n m3-app scale deploy shop --replicas=4`.

</details>

### Task 2: One port range, two selectors (5 points)

**Host:** `practice-control-plane`.

> Pod `metrics` in namespace `m3-svc` listens on TCP 9100, 9150, 9200 and 9300. Create a NetworkPolicy `metrics-scrape` so that only pods labelled `app=prometheus` in namespaces labelled `team=observability` reach it, and only on ports 9100 to 9200. Use one port entry.

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: metrics-scrape, namespace: m3-svc}
spec:
  podSelector: {matchLabels: {app: metrics}}
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector: {matchLabels: {team: observability}}
      podSelector: {matchLabels: {app: prometheus}}
    ports: [{protocol: TCP, port: 9100, endPort: 9200}]
```

The check tests two cases: `grafana` has the right namespace but the wrong label, while a `prometheus` pod has the right label in a namespace without the required label. Both must stay out, which requires both selectors to be in one item.

</details>

### Task 3: Keep a job off the internet (6 points)

**Host:** `cks-lima`.

> In namespace `m3-egress`:
>
> 1. CiliumNetworkPolicy `no-world` denies egress from every pod to everything outside the cluster.
> 2. Pod `job` may reach the Kubernetes API server, pod `web` on TCP port 80, and DNS. Nothing else, not even pod `other`. Name the policy as you like.

<details>
<summary>Solution</summary>

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata: {name: no-world, namespace: m3-egress}
spec:
  endpointSelector: {}
  egressDeny: [{toEntities: [world]}]
---
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata: {name: job-egress, namespace: m3-egress}
spec:
  endpointSelector: {matchLabels: {app: job}}
  egress:
  - toEntities: [kube-apiserver]
  - toEndpoints: [{matchLabels: {app: web}}]
    toPorts: [{ports: [{port: "80", protocol: TCP}]}]
  - toEndpoints: [{matchLabels: {k8s:io.kubernetes.pod.namespace: kube-system, k8s-app: kube-dns}}]
    toPorts: [{ports: [{port: "53", protocol: ANY}]}]
```

See [module 4.7, task 3](07-kernel-and-host-security.md#task-3-entities-and-an-explicit-deny-with-cilium) for Cilium entities and deny rules.

</details>

### Task 4: CIS findings and etcd TLS (6 points)

**Host:** `practice-control-plane`.

> Fix kube-bench checks 1.2.15 and 1.3.2 on `practice-control-plane`. Also make etcd accept only TLS 1.3. The control plane keeps running.

<details>
<summary>Solution</summary>

Set `--profiling=false` in the API server and controller manager manifests. Set `--tls-min-version=TLS1.3` in etcd's manifest. Change etcd first and wait for it, then restart the API server, as described in [module 4.1, task 12](01-setting-up-a-secure-cluster.md#task-12-tls-versions-and-ciphers-for-the-api-server-and-etcd). Confirm with `kube-bench run --targets master --check 1.2.15,1.3.2`.

</details>

### Task 5: An Ingress for two hosts (4 points)

**Host:** `practice-control-plane`.

> Namespace `m3-web` runs Services `shop` and `blog` on port 80. `/root/mock/m3.crt` and `/root/mock/m3.key` hold one certificate for both `shop.m3.local` and `blog.m3.local`. Create an Ingress `sites` with class `nginx` that serves both hosts over HTTPS with it.

<details>
<summary>Solution</summary>

**Command**

```bash
k -n m3-web create secret tls m3-tls --cert=/root/mock/m3.crt --key=/root/mock/m3.key
```

**Result**

```text
secret/m3-tls created
```

**Command**

```bash
k -n m3-web create ingress sites --class=nginx \
  --rule="shop.m3.local/*=shop:80,tls=m3-tls" --rule="blog.m3.local/*=blog:80,tls=m3-tls"
```

**Result**

```text
ingress.networking.k8s.io/sites created
```

**Command**

```bash
curl -sk --resolve blog.m3.local:30443:127.0.0.1 https://blog.m3.local:30443/
```

**Result**

```text
blog
```

One `tls` entry can list both hosts and use the same Secret. The certificate's subject alternative names include both hosts, so the controller can serve it for either one.

</details>

### Task 6: A role that grows by itself (6 points)

**Host:** `practice-control-plane`.

> ServiceAccount `viewer` in namespace `m3-ops` is bound to the aggregated ClusterRole `ops-view`. It may read Secrets, and it must not. It must also list Deployments in every namespace. Keep `ops-view` aggregating, and keep everything else `viewer` reads.

<details>
<summary>Solution</summary>

**Command**

```bash
k get clusterrole -l rbac.m3/aggregate=true
```

**Result**

```text
NAME         CREATED AT
ops-config   2026-11-15T21:01:53Z
ops-pods     2026-11-15T21:01:53Z
```

**Command**

```bash
k get clusterrole ops-config -o yaml        # configmaps and secrets
```

**Result**

```text
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
...
  labels:
    rbac.m3/aggregate: "true"
  name: ops-config
...
rules:
- apiGroups:
  - ""
  resources:
  - configmaps
  - secrets
  verbs:
  - get
  - list
```

Remove `secrets` from the rules in `ops-config`, leaving ConfigMaps readable. Then add a labelled ClusterRole for Deployments:

**Command**

```bash
k edit clusterrole ops-config                 # resources: [configmaps]
```

**Result**

```text
No output.
```

**Command**

```bash
k create clusterrole ops-deploys --verb=get,list,watch --resource=deployments.apps $do > d.yaml
```

**Result**

```text
No output.
```

**Command**

```bash
vim d.yaml                                    # labels: {rbac.m3/aggregate: "true"}
```

**Result**

```text
No output.
```

**Command**

```bash
k apply -f d.yaml
```

**Result**

```text
clusterrole.rbac.authorization.k8s.io/ops-deploys created
```

The transcript omits two editor sessions. The first removes `secrets` from `ops-config`; the second adds the label to `d.yaml`.

Deleting `ops-config` would also remove ConfigMap access, which the check detects. See [module 4.2, task 5](02-hardening-access-to-the-api.md#task-5-aggregated-clusterroles) for the explanation of aggregated roles.

</details>

### Task 7: Old tokens and mounted ones (5 points)

**Host:** `practice-control-plane`.

> In namespace `m3-ci`, delete every legacy service account token Secret. Make ServiceAccount `builder` mount no token by default, and make pod `build` run again without one. Keep the pod's name.

<details>
<summary>Solution</summary>

**Command**

```bash
k -n m3-ci delete secret --field-selector type=kubernetes.io/service-account-token
```

**Result**

```text
secret "builder-token" deleted from m3-ci namespace
```

**Command**

```bash
k -n m3-ci patch sa builder -p '{"automountServiceAccountToken": false}'
```

**Result**

```text
serviceaccount/builder patched
```

**Command**

```bash
k -n m3-ci get pod build -o yaml > build.yaml
```

**Result**

```text
No output.
```

**Command**

```bash
vim build.yaml           # delete the kube-api-access volume and its volumeMount
```

**Result**

```text
No output.
```

**Command**

```bash
k -n m3-ci replace --force -f build.yaml
```

**Result**

```text
pod "build" deleted from m3-ci namespace
pod/build replaced
```

The transcript omits the editor session.

The running pod keeps its existing token, so recreate it. The exported YAML lists the `kube-api-access-...` volume added by the API server. If that volume remains in the pod spec, it is still mounted, regardless of the ServiceAccount setting. Remove both the volume and its mount.

</details>

### Task 8: Everyone is admin (5 points)

**Host:** `practice-control-plane`.

> Every authenticated caller may do anything. Restore the authorizers kubeadm sets.

<details>
<summary>Solution</summary>

Set `--authorization-mode=Node,RBAC`, as in [module 4.2, task 12](02-hardening-access-to-the-api.md#task-12-an-api-server-that-allows-everything). The Node authorizer and RBAC will then decide requests instead of `AlwaysAllow`.

</details>

### Task 9: SSH the right way (4 points)

**Host:** `practice-worker`.

> sshd on `practice-worker` must refuse root logins and password logins, and forward no X11. It keeps running.

<details>
<summary>Solution</summary>

**Command**

```bash
sshd -T | grep -E '^(permitrootlogin|passwordauthentication|x11forwarding) '
```

**Result**

```text
permitrootlogin yes
passwordauthentication yes
x11forwarding yes
```

**Command**

```bash
grep -rnE '^(PermitRootLogin|PasswordAuthentication|X11Forwarding)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

**Result**

```text
/etc/ssh/sshd_config:99:X11Forwarding yes
/etc/ssh/sshd_config.d/05-vendor.conf:1:PasswordAuthentication yes
/etc/ssh/sshd_config.d/05-vendor.conf:2:PermitRootLogin yes
/etc/ssh/sshd_config.d/05-vendor.conf:3:X11Forwarding yes
```

All three values are set in `/etc/ssh/sshd_config.d/05-vendor.conf`, which sshd reads before the main file. Set each value to `no` in that file, then run `sshd -t && systemctl restart ssh`.

</details>

### Task 10: Kernel modules nobody needs (4 points)

**Host:** `cks-lima`.

> Unload the kernel modules `udf` and `dccp` on `cks-lima`, and make every later load fail. Use a file under `/etc/modprobe.d/`.

<details>
<summary>Solution</summary>

Write `install udf /bin/false`, `blacklist udf` and the same two lines for `dccp` in a file such as `/etc/modprobe.d/m3.conf`. Then run `modprobe -r udf dccp`. [Module 4.7, task 4](07-kernel-and-host-security.md#task-4-keep-a-kernel-module-out) explains these rules.

</details>

### Task 11: Rotate to a new provider (8 points)

**Host:** `practice-control-plane`.

> The API server encrypts Secrets with the `aescbc` key `legacy` from `/etc/kubernetes/enc/m3.yaml`. Move every Secret to a new `secretbox` key named `new`, then remove the `aescbc` provider from the file.

<details>
<summary>Solution</summary>

Follow the four steps from [module 4.4, task 5](04-hardening-workloads.md#task-5-rotate-the-encryption-key), but add a new provider instead of a new key. Put `secretbox` first and keep `aescbc` below it:

```yaml
  providers:
  - secretbox:
      keys:
      - name: new
        secret: <head -c 32 /dev/urandom | base64>
  - aescbc:
      keys:
      - name: legacy
        secret: <unchanged>
  - identity: {}
```

Restart the API server and run `k get secrets -A -o json | k replace -f -` to rewrite the Secrets. Then remove the `aescbc` block and restart once more. etcdctl should show `k8s:enc:secretbox:v1:new:` for each Secret.

</details>

### Task 12: gVisor where it exists (5 points)

**Host:** `practice-control-plane`.

> Label `practice-worker` with `runtime=gvisor`. Create a RuntimeClass `sandbox` for the handler `runsc` that sends its pods only to nodes with that label, and pod `scan` in namespace `m3-sbx` (image `busybox:1.36`, command `sleep 1d`) that uses it.

<details>
<summary>Solution</summary>

Add `scheduling.nodeSelector: {runtime: gvisor}` to the RuntimeClass, as in [module 4.4, task 9](04-hardening-workloads.md#task-9-a-sandbox-only-on-the-nodes-that-have-it). Then `k -n m3-sbx exec scan -- dmesg` should begin with `Starting gVisor...`.

</details>

### Task 13: The API server doesn't start (8 points)

**Host:** `practice-control-plane`.

> A colleague turned on ImagePolicyWebhook with the configuration `/etc/kubernetes/admission/m3.yaml`, and the API server hasn't answered since. Get it running with the plugin on and `defaultAllow: false`. The back end and its kubeconfig sit in `/etc/kubernetes/policy-webhook/`.

<details>
<summary>Solution</summary>

**Command**

```bash
crictl ps -a --name kube-apiserver
```

**Result**

```text
CONTAINER           IMAGE               CREATED              STATE               NAME                ATTEMPT             POD ID              POD                     NAMESPACE
ef0e95360c41f       98d6e75e244ec       About a minute ago   Exited              kube-apiserver      4                   a507ff2270144       kube-apiserver-practice-control-plane   kube-system
```

**Command**

```bash
crictl logs <id of the newest exited container>
```

**Result**

```text
I1115 21:04:10.180684       1 options.go:261] external host was not specified, using 192.168.117.2
W1115 21:04:10.180739       1 authentication.go:841] AnonymousAuth is not allowed with the AlwaysAllow authorizer. Resetting AnonymousAuth to false. You should use a different authorizer
I1115 21:04:10.182935       1 server.go:151] Version: v1.37.1
I1115 21:04:10.182950       1 server.go:153] "Golang settings" GOGC="" GOMAXPROCS="" GOTRACEBACK=""
E1115 21:04:10.448200       1 options.go:205] The manifest file is empty, ignoring.
E1115 21:04:10.459263       1 run.go:72] "command failed" err="failed to apply admission: couldn't init admission plugin \"ImagePolicyWebhook\": stat /etc/kubernetes/policy-webhook/kube.yaml: no such file or directory"
```

The transcript uses the ID of the newest exited container with `crictl logs`.

The last log line names a missing file. `ls /etc/kubernetes/policy-webhook/` shows `kubeconfig.yaml`, so correct `kubeConfigFile` in `/etc/kubernetes/admission/m3.yaml`. The API server still fails with `stat ... no such file or directory`, now for the correct file name. The manifest mounts `/etc/kubernetes/admission` into the pod but not `/etc/kubernetes/policy-webhook`. Add a `volumeMount` and `hostPath` volume, as shown in [module 4.5, task 5](05-supply-chain-security.md#task-5-allow-only-approved-registries). Do this task first; no other task on `practice-control-plane` works until the API server starts.

</details>

### Task 14: Delete what's vulnerable (5 points)

**Host:** `practice-control-plane`.

> Delete every Deployment in namespace `m3-prod` whose image has at least one CRITICAL vulnerability, as trivy reports it. Keep the others.

<details>
<summary>Solution</summary>

**Command**

```bash
k -n m3-prod get deploy -o custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[0].image
```

**Result**

```text
NAME      IMAGE
front     nginx:1.27-alpine
idle      registry.k8s.io/pause:3.10
session   redis:6.0.5
tools     busybox:1.36
```

**Command**

```bash
for img in redis:6.0.5 nginx:1.27-alpine registry.k8s.io/pause:3.10 busybox:1.36; do
```

**Result**

```text
  echo "$img $(trivy image --quiet --severity CRITICAL $img | grep -m1 Total)"
done
redis:6.0.5 Total: 17 (CRITICAL: 17)
nginx:1.27-alpine Total: 3 (CRITICAL: 3)
registry.k8s.io/pause:3.10 
busybox:1.36 
```

An earlier test run found 22 CRITICAL issues in `redis:6.0.5` and 3 in `nginx:1.27-alpine`, with none in the other two images. The newer database used for this transcript found 17 in redis. In either case, delete `session` and `front`:

**Command**

```bash
k -n m3-prod delete deploy session front
```

**Result**

```text
deployment.apps "session" deleted from m3-prod namespace
deployment.apps "front" deleted from m3-prod namespace
```

The check runs trivy and compares the results, so it can still pass when the database changes. Even a fairly new image such as `nginx:1.27-alpine` may have findings. The task is about CRITICAL vulnerabilities, not image age.

</details>

### Task 15: Tune Falco and act on it (8 points)

**Hosts:** `practice-worker`, then `practice-control-plane`.

> 1. Without editing `/etc/falco/falco_rules.yaml`, raise the priority of Falco's rule `Search Private Keys or Passwords` to `ALERT`.
> 2. A Deployment in namespace `m3-run` searches files for private keys. Find it through that rule, write its name to `/root/mock/key-hunter.txt` on `practice-control-plane`, and scale it to 0.

<details>
<summary>Solution</summary>

```yaml
# /etc/falco/rules.d/m3.yaml on practice-worker
- rule: Search Private Keys or Passwords
  priority: ALERT
  override:
    priority: replace
```

**Command**

```bash
journalctl -u falco-modern-bpf --since -2min | grep 'Alert Grep private keys' | grep -o 'k8s_pod_name=[^ ]*' | tail -1
```

**Result**

```text
k8s_pod_name=indexer-7d5f9f7b4d-zgcnl
```

The pod's `app` label identifies the `indexer` Deployment. Scale that Deployment to zero:

**Command**

```bash
k -n m3-run get pod <pod> --show-labels
```

**Result**

```text
NAME                       READY   STATUS    RESTARTS   AGE   LABELS
indexer-7d5f9f7b4d-zgcnl   1/1     Running   0          16m   app=indexer,pod-template-hash=7d5f9f7b4d
```

**Command**

```bash
echo indexer > /root/mock/key-hunter.txt
```

**Result**

```text
No output.
```

**Command**

```bash
k -n m3-run scale deploy indexer --replicas=0
```

**Result**

```text
deployment.apps/indexer scaled
```

The transcript uses the pod name from the alert in place of `<pod>`.

`indexer` repeatedly runs `grep -rs "BEGIN RSA PRIVATE" /etc`, matching the rule's `private_key_or_password` macro. After the override loads, the alert line begins with the new priority, `Alert`.

</details>

### Task 16: An audit policy for one team (7 points)

**Host:** `practice-control-plane`.

> Turn on audit logging with the policy `/etc/kubernetes/audit/m3-policy.yaml` and the log `/var/log/kubernetes/audit/m3.log`:
>
> 1. Secrets anywhere at `Metadata`.
> 2. Deployments in namespace `m3-audit` at `RequestResponse` when a member of the group `cks-users` sends the request, and at `Metadata` for everybody else.
> 3. Nothing else.

<details>
<summary>Solution</summary>

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages: [RequestReceived]
rules:
- level: Metadata
  resources: [{group: "", resources: [secrets]}]
- level: RequestResponse
  userGroups: [cks-users]
  namespaces: [m3-audit]
  resources: [{group: apps, resources: [deployments]}]
- level: Metadata
  namespaces: [m3-audit]
  resources: [{group: apps, resources: [deployments]}]
- level: None
```

Deployments belong to the `apps` API group, not the core group `""`. With `group: ""`, the rule does not match Deployments. For the flags and two volumes, follow [module 4.6, task 1](06-runtime-security-and-auditing.md#task-1-turn-on-audit-logging).

</details>

### Task 17: seccomp and a read-only root (6 points)

**Hosts:** `practice-worker`, then `practice-control-plane`.

> `/root/mock/no-mkdir.json` on `practice-worker` is a seccomp profile that blocks `mkdir`. Install it as `m3.json` in the kubelet's seccomp folder. Create pod `locked` in namespace `m3-sec` on `practice-worker` (image `busybox:1.36`, command `sleep 1d`) with that profile, a read-only root file system, and an `emptyDir` at `/data`.

<details>
<summary>Solution</summary>

**Command**

```bash
mkdir -p /var/lib/kubelet/seccomp && cp /root/mock/no-mkdir.json /var/lib/kubelet/seccomp/m3.json          # on practice-worker
```

**Result**

```text
No output.
```

```yaml
apiVersion: v1
kind: Pod
metadata: {name: locked, namespace: m3-sec}
spec:
  nodeName: practice-worker
  containers:
  - name: c
    image: busybox:1.36
    command: [sleep, 1d]
    securityContext:
      readOnlyRootFilesystem: true
      seccompProfile: {type: Localhost, localhostProfile: m3.json}
    volumeMounts: [{name: data, mountPath: /data}]
  volumes: [{name: data, emptyDir: {}}]
```

On a new kubeadm node, `/var/lib/kubelet/seccomp` does not exist until you create it, so the command begins with `mkdir -p`. Afterward, `k -n m3-sec exec locked -- mkdir /data/d` fails with `Operation not permitted`, but `echo ok > /data/f` works. A read-only root alone would allow both actions under `/data`; the seccomp profile blocks the directory creation.

</details>

## Scoring

`score.sh` runs two to five checks for each task. It divides the task's points evenly among them, rounds down, and awards points only if the first check passes.

In the final test run, both clusters were reset before `setup.sh`. The initial score was `TOTAL: 0 of 100 points (0%).` and `TIME: 3 minutes since setup, 117 minutes left.` `./lab.sh exam solve 6` applied the solutions in order (13, 8, 1, 11, 4, 16, then the rest) and took 7 minutes 47 seconds. The final score was `TOTAL: 100 of 100 points (100%).` The order is important because each layer depends on the one below it: first repair the API server, then the authorizer that keeps restarting it, then the scheduler and controller manager. Only then can you fix tasks that need a working cluster.

Three issues appeared in the first test runs, so the exam now explains them. With `AlwaysAllow`, the API server's health probes receive `401`, and the kubelet kills it every few minutes. Without the controller manager, a new namespace gets no `default` ServiceAccount, so pods cannot start there. A check that asks "is it gone?" could also pass while the API server was down. Each such check now also asks the API server for something that must succeed.
