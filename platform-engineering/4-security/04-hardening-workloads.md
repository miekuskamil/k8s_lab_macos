# Module 4.4: Hardening workloads

> New to a term here, like Pod Security Admission or RuntimeClass? The [glossary](../glossary.md#the-practice-cluster-and-the-security-modules) explains every term the security modules use.

**Before this module:** [module 4.3](03-hardening-nodes.md). The WireGuard task needs a VM and sits in [module 4.7](07-kernel-and-host-security.md#task-5-pod-to-pod-encryption-with-cilium).

A container is a process with a few limits around it. It shares the node's kernel and, by default, runs as root, has about a dozen Linux capabilities, and can read its API token and Secrets as plain text. This module tightens those limits: what a pod may request, how Secrets are stored and delivered, and which kernel handles risky workloads. It has nine tasks here and one in module 4.7. Allow about 1 hour 45 minutes.

## The module in one table

This module looks at four limits around workloads. Each task answers a question about one of them:

| Question | Tool | Task |
|---|---|---|
| How much power may a pod ask for? | Pod Security Admission, `securityContext` | 1, 6, 7, 8 |
| Do Secrets rest in etcd as plain text? | EncryptionConfiguration | 2, 5 |
| How does a Secret reach the container? | a volume instead of an environment variable | 3 |
| Which kernel does a risky pod talk to? | RuntimeClass and gVisor | 4, 9 |
| Who reads the traffic between pods? | Cilium WireGuard, or Istio mTLS | module 4.7, task 5 |

## Concept: what a container shares with its node

A container may look like a small machine, but it is a Linux process with several controls around it:

1. **Namespaces** give it its own view of processes, network, mounts and host name.
2. **cgroups** limit how much CPU and memory it uses.
3. **Capabilities**, seccomp and AppArmor limit which privileged actions it may take.

All containers on a node still use the same kernel. By default, a container also runs as root, keeps about a dozen Linux capabilities and can read its API token and Secrets as plain text. Each default helps compatibility, but together they can make a compromised container a threat to the node.

Traditional Unix separated users into root, who could do everything, and everyone else. This gave privileged programs broad power. Linux split root's privileges into about forty **capabilities**. For example, `NET_ADMIN` changes network settings, `SYS_ADMIN` mounts file systems and `NET_BIND_SERVICE` allows listening on ports below 1024. A process gets only the capabilities it needs, so dropping capabilities limits even a root process.

## Concept: securityContext, field by field

The **securityContext** in a pod or container spec sets these limits. Each field helps block a different kind of attack:

| Field | Safe value | What it blocks |
|---|---|---|
| `runAsNonRoot` | `true` | a container that starts as user 0. The kubelet refuses to start it |
| `runAsUser` | a non-zero ID, such as `1000` | root inside the container, which owns every file the container sees |
| `allowPrivilegeEscalation` | `false` | a process that gains rights later, for example through a setuid binary such as `sudo` |
| `capabilities.drop` | `[ALL]` | every slice of root power, such as changing network settings or loading kernel modules |
| `privileged` | `false` (the default) | nearly every capability and every device of the node |
| `readOnlyRootFilesystem` | `true` | an attacker writing tools or changing binaries, which [module 4.6](06-runtime-security-and-auditing.md#concept-immutable-containers) covers |
| `seccompProfile.type` | `RuntimeDefault` | dangerous syscalls such as `mount` and `kexec_load`, also in module 4.6 |

`allowPrivilegeEscalation: false` sets the kernel's `no_new_privs` flag. Child processes then cannot gain more rights than their parent, even when they run a special binary. This makes a setuid `sudo` inside the image ineffective.

**What this stops.** If a container runs as a normal user, has no capabilities and cannot gain privileges, an attacker with a shell has much less power. Many container escapes first need root or a capability inside the container.

## Concept: Pod Security Standards and Pod Security Admission

Writing a safe `securityContext` is only half the task. The cluster also needs to check every pod, because nobody can review each one by hand.

The **Pod Security Standards** define three levels that set how much access a pod may request:

| Level | Allows | Typical user |
|---|---|---|
| `privileged` | everything | CNI agents, storage drivers |
| `baseline` | most apps; refuses host namespaces, privileged mode, `hostPath` volumes, host ports and extra capabilities | ordinary apps that run as root |
| `restricted` | only hardened pods: `runAsNonRoot`, no privilege escalation, all capabilities dropped (only `NET_BIND_SERVICE` may come back), a `RuntimeDefault` or `Localhost` seccomp profile, and a short list of volume types | everything you write yourself |

**Pod Security Admission** is the built-in admission plugin that applies a level to a namespace. It checks pods at the validating-admission step of [module 4.2's request chain](02-hardening-access-to-the-api.md#concept-one-request-six-steps). Set each mode with a namespace label:

1. `pod-security.kubernetes.io/enforce` refuses pods that break the level.
2. `pod-security.kubernetes.io/warn` lets them in and prints a warning to the client.
3. `pod-security.kubernetes.io/audit` lets them in and writes a note into the audit log.

Each mode can also use a version label, such as `pod-security.kubernetes.io/enforce-version: v1.37`. The rules can change with each Kubernetes release. Pinning a version keeps the same rules during an upgrade, so pods accepted yesterday are not suddenly refused. The default, `latest`, always uses the newest rules. A common approach pins `enforce` but leaves `warn` and `audit` on `latest`, so warnings show what a future upgrade may block. Task 6 sets all three modes.

**What this stops.** Pod Security lets the API server enforce the `securityContext` rules. It can stop a developer, Helm chart or attacker with `create pods` permission from starting a pod that has too much access to the node.

**Exam traps.** Enforce does not change pods that are already running. This is also true for Kyverno, as [module 2.7](../2-observability/07-kyverno-policy-as-code.md#concept-two-paths-to-a-verdict) explains. A Deployment's current pods keep running after you label the namespace. The next pod created by the ReplicaSet is refused, and the refusal appears as an event on the ReplicaSet. Use a server-side dry run to see which pods would violate the rule before applying it:

**Command**

```bash
k label --dry-run=server --overwrite ns secure-apps pod-security.kubernetes.io/enforce=restricted
```

**Result**

```text
Warning: existing pods in namespace "secure-apps" violate the new PodSecurity enforce level "restricted:latest"
Warning: app-7459c748d4-h5vfj: allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
namespace/secure-apps labeled (server dry run)
```

In the test run, that printed `Warning: existing pods in namespace "secure-apps" violate the new PodSecurity enforce level "restricted:latest"`, followed by the four reasons for the one pod.

### Pod Security for the whole cluster

Namespace labels set rules one namespace at a time. A new namespace has no labels, so it has no protection unless someone adds them. PodSecurity can also read a cluster-wide configuration that applies defaults to namespaces without labels:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
- name: PodSecurity
  configuration:
    apiVersion: pod-security.admission.config.k8s.io/v1
    kind: PodSecurityConfiguration
    defaults:
      enforce: baseline
      enforce-version: latest
      warn: restricted
      warn-version: latest
      audit: restricted
      audit-version: latest
    exemptions:
      usernames: []
      runtimeClasses: []
      namespaces: [kube-system, monitoring-agents]
```

Three kinds of **exemption** turn Pod Security off: for pods in named namespaces, pods created by named users, or pods using named RuntimeClasses. Exempt `kube-system` because the CNI and other node agents there need host access. Namespace labels still take priority over the defaults, so a namespace labelled `enforce=privileged` remains unrestricted.

The API server reads this file from `--admission-control-config-file`. [Module 4.5](05-supply-chain-security.md#allowing-only-approved-registries) uses the same flag for ImagePolicyWebhook. One file can configure several plugins under its `plugins` list. Task 7 creates this file. In the test run, the API server restart took 61 seconds. Afterward, the defaults applied to every unlabelled namespace, including namespaces created later.

### Pods that reach into the node

Pod Security checks fields that let a pod share parts of the node. If the container is compromised, those settings can expose the node:

| Field | What the pod shares |
|---|---|
| `hostPID: true` | the node's process list: it sees and signals every process |
| `hostNetwork: true` | the node's network: every port, and traffic of other pods on the node |
| `hostIPC: true` | the node's shared memory |
| a `hostPath` volume | any folder of the node, `/` included |
| `privileged: true` | nearly every kernel capability and every device |

The `baseline` level refuses all five settings. On a cluster without Pod Security, task 8 finds such pods by hand. In the test run, four pods had a risky setting: one used `hostPID`, one mounted `/` with `hostPath`, one used `hostNetwork`, and one was privileged.

## Concept: Secrets at rest

Run `kubectl get secret db-creds -o yaml` and the password looks scrambled. But it is only base64 **encoding**, which changes how data is written in YAML and JSON. Anyone can reverse it with `base64 -d`. A **cipher** protects data with a key. By default, a Secret is encoded but not encrypted.

The risk is how the API server stores Secrets. By default, it writes them to etcd just like ConfigMaps, so the stored value is the plain password. Anyone who gets etcd's data folder, an etcd backup or the etcd client certificate can read every password in the cluster. Backups are often copied to storage buckets, shared drives and engineers' laptops, so this is a real risk.

![A client creates a Secret, the API server hands it to the first provider in its EncryptionConfiguration, and etcd stores only ciphertext with a prefix that names the provider and key](../../docs/diagrams/chapters/cks-encryption-rest.svg)

**Encryption at rest** protects stored Secrets by encrypting them before they reach etcd. Enable it with an **EncryptionConfiguration** file. The file names the resources to encrypt and lists the encryption providers in order. A provider is one encryption method and its key. When the API server writes a Secret:

1. A client sends a Secret in plain text, over TLS, to the API server.
2. The API server hands the value to the first provider in the configuration's list.
3. The provider encrypts it, and the API server stores the result in etcd behind a short label such as `k8s:enc:aescbc:v1:key1:`, which records the provider and the key that were used.

A read reverses these steps. The API server reads the label, finds the matching provider and key, then decrypts the value. If none of the providers can decrypt it, the read fails. This is why the provider order matters and why the last entry is usually `identity`, which means "no encryption":

1. The API server encrypts every new write with the first provider in the list.
2. On a read, it tries the providers until one decrypts the value.
3. Older Secrets were stored before encryption existed, so they carry no label, and keeping `identity` last lets the API server still read them.

Providers differ in where their keys are stored and which encryption method they use. The exam usually asks for `aescbc` or `secretbox`:

| Provider | What it does | Notes |
|---|---|---|
| `identity` | no encryption | the default when no file exists |
| `aescbc` | AES in CBC mode, key in the file | the exam's usual choice. The docs advise against it, because CBC is open to padding oracle attacks |
| `aesgcm` | AES in GCM mode, key in the file | fast, but the key must change every 200,000 writes |
| `secretbox` | XSalsa20 and Poly1305, key in the file | strong and fast |
| `kms` (v2) | envelope encryption with an outside key service | the key never sits on the node |

File-based providers share a weakness: the key file sits on the control-plane node, next to etcd. Someone who copies the node's disk gets both the data and the key. The `kms` provider avoids storing the main key there by using **envelope encryption**. The API server encrypts data with a data encryption key (DEK). An external key management service, such as a cloud KMS or Vault, encrypts that DEK with a key encryption key (KEK) that never leaves the service. etcd stores the encrypted DEK beside the data. This is like a safe-deposit box: the bank keeps the master key, so your own key alone cannot open the box.

**What this stops.** Encryption at rest prevents someone with a stolen etcd backup or data folder from reading Secrets. A user or ServiceAccount with RBAC permission can still read them through the API, because the API server decrypts data for authorized callers. Encryption protects stored data; RBAC protects access through the API. You need both.

**Exam traps.** Turning on encryption does not change Secrets already stored in etcd. A Secret is encrypted only the next time it is written, so rewrite them all with `k get secrets -A -o json | k replace -f -`. In the test run, `etcdctl` showed the difference: a plain object began with `k8s` and a zero byte, followed by readable protobuf. An encrypted object began with `k8s:enc:aescbc:v1:key1:`. The API server pod also needs a `hostPath` volume for the configuration file.

### Key rotation

The storage label names both the provider and key, which makes **key rotation** possible. Rotation replaces the encryption key, for example if someone saw the configuration file. On a cluster with one API server, do it in four steps:

1. Add the new key at the top of the provider's `keys` list, above the old one.
2. Restart the API server. New writes use the new key, and the old key still decrypts old data.
3. Rewrite every Secret with `k get secrets -A -o json | k replace -f -`.
4. Remove the old key and restart once more.

If you remove the old key before step 3, the API server cannot read Secrets that still have the `key1` label. With several API servers, first add the new key in second place on each one. Then every server can read it before any server starts writing with it. In task 5, the updated value began with `k8s:enc:aescbc:v1:key2:` and rotation took 71 seconds.

## Concept: how a Secret reaches the container

A pod can receive a Secret through an environment variable or a mounted file. The file has some security advantages:

| | Environment variable | Mounted file |
|---|---|---|
| Visible in | `/proc/<pid>/environ`, crash dumps, child processes, logs that print the environment | only the file, readable by the container's user |
| On rotation | stays old until the pod restarts | the kubelet updates the file within about a minute |

Environment variables spread to child processes. Frameworks may also print them in debug pages or error reports. A mounted file stays in the filesystem view of the container. The kubelet stores Secret volumes in memory (`tmpfs`), so the volume is not written to the node's disk.

**What this stops.** A file mount reduces the chance that passwords appear in error pages, crash dumps or child processes. The kubelet can also update the mounted file after a password rotation without restarting the pod.

## Concept: sandboxes, a second kernel

The controls so far still leave one thing shared: the kernel. A **container escape** breaks out of the container and reaches the node. Many serious escapes use a kernel bug reached through a **system call**, or syscall. A syscall is a request from a program to the kernel, such as "open this file". Linux has more than 300 system calls, and a bug in one that a container can use could expose the node and its other pods.

A **sandboxed runtime** adds a second layer between a container and the host kernel. A bug in the container's view of the kernel then has less direct access to the node. Two designs are:

1. **gVisor** writes a kernel in user space. Its core, the **Sentry**, is a Go program that implements the Linux syscall interface itself. The container's syscalls go to the Sentry, which answers most of them without the host kernel. The Sentry itself calls the host kernel with only a small, fixed set of syscalls, behind its own seccomp filter.
2. **Kata Containers** starts each pod in a lightweight virtual machine with its own real Linux kernel. The host kernel sees only a virtual machine.

![A runc container sends every syscall through seccomp and AppArmor to the host kernel. A gVisor container sends its syscalls to the Sentry, which passes only a few to the host kernel](../../docs/diagrams/chapters/cks-sandbox-kernel.svg)

The diagram compares these paths. With the normal `runc` runtime, syscalls reach the shared kernel, with seccomp and AppArmor as filters. With gVisor, `runsc` sends container syscalls to the Sentry first. An attacker would need a bug in the Sentry and then a bug in the small set of host syscalls it uses. [Module 3.21](../3-istio/21-ebpf-and-cilium.md#concept-kernel-space-and-user-space) explains kernel space and user space, the boundary gVisor changes.

The extra layer can reduce speed because every syscall takes a longer path. Applications that do a lot of file or network work may notice it. Teams use sandboxes for untrusted code, such as CI jobs, customer plugins and scanners.

Kubernetes chooses a runtime for each pod with a **RuntimeClass**. Its `handler` names a runtime configured in containerd. The practice cluster's `practice-worker` has a `runsc` handler in `/etc/containerd/config.toml`. A pod requests it with `runtimeClassName`.

**What this stops.** A sandbox helps prevent a kernel bug from turning a compromised container into a compromised node. It is the only control in this module that adds protection against bugs in the kernel itself.

**Exam traps.** Only some nodes may have the sandbox installed. A pod that requests `runsc` can fail if it lands on another node. A RuntimeClass can use `scheduling.nodeSelector`; the RuntimeClass admission plugin copies the selector into each pod that requests that class, so the scheduler chooses a matching node. In task 9, the pod showed `nodeSelector: {"sandbox":"gvisor"}` even though the Deployment did not set it. To check for gVisor, run `dmesg` inside the pod. In the test run it printed `Starting gVisor...`; a normal pod returned `dmesg: klogctl: Operation not permitted`.

## Concept: pod-to-pod encryption

NetworkPolicy decides who may talk, but it doesn't hide what they say, because traffic between nodes crosses the network in clear text. Anybody who reads that network, through a compromised switch, a cloud provider's tap or a pod with `hostNetwork`, reads every password and token the pods send. The curriculum names two ways to encrypt it:

| | Istio | Cilium |
|---|---|---|
| How | mTLS between proxies, with a certificate per service account | WireGuard or IPsec tunnels between nodes |
| Proves | which workload sent the request | which node sent the packet |
| Turn on | label the namespace for the mesh, then a `PeerAuthentication` with `mode: STRICT` | Helm values `encryption.enabled=true` and `encryption.type=wireguard` |
| In this repo | the whole Istio route of the course, [module 3.2](../3-istio/02-identity-and-mtls.md) first | compared in [module 3.21](../3-istio/21-ebpf-and-cilium.md#why-this-way-the-two-designs-share-one-idea) |

**mTLS** (mutual TLS) means both sides of a connection present certificates and verify each other. **WireGuard** is a fast VPN protocol built into the Linux kernel. They solve different problems: WireGuard encrypts packets between nodes, whatever pod sent them. mTLS encrypts each connection and identifies the calling workload, so authorization rules can use that identity.

The practice cluster uses neither method. Its kind nodes share a kernel without the WireGuard module, and Calico's encryption also needs WireGuard. The Lima VM has a kernel with the module, so task 10 enables Cilium WireGuard there and checks it with `cilium encrypt status`.

**What this stops.** Pod-to-pod encryption prevents someone on the network path from reading or changing traffic. mTLS also prevents a pod from claiming to be another workload.

**Exam traps.** The Lima VM has one node, and WireGuard encrypts traffic between nodes. No packet crosses the tunnel in this task, so the check verifies the setting and interface rather than traffic encryption. Cilium agents read this setting at startup. In the test run, `cilium encrypt status` showed `Disabled` until the agents restarted. Twelve seconds later, it showed `Encryption: Wireguard (1/1 nodes)`.

## The bigger picture: four fences, each for a different failure

Each protection in this module addresses a different failure:

1. The `securityContext` and Pod Security assume the app has a bug, and keep the attacker from gaining root powers inside the container.
2. Encryption at rest assumes somebody copies etcd, and keeps the copy useless.
3. File-mounted Secrets assume the app leaks its environment, and keep the password out of it.
4. Sandboxes assume the attacker reaches a kernel bug, and put a second kernel in the way.

Pod-to-pod encryption adds another protection for traffic crossing the network.

Platform teams often set these controls centrally, so application teams do not need to configure each one. Templates can label every new namespace with `enforce=restricted`, with a short, reviewed list of exemptions. A cloud KMS or Vault can provide Secrets, often through an operator that writes them as files. Untrusted workloads can run on a separate node pool with gVisor or Kata. A service mesh or the CNI can encrypt traffic by default.

## Why this way

**Why use three fixed levels instead of custom Pod Security rules?** Fixed levels are easier to understand and are included in every cluster. Teams that need additional rules, such as allowing images only from their own registry, can add a policy engine such as Kyverno.

**Why doesn't enforce change pods that are already running?** Admission checks requests. A running pod makes no new request, so its settings are checked only when a controller creates another pod. This also prevents a label change from deleting production pods.

**Why keep `identity` in the provider list?** Existing Secrets stay in plain text until they are rewritten. The API server needs `identity` to read them in the meantime.

**Why not run every pod in gVisor?** gVisor can slow applications down and does not support every syscall, so some apps may fail. Most in-house applications are trusted and work with the other controls. A sandbox is most useful when the code itself is untrusted.

## Task 1: Enforce the restricted standard

**Time budget:** 8 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.4.1
```

**Result**

```text
== setup task 4.4.1
deployment.apps/app created
Waiting for deployment "app" rollout to finish: 0 of 1 updated replicas are available...
deployment "app" successfully rolled out
```

> 1. Make namespace `secure-apps` enforce the `restricted` Pod Security Standard, and warn about it too.
> 2. Deployment `app` in that namespace runs `busybox:1.36` with `sleep`. Change it so that its pods run under `restricted`, as user 1000.

<details>
<summary>Solution</summary>

Label the namespace first. The warning shows which settings the current pod is missing:

**Command**

```bash
k label ns secure-apps pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/warn=restricted
```

**Result**

```text
Warning: existing pods in namespace "secure-apps" violate the new PodSecurity enforce level "restricted:latest"
Warning: app-7459c748d4-h5vfj: allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
namespace/secure-apps labeled
```

The warning lists four gaps: `allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile`. Fix each one in the pod template with `k -n secure-apps edit deploy app`:

```yaml
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
      - name: busybox
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop: ["ALL"]
```

Then run `k -n secure-apps rollout status deploy app`. The new pod starts and the old one is removed. `busybox` defaults to root, so set `runAsUser`; `runAsNonRoot` alone makes the kubelet refuse to start it.

</details>

**Command**

```bash
./lab.sh task check 4.4.1
```

**Result**

```text
== check task 4.4.1
  PASS  namespace secure-apps enforces the restricted standard
  PASS  Deployment app has a ready pod that the namespace admitted
  PASS  no running pod in secure-apps violates restricted
  PASS  a privileged pod is refused in secure-apps
== task 4.4.1: 4 passed, 0 failed
```

## Task 2: Encrypt Secrets at rest

**Time budget:** 10 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.4.2
```

**Result**

```text
== setup task 4.4.2
secret/db-creds created
Sup3rS3cret
```

The setup creates Secret `db-creds` in `vault-test` and prints its password as stored in etcd, where it is still in clear text.

> 1. Encrypt Secrets in etcd with the `aescbc` provider, using the configuration file `/etc/kubernetes/enc/enc.yaml` and a key named `key1`.
> 2. Encrypt the Secrets that already exist, too.
> 3. Prove it with `etcdctl` for `vault-test/db-creds`.

<details>
<summary>Solution</summary>

Create a 32-byte key, then write the configuration file that uses it:

**Command**

```bash
mkdir -p /etc/kubernetes/enc
```

**Result**

```text
No output.
```

**Command**

```bash
head -c 32 /dev/urandom | base64
```

**Result**

```text
E0Go46ihI4xopds2NYObxwfMWXzBzQ/ClXMezcOs0Mw=
```

**Command**

```bash
vim /etc/kubernetes/enc/enc.yaml
```

**Result**

```text
No output.
```

The transcript leaves out the editor session.

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources: [secrets]
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: <the base64 key>
  - identity: {}
```

Back up the API server manifest, then add the flag, a volume mount and a volume, as in [module 4.2, task 3](02-hardening-access-to-the-api.md#task-3-restrict-anonymous-access-to-the-api):

```yaml
    - --encryption-provider-config=/etc/kubernetes/enc/enc.yaml
...
    - mountPath: /etc/kubernetes/enc
      name: enc
      readOnly: true
...
  - hostPath:
      path: /etc/kubernetes/enc
      type: DirectoryOrCreate
    name: enc
```

When the API server is back, rewrite every Secret so each one gets encrypted, and look at etcd:

**Command**

```bash
k get secrets -A -o json | k replace -f -
```

**Result**

```text
secret/ingress-nginx-admission replaced
secret/bootstrap-token-6uqqt7 replaced
secret/bootstrap-token-acm1tv replaced
secret/db-creds replaced
```

**Command**

```bash
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt \
  --key=/etc/kubernetes/pki/apiserver-etcd-client.key \
  get /registry/secrets/vault-test/db-creds --print-value-only | head -c 48 | od -c
```

**Result**

```text
{"level":"warn","ts":"2026-11-15T12:45:23.919374Z","caller":"flags/flag.go:94","msg":"unrecognized environment variable","environment-variable":"ETCDCTL_API=3"}
0000000   k   8   s   :   e   n   c   :   a   e   s   c   b   c   :   v
0000020   1   :   k   e   y   1   : 021 372 257 242 365 263   E 353 177
0000040   G 362 240 201 250   [   w 316   G   d   G 353 200 225 206 025
0000060
```

The certificate paths come from the API server's own `--etcd-*` flags, so `grep etcd /etc/kubernetes/manifests/kube-apiserver.yaml` finds them when you forget. etcdctl 3.7 no longer needs `ETCDCTL_API=3` and prints a warning about it, but older versions in exam environments still need it. In the test run, the value started with `k8s:enc:aescbc:v1:key1:`, and the replace rewrote 4 Secrets.

</details>

**Command**

```bash
./lab.sh task check 4.4.2
```

**Result**

```text
== check task 4.4.2
  PASS  the API server runs with --encryption-provider-config
  PASS  Secret db-creds is stored with prefix k8s:enc:aescbc:v1:
  PASS  the password no longer appears in etcd in clear text
  PASS  kubectl still reads the Secret
== task 4.4.2: 4 passed, 0 failed
```

## Task 3: A Secret as a file, not an environment variable

**Time budget:** 5 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.4.3
```

**Result**

```text
== setup task 4.4.3
secret/api-token created
pod/api created
pod/api condition met
```

> Pod `api` in namespace `orders` reads Secret `api-token` through the environment variable `API_TOKEN`. Change it to read the Secret as a read-only file at `/etc/api/token`, and remove the variable. Keep the pod name.

<details>
<summary>Solution</summary>

A pod's containers don't change in place, so save the pod, delete it and create it again:

**Command**

```bash
k -n orders get pod api -o yaml > api.yaml
```

**Result**

```text
No output.
```

**Command**

```bash
vim api.yaml       # remove env, add volumeMounts and volumes
```

**Result**

```text
No output.
```

**Command**

```bash
k -n orders replace --force -f api.yaml
```

**Result**

```text
pod "api" deleted from orders namespace
pod/api replaced
```

The transcript leaves out the editor session, which makes the change the YAML below shows.

```yaml
spec:
  containers:
  - name: api
    image: busybox:1.36
    command: [sleep, 1d]
    volumeMounts:
    - {name: token, mountPath: /etc/api, readOnly: true}
  volumes:
  - name: token
    secret: {secretName: api-token}
```

`replace --force` deletes the pod and creates it again in one step, and afterwards `k -n orders exec api -- cat /etc/api/token` prints `t0k3n-123`.

</details>

**Command**

```bash
./lab.sh task check 4.4.3
```

**Result**

```text
== check task 4.4.3
  PASS  pod api has no environment variable from a Secret
  PASS  pod api mounts Secret api-token read-only at /etc/api
  PASS  the token is readable at /etc/api/token
== task 4.4.3: 3 passed, 0 failed
```

## Task 4: Sandbox a pod with gVisor

**Time budget:** 5 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.4.4
```

**Result**

```text
== setup task 4.4.4
deployment.apps/untrusted created
Waiting for deployment "untrusted" rollout to finish: 0 of 1 updated replicas are available...
deployment "untrusted" successfully rolled out
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runsc]
  runtime_type = 'io.containerd.runsc.v1'
```

> 1. Create a RuntimeClass `gvisor` for the containerd handler `runsc`.
> 2. Make Deployment `untrusted` in namespace `sandbox` run its pods with it.

<details>
<summary>Solution</summary>

The RuntimeClass page in the Kubernetes docs has this YAML, which you copy and adjust:

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
```

**Command**

```bash
k apply -f rc.yaml
```

**Result**

```text
runtimeclass.node.k8s.io/gvisor created
```

**Command**

```bash
k -n sandbox patch deploy untrusted -p '{"spec":{"template":{"spec":{"runtimeClassName":"gvisor"}}}}'
```

**Result**

```text
deployment.apps/untrusted patched
```

**Command**

```bash
k -n sandbox rollout status deploy untrusted
```

**Result**

```text
Waiting for deployment "untrusted" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "untrusted" rollout to finish: 1 old replicas are pending termination...
deployment "untrusted" successfully rolled out
```

**Command**

```bash
k -n sandbox exec deploy/untrusted -- dmesg | head -2
```

**Result**

```text
[   0.000000] Starting gVisor...
[   0.577100] Recruiting cron-ies...
```

`dmesg` inside a gVisor pod shows gVisor's own made-up kernel log, which in the test run began `[   0.000000] Starting gVisor...`. A normal pod gets `dmesg: klogctl: Operation not permitted` instead, because it shares the host kernel and may not read its log.

</details>

**Command**

```bash
./lab.sh task check 4.4.4
```

**Result**

```text
== check task 4.4.4
  PASS  RuntimeClass gvisor uses handler runsc
  PASS  Deployment untrusted uses RuntimeClass gvisor
  PASS  the running pod's kernel is gVisor
== task 4.4.4: 3 passed, 0 failed
```

## Task 5: Rotate the encryption key

**Time budget:** 10 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.4.5
```

**Result**

```text
== setup task 4.4.5
secret/app-secret created
  - aescbc:
      keys:
      - name: key1
        secret: <hidden>
  - identity: {}
  stored as: k8s:enc:aescbc:v1:key1:
```

The setup starts from task 2's result and applies its solution when encryption is off. It prints how the Secret sits in etcd, which in the test run was `stored as: k8s:enc:aescbc:v1:key1:`.

> The API server encrypts Secrets with the `aescbc` key `key1` from `/etc/kubernetes/enc/enc.yaml`. Rotate to a new key `key2`: every Secret in etcd ends up encrypted with `key2`, and the file no longer holds `key1`. Keep the file's path.

<details>
<summary>Solution</summary>

Step 1 puts the new key on top of the list:

**Command**

```bash
cp /etc/kubernetes/enc/enc.yaml /root/
```

**Result**

```text
No output.
```

**Command**

```bash
head -c 32 /dev/urandom | base64
```

**Result**

```text
VvafQ3jl97ZKzGW2k5m9h7sM6DnRbNypf8PEEsrWgO4=
```

**Command**

```bash
vim /etc/kubernetes/enc/enc.yaml
```

**Result**

```text
No output.
```

The transcript leaves out the editor session.

```yaml
  - aescbc:
      keys:
      - name: key2
        secret: <the new base64 key>
      - name: key1
        secret: <the old key, unchanged>
```

Step 2 is a restart. The API server reads the file only at start, and the manifest didn't change, so the kubelet sees no reason to restart it, which means you move the manifest out of the folder and back:

**Command**

```bash
mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/
```

**Result**

```text
No output.
```

**Command**

```bash
watch crictl ps --name kube-apiserver        # wait until the container is gone
```

**Result**

```text
CONTAINER           IMAGE               CREATED             STATE               NAME                ATTEMPT             POD ID              POD                 NAMESPACE
```

**Command**

```bash
mv /root/kube-apiserver.yaml /etc/kubernetes/manifests/
```

**Result**

```text
No output.
```

`watch` redraws its screen every 2 seconds until you press Ctrl-C, and the transcript shows the last screen, with the container gone.

Step 3 rewrites every Secret, once `k get nodes` answers again:

**Command**

```bash
k get secrets -A -o json | k replace -f -
```

**Result**

```text
secret/ingress-nginx-admission replaced
secret/bootstrap-token-6uqqt7 replaced
secret/bootstrap-token-acm1tv replaced
secret/api-token replaced
secret/app-secret replaced
secret/db-creds replaced
```

Step 4 deletes the two `key1` lines and restarts the API server the same way. Then prove the result with etcdctl, using the variables from task 2:

**Command**

```bash
etcdctl ... get /registry/secrets/rotate-me/app-secret --print-value-only | head -c 23; echo
```

**Result**

```text
{"level":"warn","ts":"2026-11-15T12:48:03.539579Z","caller":"flags/flag.go:94","msg":"unrecognized environment variable","environment-variable":"ETCDCTL_API=3"}
k8s:enc:aescbc:v1:key2:
```

The `...` in the command stands for the etcdctl flags of task 2, and the transcript ran it with them.

In the test run, that printed `k8s:enc:aescbc:v1:key2:`. The rewrite touched 5 Secrets in one test run and 6 in another, and the two restarts made the whole rotation take 71 seconds.

</details>

**Command**

```bash
./lab.sh task check 4.4.5
```

**Result**

```text
== check task 4.4.5
  PASS  app-secret is stored with key2
  PASS  every Secret in etcd is stored with key2
  PASS  the configuration no longer holds key1, and key2 comes first
  PASS  kubectl still reads app-secret
== task 4.4.5: 4 passed, 0 failed
```

## Task 6: Pod Security levels, modes and versions

**Time budget:** 4 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.4.6
```

**Result**

```text
== setup task 4.4.6
deployment.apps/legacy created
Waiting for deployment "legacy" rollout to finish: 0 of 1 updated replicas are available...
deployment "legacy" successfully rolled out
```

> Namespace `psa-levels` runs Deployment `legacy` with nginx as root. Configure Pod Security for the namespace:
>
> 1. Enforce `baseline`, pinned to the rules of Kubernetes v1.37.
> 2. Warn and audit at `restricted`, with the newest rules.
>
> `legacy` keeps running.

<details>
<summary>Solution</summary>

**Command**

```bash
k label ns psa-levels \
  pod-security.kubernetes.io/enforce=baseline pod-security.kubernetes.io/enforce-version=v1.37 \
  pod-security.kubernetes.io/warn=restricted pod-security.kubernetes.io/warn-version=latest \
  pod-security.kubernetes.io/audit=restricted pod-security.kubernetes.io/audit-version=latest
```

**Result**

```text
namespace/psa-levels labeled
```

Write `latest` explicitly even though it is the default, because the task asks for it and a check reads the label. Then test both levels with server-side dry runs:

**Command**

```bash
k -n psa-levels run t1 --image=busybox:1.36 --privileged --dry-run=server -- sleep 1   # Forbidden
```

**Result**

```text
Error from server (Forbidden): pods "t1" is forbidden: violates PodSecurity "baseline:v1.37": privileged (container "t1" must not set securityContext.privileged=true)
```

**Command**

```bash
k -n psa-levels run t2 --image=nginx:1.27-alpine --dry-run=server                      # Warning, then created
```

**Result**

```text
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "t2" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "t2" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "t2" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "t2" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
pod/t2 created (server dry run)
```

In the test run, the second command printed `Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false ...` and then `pod/t2 created (server dry run)`. nginx as root passes `baseline`, so `legacy` keeps running.

</details>

**Command**

```bash
./lab.sh task check 4.4.6
```

**Result**

```text
== check task 4.4.6
  PASS  enforce is baseline, pinned to v1.37
  PASS  warn and audit are restricted, at version latest
  PASS  a privileged pod is refused
  PASS  a root nginx pod is admitted, with a restricted warning
  PASS  Deployment legacy keeps its ready pod
== task 4.4.6: 5 passed, 0 failed
```

## Task 7: Cluster-wide Pod Security defaults with exemptions

**Time budget:** 10 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.4.7
```

**Result**

```text
== setup task 4.4.7
  a privileged pod in psa-default today: pod/t created (server dry run)
```

The setup shows the cluster's default today, and in the test run a privileged pod in an unlabelled namespace got `pod/t created (server dry run)`.

> Configure Pod Security for every namespace without labels, through the file `/etc/kubernetes/admission/psa.yaml`:
>
> 1. Enforce `baseline`. Warn and audit at `restricted`. Use the newest rules for all three.
> 2. Exempt the namespaces `kube-system` and `monitoring-agents`.

<details>
<summary>Solution</summary>

Write the file from the theory section, then point the API server at it, after a backup of the manifest:

```yaml
    - --admission-control-config-file=/etc/kubernetes/admission/psa.yaml
...
    - mountPath: /etc/kubernetes/admission
      name: admission
      readOnly: true
...
  - hostPath:
      path: /etc/kubernetes/admission
      type: DirectoryOrCreate
    name: admission
```

The "Enforce Pod Security Standards by configuring the built-in admission controller" page in the Kubernetes docs holds the YAML. Once the API server answers, test three namespaces:

**Command**

```bash
k -n psa-default run t1 --image=busybox:1.36 --privileged --dry-run=server -- sleep 1        # Forbidden
```

**Result**

```text
Error from server (Forbidden): pods "t1" is forbidden: violates PodSecurity "baseline:latest": privileged (container "t1" must not set securityContext.privileged=true)
```

**Command**

```bash
k -n psa-default run t2 --image=nginx:1.27-alpine --dry-run=server                           # Warning, then created
```

**Result**

```text
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "t2" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "t2" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "t2" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "t2" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
pod/t2 created (server dry run)
```

**Command**

```bash
k -n monitoring-agents run t3 --image=busybox:1.36 --privileged --dry-run=server -- sleep 1  # created, exempt
```

**Result**

```text
pod/t3 created (server dry run)
```

In the test run, the restart took 61 seconds, and the defaults hit every namespace without labels from then on, including ones created later.

</details>

**Command**

```bash
./lab.sh task check 4.4.7
```

**Result**

```text
== check task 4.4.7
  PASS  the API server reads /etc/kubernetes/admission/psa.yaml
  PASS  a privileged pod in the unlabelled namespace psa-default is refused
  PASS  a root nginx pod in psa-default gets a restricted warning but runs
  PASS  a privileged pod in monitoring-agents is admitted
  PASS  the API server pod is Ready
== task 4.4.7: 5 passed, 0 failed
```

## Task 8: Pods that reach into the node

**Time budget:** 6 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.4.8
```

**Result**

```text
== setup task 4.4.8
pod/web created
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "c" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "c" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "c" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "c" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
Warning: would violate PodSecurity "restricted:latest": host namespaces (hostPID=true), allowPrivilegeEscalation != false (container "c" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "c" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "c" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "c" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
pod/node-debug created
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "c" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "c" must set securityContext.capabilities.drop=["ALL"]), restricted volume types (volume "host" uses restricted volume type "hostPath"), runAsNonRoot != true (pod or container "c" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "c" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
pod/log-reader created
pod/api created
Warning: would violate PodSecurity "restricted:latest": host namespaces (hostNetwork=true), allowPrivilegeEscalation != false (container "c" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "c" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "c" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "c" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
pod/net-tool created
Warning: would violate PodSecurity "restricted:latest": privileged (container "c" must not set securityContext.privileged=true), allowPrivilegeEscalation != false (container "c" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "c" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "c" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "c" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
pod/metrics created
pod/cache created
  team-blue/log-reader
  team-blue/node-debug
  team-blue/web
  team-green/api
  team-green/cache
  team-green/metrics
  team-green/net-tool
```

> Namespaces `team-blue` and `team-green` run seven pods. Delete every pod that shares a host namespace (PID, network or IPC), mounts a `hostPath` volume, or runs a privileged container. Leave the others running.

<details>
<summary>Solution</summary>

`jsonpath` prints the fields side by side, one pod per line, so the risky ones stand out:

**Command**

```bash
for n in team-blue team-green; do
```

**Result**

```text
  k -n $n get pods -o jsonpath='{range .items[*]}{.metadata.name}{" pid="}{.spec.hostPID}{" net="}{.spec.hostNetwork}{" ipc="}{.spec.hostIPC}{" priv="}{.spec.containers[*].securityContext.privileged}{" vols="}{.spec.volumes[*].hostPath.path}{"\n"}{end}'
done
log-reader pid= net= ipc= priv= vols=/
node-debug pid=true net= ipc= priv= vols=
web pid= net= ipc= priv= vols=
api pid= net= ipc= priv= vols=
cache pid= net= ipc= priv= vols=
metrics pid= net= ipc= priv=true vols=
net-tool pid= net=true ipc= priv= vols=
```

Empty fields mean "not set". In the test run, four pods had something: `node-debug` (hostPID), `log-reader` (a hostPath of `/`), `net-tool` (hostNetwork) and `metrics` (privileged). `cache` mounts an `emptyDir`, which lives inside the pod's own storage and is harmless here.

**Command**

```bash
k -n team-blue delete pod node-debug log-reader
```

**Result**

```text
pod "node-debug" deleted from team-blue namespace
pod "log-reader" deleted from team-blue namespace
```

**Command**

```bash
k -n team-green delete pod net-tool metrics
```

**Result**

```text
pod "net-tool" deleted from team-green namespace
pod "metrics" deleted from team-green namespace
```

Both namespaces carry `pod-security.kubernetes.io/enforce=privileged`, which explains how those pods got in, and changing the label to `baseline` afterwards keeps new ones out.

</details>

**Command**

```bash
./lab.sh task check 4.4.8
```

**Result**

```text
== check task 4.4.8
  PASS  node-debug (hostPID) is gone
  PASS  log-reader (hostPath /) is gone
  PASS  net-tool (hostNetwork) is gone
  PASS  metrics (privileged) is gone
  PASS  web, api and cache still run
== task 4.4.8: 5 passed, 0 failed
```

## Task 9: A sandbox only on the nodes that have it

**Time budget:** 6 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.4.9
```

**Result**

```text
== setup task 4.4.9
  runsc on practice-worker: /usr/local/bin/runsc   runsc on practice-control-plane: none
```

> Only `practice-worker` has gVisor. Label it `sandbox=gvisor`. Create a RuntimeClass `gvisor-pinned` for the handler `runsc` that sends its pods only to nodes with that label. Then create Deployment `scanner` in namespace `sandbox-sched`, image `busybox:1.36`, command `sleep 1d`, 3 replicas, with that RuntimeClass.

<details>
<summary>Solution</summary>

**Command**

```bash
k label node practice-worker sandbox=gvisor
```

**Result**

```text
node/practice-worker labeled
```

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor-pinned
handler: runsc
scheduling:
  nodeSelector:
    sandbox: gvisor
```

**Command**

```bash
k -n sandbox-sched create deploy scanner --image=busybox:1.36 --replicas=3 $do -- sleep 1d > scanner.yaml
```

**Result**

```text
No output.
```

**Command**

```bash
vim scanner.yaml      # add runtimeClassName: gvisor-pinned under the pod template's spec
```

**Result**

```text
No output.
```

**Command**

```bash
k apply -f scanner.yaml
```

**Result**

```text
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "busybox" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "busybox" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "busybox" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "busybox" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
deployment.apps/scanner created
```

**Command**

```bash
k -n sandbox-sched get pods -o wide
```

**Result**

```text
NAME                       READY   STATUS    RESTARTS   AGE   IP              NODE     NOMINATED NODE   READINESS GATES
scanner-85dff684c9-hssgc   1/1     Running   0          1s    10.244.135.82   practice-worker   <none>           <none>
scanner-85dff684c9-rh2lt   1/1     Running   0          1s    10.244.135.80   practice-worker   <none>           <none>
scanner-85dff684c9-xxxts   1/1     Running   0          1s    10.244.135.81   practice-worker   <none>           <none>
```

The transcript leaves out the editor session, which adds `runtimeClassName: gvisor-pinned`.

In the test run, all three pods landed on `practice-worker`, and each one carried `nodeSelector: {"sandbox":"gvisor"}`, copied in from the RuntimeClass.

</details>

**Command**

```bash
./lab.sh task check 4.4.9
```

**Result**

```text
== check task 4.4.9
  PASS  practice-worker carries the label sandbox=gvisor, practice-control-plane does not
  PASS  RuntimeClass gvisor-pinned uses runsc and schedules onto sandbox=gvisor
  PASS  Deployment scanner has 3 ready pods, all on practice-worker, all under gVisor
== task 4.4.9: 3 passed, 0 failed
```

## Task 10: Cilium encryption, on a VM

The WireGuard task needs Cilium on a kernel that belongs to one machine, so it sits in [module 4.7](07-kernel-and-host-security.md#task-5-pod-to-pod-encryption-with-cilium) as its task 5.

## Clean up

Tasks 2, 5 and 7 changed the API server, and task 9 labelled a node, so `./lab.sh practice reset` returns to a fresh cluster.
