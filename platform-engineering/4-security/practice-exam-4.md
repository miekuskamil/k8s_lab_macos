# Timed practice exam 4: security, one topic per task

> New to a term here? The [glossary](../glossary.md#the-practice-cluster-and-the-security-modules) explains every term the security modules use.

**Before the practice exam:** study modules 4.1 to 4.6, or be ready to attempt the tasks without them. Reset the [practice cluster](../practice-cluster.md) first. This is the first of three practice exams; [practice exam 5](practice-exam-5.md) and [practice exam 6](practice-exam-6.md) are harder.

The real exam gives you 2 hours for 15 to 20 tasks across several clusters. This practice exam gives you 2 hours for 17 tasks on one cluster, worth 100 points. Tasks are weighted by the size of the material in modules 4.1 to 4.6. A script checks the cluster state and awards partial credit, as the real exam does.

## Rules

1. Start with a clean cluster: run `./lab.sh practice reset`, then `./lab.sh exam setup 4`. In the test run, reset took 67 seconds and setup took 19 seconds because the nodes already had the images. A new cluster also downloads the images on its first run.
2. The timer starts when `setup.sh` ends; that script records the start time. `score.sh` reports the elapsed minutes and flags runs longer than 120 minutes.
3. Work only on the nodes, using `./lab.sh practice shell` and `./lab.sh practice shell worker`. Use only the documentation allowed in the exam: kubernetes.io and the docs for Falco, bom, etcd, ingress-nginx, Cilium and Istio.
4. Do not open the solutions while the timer is running. The score is useful only if you worked without them.
5. When time is up, score from your Mac with `./lab.sh exam score 4`. You can also score selected tasks, for example `./lab.sh exam score 4 4 9`.

**Do task 1 first.** `kubeadm upgrade apply` rebuilds every static pod manifest from the cluster's saved configuration. This removes API server flags added by hand. The real exam uses a separate cluster for the upgrade, but this practice exam uses one cluster for all tasks. Upgrade first, then make the other changes.

Each task names its host. Run `kubectl` on `practice-control-plane` for every task.

## Tasks

| # | Task | Points | Module |
|---|---|---|---|
| 1 | Upgrade the control plane | 7 | 39 |
| 2 | Protect the database | 7 | 38 |
| 3 | CIS findings | 6 | 38 |
| 4 | Ingress with TLS | 4 | 38 |
| 5 | Take cluster-admin away | 6 | 39 |
| 6 | No token in the metrics pod | 4 | 39 |
| 7 | Remove a web server from a node | 4 | 40 |
| 8 | An intern with root | 4 | 40 |
| 9 | Restricted namespace | 6 | 41 |
| 10 | Secrets encrypted with secretbox | 7 | 41 |
| 11 | A sandboxed pod | 5 | 41 |
| 12 | Vulnerable images | 5 | 42 |
| 13 | Approved registries only | 9 | 42 |
| 14 | A smaller Node.js image | 4 | 42 |
| 15 | Audit policy | 8 | 43 |
| 16 | Falco finds a snooper | 8 | 43 |
| 17 | Harden a Deployment | 6 | 43 |

### Task 1: Upgrade the control plane (7 points)

**Host:** `practice-control-plane`.

> Upgrade the control plane node `practice-control-plane` from v1.37.1 to v1.37.2: kubeadm, the control plane components, the kubelet and kubectl. Drain the node first and make it schedulable afterwards. Leave `practice-worker` alone.

<details>
<summary>Solution</summary>

**Command**

```bash
apt-mark unhold kubeadm && apt-get update && apt-get install -y kubeadm=1.37.2-1.1 && apt-mark hold kubeadm
```

**Result**

```text
Canceled hold on kubeadm.
...
Unpacking kubeadm (1.37.2-1.1) over (1.37.1-1.1)…
Setting up kubeadm (1.37.2-1.1)…
kubeadm set on hold.
```

**Command**

```bash
kubeadm upgrade apply v1.37.2 -y --ignore-preflight-errors=SystemVerification
```

**Result**

```text
...
[upgrade/preflight] You have chosen to upgrade the cluster version to "v1.37.2"
...
[upgrade] SUCCESS! A control plane node of your cluster was upgraded to "v1.37.2".
...
```

**Command**

```bash
k drain practice-control-plane --ignore-daemonsets --delete-emptydir-data
```

**Result**

```text
node/practice-control-plane cordoned
...
node/practice-control-plane drained
```

**Command**

```bash
apt-mark unhold kubelet kubectl && apt-get install -y kubelet=1.37.2-1.1 kubectl=1.37.2-1.1 && apt-mark hold kubelet kubectl
```

**Result**

```text
Canceled hold on kubelet.
Canceled hold on kubectl.
...
Setting up kubectl (1.37.2-1.1)…
Setting up kubelet (1.37.2-1.1)…
kubelet set on hold.
kubectl set on hold.
```

**Command**

```bash
systemctl daemon-reload && systemctl restart kubelet
```

**Result**

```text
No output.
```

**Command**

```bash
k uncordon practice-control-plane
```

**Result**

```text
node/practice-control-plane uncordoned
```

The worker remains at 1.37.1. That is allowed because the kubelet may be older than the API server under the version-skew rule. See [module 4.2, task 4](02-hardening-access-to-the-api.md#task-4-upgrade-the-cluster-with-kubeadm) for the upgrade steps.

</details>

### Task 2: Protect the database (7 points)

**Host:** `practice-control-plane`.

> In namespace `m-db`, pod `db` (label `app=db`) serves on port 80. Create a NetworkPolicy `db-ingress` so that `db` accepts TCP port 80 only from pods labelled `app=backend` in `m-db`, and no other ingress. Pods with the same label in other namespaces must not get in.

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-ingress
  namespace: m-db
spec:
  podSelector:
    matchLabels: {app: db}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector:
        matchLabels: {app: backend}
    ports:
    - {protocol: TCP, port: 80}
```

A `podSelector` by itself in `from` matches only pods in the policy's namespace. The `outsider` pod in `m-other` has the same `app=backend` label but remains blocked.

</details>

### Task 3: CIS findings (6 points)

**Host:** `practice-control-plane`.

> kube-bench reports two failures you must fix on `practice-control-plane`: 1.4.1 (the scheduler's profiling) and 1.1.12 (the owner of etcd's data directory). Both components must keep running.

<details>
<summary>Solution</summary>

**Command**

```bash
kube-bench run --targets master --check 1.4.1,1.1.12      # read the remediations
```

**Result**

```text
...
[FAIL] 1.1.12 Ensure that the etcd data directory ownership is set to etcd:etcd (Automated)
...
[FAIL] 1.4.1 Ensure that the --profiling argument is set to false (Automated)
...
0 checks PASS
2 checks FAIL
...
0 checks PASS
2 checks FAIL
...
```

**Command**

```bash
vim /etc/kubernetes/manifests/kube-scheduler.yaml          # add - --profiling=false
```

**Result**

```text
No output.
```

**Command**

```bash
useradd -r -s /usr/sbin/nologin etcd
```

**Result**

```text
useradd: user 'etcd' already exists
```

**Command**

```bash
chown -R etcd:etcd /var/lib/etcd
```

**Result**

```text
No output.
```

**Command**

```bash
kube-bench run --targets master --check 1.4.1,1.1.12
```

**Result**

```text
...
[PASS] 1.1.12 Ensure that the etcd data directory ownership is set to etcd:etcd (Automated)
...
[PASS] 1.4.1 Ensure that the --profiling argument is set to false (Automated)
...
2 checks PASS
0 checks FAIL
...
2 checks PASS
0 checks FAIL
...
```

The transcript omits the editor session where you add the flag. The practice node already has an `etcd` user, so `useradd` reports that it exists. The `chown` command still works.

etcd keeps running because its container runs as root. Changing file ownership does not prevent root from reading the files.

</details>

### Task 4: Ingress with TLS (4 points)

**Host:** `practice-control-plane`.

> Namespace `m-web` runs Deployment and Service `site` on port 80. Serve it at `https://site.cks.local` through an Ingress `site` of class `nginx`, with the certificate and key in `/root/mock/site.crt` and `/root/mock/site.key`, stored in a TLS Secret `site-tls`.

<details>
<summary>Solution</summary>

**Command**

```bash
k -n m-web create secret tls site-tls --cert=/root/mock/site.crt --key=/root/mock/site.key
```

**Result**

```text
secret/site-tls created
```

**Command**

```bash
k -n m-web create ingress site --class=nginx --rule="site.cks.local/*=site:80,tls=site-tls"
```

**Result**

```text
ingress.networking.k8s.io/site created
```

**Command**

```bash
curl -sk --resolve site.cks.local:30443:127.0.0.1 https://site.cks.local:30443/ | head -4
```

**Result**

```text
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

</details>

### Task 5: Take cluster-admin away (6 points)

**Host:** `practice-control-plane`.

> ServiceAccount `deployer` in `m-ops` holds `cluster-admin` through ClusterRoleBinding `deployer-admin`. Remove that binding. Give `deployer` only `get`, `list`, `watch`, `create`, `update` and `patch` on Deployments in `m-ops`, through a Role and a RoleBinding both named `deployer`.

<details>
<summary>Solution</summary>

**Command**

```bash
k delete clusterrolebinding deployer-admin
```

**Result**

```text
clusterrolebinding.rbac.authorization.k8s.io "deployer-admin" deleted
```

**Command**

```bash
k -n m-ops create role deployer --verb=get,list,watch,create,update,patch --resource=deployments.apps
```

**Result**

```text
role.rbac.authorization.k8s.io/deployer created
```

**Command**

```bash
k -n m-ops create rolebinding deployer --role=deployer --serviceaccount=m-ops:deployer
```

**Result**

```text
rolebinding.rbac.authorization.k8s.io/deployer created
```

**Command**

```bash
k auth can-i delete deployments -n m-ops --as=system:serviceaccount:m-ops:deployer    # no
```

**Result**

```text
no
```

</details>

### Task 6: No token in the metrics pod (4 points)

**Host:** `practice-control-plane`.

> Pod `metrics` in `m-ops` doesn't need the Kubernetes API. Change the pod itself, not its ServiceAccount, so that the kubelet mounts no API token into it. Keep the name.

<details>
<summary>Solution</summary>

**Command**

```bash
k -n m-ops get pod metrics -o yaml > metrics.yaml
```

**Result**

```text
No output.
```

**Command**

```bash
vim metrics.yaml
```

**Result**

```text
No output.
```

**Command**

```bash
k -n m-ops replace --force -f metrics.yaml
```

**Result**

```text
pod "metrics" deleted from m-ops namespace
pod/metrics replaced
```

**Command**

```bash
k -n m-ops exec metrics -- ls /var/run/secrets/kubernetes.io/serviceaccount/
```

**Result**

```text
ls: /var/run/secrets/kubernetes.io/serviceaccount/: No such file or directory
command terminated with exit code 1
```

The transcript omits the editor session. It also waits for the replacement pod to become Ready before running the final command.

In `metrics.yaml`, add `automountServiceAccountToken: false` under `spec`. Also remove the `kube-api-access-...` entry from `volumes` and its matching entry from the container's `volumeMounts`. The exported pod spec names the token volume that the API server added when it created the pod. A volume written explicitly in the spec is still mounted, regardless of `automountServiceAccountToken`. The test confirmed this: changing only the field left `ca.crt`, `namespace` and `token` in the new pod, and the task scored 2 of 4 points. After removing the volume too, `ls` returned `No such file or directory`.

</details>

### Task 7: Remove a web server from a node (4 points)

**Host:** `practice-worker`.

> Something on `practice-worker` listens on TCP port 80. Stop it for good and remove its package.

<details>
<summary>Solution</summary>

**Command**

```bash
ss -tlnp | grep ':80 '          # names the process: lighttpd
```

**Result**

```text
LISTEN 0      1024         0.0.0.0:80         0.0.0.0:*    users:(("lighttpd",pid=88972,fd=5))   
LISTEN 0      1024            [::]:80            [::]:*    users:(("lighttpd",pid=88972,fd=4))   
```

**Command**

```bash
dpkg -S "$(command -v lighttpd)"
```

**Result**

```text
lighttpd: /usr/sbin/lighttpd
```

**Command**

```bash
systemctl disable --now lighttpd
```

**Result**

```text
Synchronizing state of lighttpd.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install disable lighttpd
Removed "/etc/systemd/system/multi-user.target.wants/lighttpd.service".
```

**Command**

```bash
apt-get purge -y lighttpd
```

**Result**

```text
...
The following packages will be REMOVED:
  lighttpd* lighttpd-mod-deflate* lighttpd-mod-openssl*
...
Removing lighttpd (1.4.74-1ubuntu3)…
...
Purging configuration files for lighttpd (1.4.74-1ubuntu3)…
...
```

</details>

### Task 8: An intern with root (4 points)

**Host:** `practice-worker`.

> User `intern` on `practice-worker` must keep the account but lose every way to run commands as root through sudo.

<details>
<summary>Solution</summary>

**Command**

```bash
gpasswd -d intern sudo
```

**Result**

```text
Removing user intern from group sudo
```

**Command**

```bash
grep -rl intern /etc/sudoers /etc/sudoers.d/
```

**Result**

```text
/etc/sudoers.d/intern
```

**Command**

```bash
rm /etc/sudoers.d/intern
```

**Result**

```text
No output.
```

**Command**

```bash
sudo -l -U intern
```

**Result**

```text
User intern is not allowed to run sudo on practice-worker.
```

</details>

### Task 9: Restricted namespace (6 points)

**Host:** `practice-control-plane`.

> Make namespace `m-secure` enforce the `restricted` Pod Security Standard. Deployment `api` must keep one ready pod under it, running as user 1000.

<details>
<summary>Solution</summary>

Label the namespace, then add the settings named in the warning to the pod template. See [module 4.4, task 1](04-hardening-workloads.md#task-1-enforce-the-restricted-standard):

**Command**

```bash
k label ns m-secure pod-security.kubernetes.io/enforce=restricted
```

**Result**

```text
Warning: existing pods in namespace "m-secure" violate the new PodSecurity enforce level "restricted:latest"
Warning: api-85c6769c7f-46w2c: allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
namespace/m-secure labeled
```

**Command**

```bash
k -n m-secure edit deploy api
```

**Result**

```text
No output.
```

The transcript omits the editor session that applies the YAML change shown below.

```yaml
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile: {type: RuntimeDefault}
      containers:
      - name: busybox
        securityContext:
          allowPrivilegeEscalation: false
          capabilities: {drop: ["ALL"]}
```

</details>

### Task 10: Secrets encrypted with secretbox (7 points)

**Host:** `practice-control-plane`.

> Encrypt Secrets at rest with the `secretbox` provider and a key named `mock`, configured in `/etc/kubernetes/enc/mock.yaml`. Secret `api-key` in `m-vault`, which already exists, must end up encrypted.

<details>
<summary>Solution</summary>

Follow the steps from [module 4.4, task 2](04-hardening-workloads.md#task-2-encrypt-secrets-at-rest), using a different provider in the configuration file:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources: [secrets]
  providers:
  - secretbox:
      keys:
      - name: mock
        secret: <head -c 32 /dev/urandom | base64>
  - identity: {}
```

Add `--encryption-provider-config=/etc/kubernetes/enc/mock.yaml` and mount `/etc/kubernetes/enc`. Wait for the API server, then run `k get secrets -A -o json | k replace -f -` to rewrite every Secret. etcd should then show the prefix `k8s:enc:secretbox:v1:mock:`.

</details>

### Task 11: A sandboxed pod (5 points)

**Host:** `practice-control-plane`.

> Create a RuntimeClass `sandboxed` for the handler `runsc`, and a pod `untrusted` in `m-sandbox` with image `busybox:1.36` and command `sleep 1d` that runs with it.

<details>
<summary>Solution</summary>

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata: {name: sandboxed}
handler: runsc
---
apiVersion: v1
kind: Pod
metadata: {name: untrusted, namespace: m-sandbox}
spec:
  runtimeClassName: sandboxed
  containers:
  - {name: c, image: busybox:1.36, command: [sleep, 1d]}
```

`k -n m-sandbox exec untrusted -- dmesg | head -1` prints `Starting gVisor...`, confirming that the pod uses the sandbox.

</details>

### Task 12: Vulnerable images (5 points)

**Host:** `practice-control-plane`.

> Delete every pod in `m-scan` whose image has at least one CRITICAL vulnerability according to trivy. Keep the rest.

<details>
<summary>Solution</summary>

**Command**

```bash
k -n m-scan get pods -o custom-columns=POD:.metadata.name,IMAGE:.spec.containers[0].image
```

**Result**

```text
POD             IMAGE
debug           busybox:1.36
legacy-web      nginx:1.19.0
session-store   redis:6.0.5
```

**Command**

```bash
for i in nginx:1.19.0 redis:6.0.5 busybox:1.36; do echo "$i $(trivy image -q --severity CRITICAL $i | grep Total)"; done
```

**Result**

```text
nginx:1.19.0 Total: 44 (CRITICAL: 44)
redis:6.0.5 Total: 17 (CRITICAL: 17)
Total: 5 (CRITICAL: 5)
busybox:1.36 
```

**Command**

```bash
k -n m-scan delete pod legacy-web session-store
```

**Result**

```text
pod "legacy-web" deleted from m-scan namespace
pod "session-store" deleted from m-scan namespace
```

</details>

### Task 13: Approved registries only (9 points)

**Host:** `practice-control-plane`.

> The image policy back end at `https://localhost:8443/review` decides which images may run. Its kubeconfig is `/etc/kubernetes/policy-webhook/kubeconfig.yaml`. Enable the ImagePolicyWebhook admission plugin with the admission configuration file `/etc/kubernetes/admission/mock-admission.yaml`, with TTLs of 50 seconds, a retry backoff of 500 ms, and pods refused when the back end doesn't answer.

<details>
<summary>Solution</summary>

Follow the steps from [module 4.5, task 5](05-supply-chain-security.md#task-5-allow-only-approved-registries), using the file `mock-admission.yaml`. Mount both `/etc/kubernetes/admission` and `/etc/kubernetes/policy-webhook`; if either is missing, the API server will not start. Then test an image the policy should refuse:

**Command**

```bash
k run t --image=quay.io/evil/miner:1 --dry-run=server     # refused
```

**Result**

```text
Error from server (Forbidden): pods "t" is forbidden: image policy webhook backend denied one or more images: image quay.io/evil/miner:1 is not from an allowed registry
```

</details>

### Task 14: A smaller Node.js image (4 points)

**Host:** `practice-control-plane`.

> Fix `/root/mock/build/Dockerfile`: base it on `node:22-alpine`, install no extra packages, and run as the image's `node` user. Don't build it.

<details>
<summary>Solution</summary>

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY server.js .
USER node
CMD ["node", "server.js"]
```

</details>

### Task 15: Audit policy (8 points)

**Host:** `practice-control-plane`.

> Turn on audit logging with the policy `/etc/kubernetes/audit/mock-policy.yaml`:
>
> - Secrets and ConfigMaps in every namespace at `Metadata`.
> - Pods in namespace `m-audit` at `Request`.
> - Nothing else. Skip the `RequestReceived` stage.
>
> Log to `/var/log/kubernetes/audit/mock.log`, keep 7 days, 5 files and 50 MB per file.

<details>
<summary>Solution</summary>

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages: [RequestReceived]
rules:
- level: Metadata
  resources:
  - group: ""
    resources: [secrets, configmaps]
- level: Request
  namespaces: [m-audit]
  resources:
  - group: ""
    resources: [pods]
- level: None
```

Use the flags and two mounts from [module 4.6, task 1](06-runtime-security-and-auditing.md#task-1-turn-on-audit-logging), with `--audit-log-maxage=7`, `--audit-log-maxbackup=5` and `--audit-log-maxsize=50`.

</details>

### Task 16: Falco finds a snooper (8 points)

**Hosts:** `practice-worker`, then `practice-control-plane`.

> One of the two Deployments in `m-runtime` keeps reading `/etc/shadow`. Use Falco on `practice-worker` to find which one. Write the Deployment's name to `/root/mock/snooper.txt` on `practice-control-plane`, and scale that Deployment to 0. Leave the other one alone.

<details>
<summary>Solution</summary>

Falco runs on `practice-worker`. Start there and filter its alerts by file and namespace:

**Command**

```bash
journalctl -u falco-modern-bpf --since -10min | grep 'file=/etc/shadow' | grep 'k8s_ns_name=m-runtime' | tail -1
```

**Result**

```text
Nov 15 20:38:21 practice-worker falco[83315]: 20:38:21.937670546: Warning Sensitive file opened for reading by non-trusted program | file=/etc/shadow gparent=containerd-shim ggparent=<NA> gggparent=<NA> evt_type=openat user=root user_uid=0 user_loginuid=-1 process=cat proc_exepath=/bin/cat parent=sh command=cat /etc/shadow terminal=0 container_id=6698b5affca2 container_name=busybox container_image_repository=docker.io/library/busybox container_image_tag=1.36 k8s_pod_name=reporter-6b5d764586-xdrzz k8s_ns_name=m-runtime
```

The alert matches Falco's default rule `Sensitive file opened for reading by non-trusted program`. It identifies the pod in `k8s_pod_name=`. On `practice-control-plane`, find the pod's Deployment and act on the Deployment. Removing a pod owned by a ReplicaSet only causes a replacement:

**Command**

```bash
k -n m-runtime get pod <pod> -o jsonpath='{.metadata.ownerReferences[0].name}'   # the ReplicaSet: reporter-<hash>
```

**Result**

```text
reporter-6b5d764586
```

**Command**

```bash
echo reporter > /root/mock/snooper.txt
```

**Result**

```text
No output.
```

**Command**

```bash
k -n m-runtime scale deploy reporter --replicas=0
```

**Result**

```text
deployment.apps/reporter scaled
```

The transcript uses the reporter pod's name from the alert in place of `<pod>`.

</details>

### Task 17: Harden a Deployment (6 points)

**Host:** `practice-control-plane`.

> Deployment `app` in `m-hard` runs `busybox:1.36`. Make its container's root file system read-only, forbid privilege escalation, and give the container the runtime's default seccomp profile. It must keep running.

<details>
<summary>Solution</summary>

```yaml
      containers:
      - name: busybox
        securityContext:
          readOnlyRootFilesystem: true
          allowPrivilegeEscalation: false
          seccompProfile:
            type: RuntimeDefault
```

`sleep` does not write files, so the container does not need an `emptyDir` to run with a read-only root.

</details>

## Scoring

`score.sh` runs two to six checks for each task. It divides the task's points evenly among those checks, rounds down, then prints the checks, points for each task and the total.

In the test run, a cluster freshly prepared by `reset.sh` and `setup.sh` scored `TOTAL: 0 of 100 points (0%).` After `./lab.sh exam solve 4` applied the solutions in order, the score was `TOTAL: 100 of 100 points (100%).` The final run took 5 minutes 57 seconds. A task scores only if its first check, the main change, passes. Without this rule, an untouched cluster would score 18 because checks such as "the scheduler still runs" pass on their own.
