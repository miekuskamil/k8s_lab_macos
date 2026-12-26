# Module 4.6: Runtime security and auditing

> New to a term here, like audit policy or syscall? The [glossary](../glossary.md#the-practice-cluster-and-the-security-modules) explains every term the security modules use.

**Before this module:** [module 4.5](05-supply-chain-security.md), and the practice cluster fresh from `./lab.sh practice reset`.

The earlier modules focus on keeping attackers out. This module asks what to do if someone gets in. Three questions matter: what did they do through the API, what are they doing inside a container now, and how much damage can the container allow? Audit logs answer the first question, Falco helps answer the second, and read-only filesystems, seccomp and AppArmor limit the third. This module has 11 tasks here and two in module 4.7. Allow about 2 hours.

## The module in one table

The tasks answer these questions. One task combines the evidence into a timeline:

| Question | Tool | Task |
|---|---|---|
| What did they do through the API? | audit logs | 1, 10, 11 |
| What are they doing inside the container right now? | Falco | 2, 7, 8, 9 |
| How much damage does the container let them do? | read-only root, seccomp, AppArmor | 3, 4, 13; AppArmor in module 4.7, tasks 6 and 7 |
| What happened, from start to end? | audit log and Falco together | 6 |

## Concept: syscalls, the kernel boundary

Every important action by a container crosses the boundary between its process and the kernel. A **system call**, or syscall, is a request from a program to the kernel. For example, `openat` opens a file, `execve` starts a program, `connect` opens a network connection and `chmod` changes file permissions. Programs use system calls to access files, the network and other processes. [Module 3.21](../3-istio/21-ebpf-and-cilium.md#concept-kernel-space-and-user-space) explains the boundary between user space and kernel space.

This boundary is a useful place to apply security controls:

1. Every action passes it, so a check there misses nothing, whatever language or tool the attacker uses.
2. Attackers need syscalls too, because an exploit that breaks out of a container calls the kernel, a cryptominer opens connections, and a shell starts with `execve`.

Three tools in this module check actions at this boundary. The diagram follows one `open()` call through them:

![One system call passes seccomp, then AppArmor, then reaches the kernel; Falco gets a copy and writes an alert](../../docs/diagrams/chapters/cks-runtime-layers.svg)

The call passes through these five steps:

1. The container's process makes the call.
2. **seccomp** checks the syscall's number against a filter and blocks the ones the profile forbids. It knows nothing about files or paths.
3. **AppArmor** checks the file path or capability against a profile and blocks what the profile denies.
4. The kernel does the work, and Falco's probe gets a copy of the event.
5. Falco matches a rule and writes an alert. It blocks nothing.

gVisor, covered in [module 4.4](04-hardening-workloads.md#concept-sandboxes-a-second-kernel), works differently: it handles the syscall before the host kernel sees it. The tools protect different parts of the path:

| Tool | Decides by | Action | Stops |
|---|---|---|---|
| seccomp | syscall number, sometimes its arguments | block | whole families of kernel features, such as `mount` or `kexec_load` |
| AppArmor | file path, capability, network access | block | writes to `/etc`, reads of keys, raw sockets |
| gVisor | everything, by answering it in user space | replace the kernel | kernel bugs from reaching the host |
| Falco | any field of the event | alert only | nothing, but it tells you |

**Prevention** blocks an action before it happens. **Detection** reports an action after it occurs. Prevention depends on knowing what an app should not do; a wrong rule can break the app. Detection can report unexpected actions, but cannot undo them. A good setup uses prevention for known risks and detection for the rest.

## Concept: seccomp, a filter on syscalls

A typical web server needs only a few dozen of Linux's more than 300 system calls. Every other syscall is extra code the process might reach. **seccomp** (secure computing mode) attaches a filter to a process. The kernel checks each syscall against that filter before running it.

A seccomp profile is a JSON file. It sets a default action and can give specific syscalls their own actions:

| Action | Effect |
|---|---|
| `SCMP_ACT_ALLOW` | the syscall runs |
| `SCMP_ACT_ERRNO` | the syscall fails with an error, such as "Operation not permitted". The process keeps running |
| `SCMP_ACT_KILL_PROCESS` | the kernel kills the process |
| `SCMP_ACT_LOG` | the syscall runs, and the kernel logs it. Handy for learning what an app needs |

A pod selects a profile in `securityContext.seccompProfile`, using one of three types:

1. `RuntimeDefault` uses containerd's built-in profile, an allow list that leaves out dangerous syscalls such as `mount`, `reboot` and `kexec_load`. The `restricted` Pod Security level asks for it.
2. `Localhost` loads a profile from a file on the node, below the kubelet's seccomp folder `/var/lib/kubelet/seccomp/`. The pod names the path below that folder in `localhostProfile`.
3. `Unconfined` means no filter at all.

Without a profile, a pod uses `Unconfined`, unless the kubelet sets `seccompDefault: true` to use `RuntimeDefault`.

**What this stops.** seccomp can block a compromised process from using kernel features it does not need. This can prevent classes of container escapes before a kernel bug is found.

**Exam traps.** The profile file must exist on the node where the pod runs. If the path is wrong, the pod stays in `CreateContainerError`. The test error showed the path it tried: `cannot load seccomp profile "/var/lib/kubelet/seccomp/profiles/missing.json"`. In task 4, the profile blocked `chmod`. The container printed `chmod: /tmp/f: Operation not permitted`, but could still write the file.

## Concept: AppArmor, a filter on paths

seccomp checks syscall numbers. It can allow or deny `openat`, but cannot allow it for most files and deny it for `/etc/shadow`. **AppArmor** can make that distinction. It is a Linux security module that checks accesses against a **profile**, a text file with rules for paths, capabilities and network access:

```text
profile cks-deny-write flags=(attach_disconnected) {
  #include <abstractions/base>
  file,
  deny /** w,
}
```

The profile from [module 4.7, task 6](07-kernel-and-host-security.md#task-6-an-apparmor-profile) includes basic rules programs need, allows file access generally and denies writes. AppArmor profiles have two modes:

1. **Enforce** blocks what the rules deny and logs it.
2. **Complain** blocks nothing and only logs what enforce mode would block, which teams use to learn what an app does before they enforce.

The profile must be loaded into the kernel on the node that runs the pod. Load and check it on that node:

**Command**

```bash
apparmor_parser -Q /root/cks/cks-deny-write            # parse only: finds syntax errors, loads nothing
```

**Result**

```text
No output.
```

**Command**

```bash
cp /root/cks/cks-deny-write /etc/apparmor.d/           # the boot-time folder, so it survives a reboot
```

**Result**

```text
No output.
```

**Command**

```bash
apparmor_parser -r /etc/apparmor.d/cks-deny-write      # load it, or replace an older version
```

**Result**

```text
No output.
```

**Command**

```bash
aa-status | grep cks-deny-write                        # listed under "profiles are in enforce mode"
```

**Result**

```text
   cks-deny-write
```

A pod selects a profile with `securityContext.appArmorProfile`. Its `type` can be `RuntimeDefault` (the runtime's default), `Localhost` (a profile loaded on the node and named in `localhostProfile`) or `Unconfined`. Before Kubernetes 1.30, an annotation selected the profile. Some exam tasks still show that older form, but use the field in new manifests.

**What this stops.** AppArmor can stop a compromised process from writing to protected paths, reading keys it does not need or using denied capabilities, even when it runs as root inside the container.

**Exam traps.** `localhostProfile` must use the profile name after `profile` in the file, not the file name. If the node has not loaded that profile, the kubelet cannot create the container. In the test run, the pod showed `CreateContainerError` with `apparmor profile not found cks-nginx`. A Deployment may place pods on any node, so every eligible node needs the profile. The OrbStack kernel does not have AppArmor, so the kubelet there refuses AppArmor pods with `Cannot enforce AppArmor: AppArmor is not enabled on the host`. That is why these tasks run on the Lima VM.

## Concept: immutable containers

The image describes what should run, but a container's root filesystem is writable by default. An attacker with a shell can add tools under `/usr/bin`, change configuration or replace a binary. Those changes last as long as the container.

An **immutable** container does not change after it starts. Setting `readOnlyRootFilesystem: true` prevents writes to its root filesystem, so an attacker cannot add tools or change files there. Most programs still need writable folders for caches, sockets and temporary files. Give those folders an `emptyDir` volume, a scratch area that lasts as long as the pod. To change the application, build and deploy a new image, leaving a record of the change.

**What this stops.** A read-only root filesystem prevents an attacker from installing tools, replacing binaries or changing configuration at runtime. Writes outside the `emptyDir` folders fail, making attempted changes visible.

**Exam traps.** nginx needs writable folders at `/var/cache/nginx`, `/run` and `/tmp`. Without them, the test pod entered `CrashLoopBackOff` with `mkdir() "/var/cache/nginx/client_temp" failed (30: Read-only file system)`. Every container must set `readOnlyRootFilesystem: true`, and none may be privileged. A privileged container can remount filesystems, defeating the read-only setting. Task 13 checks both conditions.

## Concept: audit logs, the API's flight recorder

Every change to cluster state goes through the API server, so it can record who did what. Without that record, an incident investigation has little evidence to use. An **audit log** stores this activity, but kubeadm leaves it disabled.

![A request produces events at each stage inside the API server, the audit policy picks a level with the first rule that matches, and a backend writes the events to a log file or a webhook](../../docs/diagrams/chapters/cks-audit-pipeline.svg)

An audit event passes through three steps before it reaches a log:

1. A request arrives, and the API server produces an event at each **stage** of its life.
2. The **audit policy** finds the first rule that matches the request and takes its level. Level `None` drops the event.
3. A **backend** writes the event: the log backend to a file, the webhook backend to an outside service.

The stages are `RequestReceived` (when the request arrives), `ResponseStarted` (for long requests such as a watch), `ResponseComplete` (when the response is sent) and `Panic` (if the API server crashes while handling the request). Use `omitStages` to drop stages you do not need, often `RequestReceived`.

Each rule sets a level, and the level decides how much of the request the log keeps:

| Level | Records |
|---|---|
| `None` | nothing |
| `Metadata` | who, when, which verb on which object, the response code. No bodies |
| `Request` | metadata plus the object the client sent |
| `RequestResponse` | metadata plus both the request and the response bodies |

A rule can match `users`, `userGroups`, `verbs`, `namespaces` and `nonResourceURLs`, as well as resources. Every field in the rule must match. One policy can log a suspicious user's actions at `RequestResponse`, drop noisy `system:kube-proxy` watches with `None`, and log pod creation at `Request`. Rule order matters: put a Secret rule at `Metadata` above a rule for that user to avoid logging Secret bodies.

The log backend writes one JSON object per line. Flags set the policy file, log path and retention limits for days, files and megabytes. The policy and log folder are on the node, so the API server pod needs two `hostPath` volumes. The log volume must be writable.

**What this stops.** Audit logs do not block actions. They help keep API activity from going unseen and can show who deleted a namespace, when it happened and the source address.

**Exam traps.** Two habits help keep audit logs useful and safe. Put Secrets, ConfigMaps and TokenReviews near the top at `Metadata`, because `Request` or higher would copy their bodies, including passwords, into the log. End with a catch-all rule, usually `- level: None` or `- level: Metadata`, to define what happens to other requests. The API server reads the policy at startup. In task 11, restarting it took 42 seconds.

### Reading an audit log

Each line is one event. A request can produce up to four events, so count only `ResponseComplete` events if you want to count requests. These fields answer common questions:

| Question | Field |
|---|---|
| who | `user.username`, and `user.groups` |
| from which pod, for a service account token | `user.extra["authentication.kubernetes.io/pod-name"]` |
| did what | `verb`, `objectRef.resource`, `objectRef.namespace`, `objectRef.name` |
| with which tool | `userAgent` |
| did it work | `responseStatus.code` |

Use `grep` to find candidate lines and `python3 -m json.tool` to read one event. A `list` request has no `objectRef.name`, unlike a `get`.

## Concept: Falco, a camera on the kernel

seccomp and AppArmor block actions you expected, but attackers may do something else. **Falco** is a CNCF runtime-security tool that watches syscalls on the node and reports events that match its rules. Like a security camera, it records and raises an alarm but does not lock a door.

![A container's syscall reaches the kernel, Falco's eBPF probe copies the event to user space, the rule engine matches it, and the output writes an alert line for you to read](../../docs/diagrams/chapters/cks-falco-path.svg)

An alert follows five steps from the syscall to the message you read:

1. A process in a container makes a syscall, for example `execve` for `bash`.
2. Falco's **driver** in the kernel sees it. The driver collects events. The practice cluster uses a modern eBPF probe; other systems may use an older eBPF probe or a kernel module.
3. The driver copies the event into a buffer that Falco reads in user space. Falco adds context: the process tree, the container, the pod and its namespace.
4. The rule engine compares the event with every rule.
5. A matching rule creates an alert line and sends it to configured **outputs**, such as standard output, a file, syslog, a program or HTTP. Falcosidekick is a companion service that can forward alerts to chat, SIEMs and other systems.

Falco runs its rules after the syscall happened, in user space, so it never slows the syscall down and never stops it.

### Rules, lists and macros

A rule has a condition, an output and a priority:

```yaml
- rule: Shell in container (cks)
  desc: A shell runs inside a container
  condition: spawned_process and container and proc.name in (sh, bash, ash, dash)
  output: "shell in container (user=%user.name ns=%k8s.ns.name pod=%k8s.pod.name cmd=%proc.cmdline)"
  priority: WARNING
```

`spawned_process` and `container` are **macros**: named conditions from Falco's default rules. The `%` fields add event details to the alert. Each rule also has a **priority**: `EMERGENCY`, `ALERT`, `CRITICAL`, `ERROR`, `WARNING`, `NOTICE`, `INFORMATIONAL` or `DEBUG`. Falco's `priority` setting drops alerts below the level you choose.

A Falco rules file can contain three kinds of items:

1. A **list** names a set of values: `- list: cks_pkg_mgrs` with `items: [apk, apt, dpkg]`.
2. A **macro** names a piece of condition: `- macro: cks_in_pod` with `condition: (container and k8s.ns.name exists)`.
3. A **rule** uses both: `condition: spawned_process and cks_in_pod and proc.name in (cks_pkg_mgrs)`.

Lists and macros make long conditions easier to read. A list change affects every rule that uses it.

Falco loads `/etc/falco/falco_rules.yaml`, then `falco_rules.local.yaml`, then each file in `/etc/falco/rules.d/`. It watches these files and reloads when they change. Do not edit `/etc/falco/falco_rules.yaml`: a package upgrade can overwrite it, and `dpkg -V falco` will show the change. To change a default rule, add an `override` block in a file under `rules.d/`:

```yaml
- rule: Read sensitive file untrusted
  priority: CRITICAL
  override:
    priority: replace

- rule: Terminal shell in container
  enabled: false
  override:
    enabled: replace
```

`replace` changes a field's value. `append` adds to it, which can extend a condition (`and not proc.name = backup`) or an output. Files under `rules.d/` load after the defaults, so the override can find the rule.

On the practice cluster, Falco runs as the `falco-modern-bpf` systemd service on `practice-worker`. Its alerts go to the journal, so read them with `journalctl -u falco-modern-bpf`. The default rules already flag events such as reading `/etc/shadow`, with `Sensitive file opened for reading by non-trusted program`.

**What this stops.** Falco helps detect activity such as a shell in a production container, an unexpected package manager or a process reading private keys. Its alert can include the pod name, making the activity easier to investigate.

**Exam traps.** Falco 0.45 adds container and Kubernetes fields to every alert. Fields such as `container_name=`, `k8s_pod_name=` and `k8s_ns_name=` appear at the end, even if the rule output does not include them. Use these fields to identify the pod behind a default-rule alert. The alert shows the rule's output text, not its name, so search the rule files for that text. On OrbStack, Falco can see events from other machines that share the kernel. In the test run, Falco on `practice-worker` reported `Log files were tampered` for a file on `practice-control-plane`. It also reported commands from the `practice-control-plane` shell with `ns=<NA>`. Filter by `ns=` or `k8s_pod_name=` to focus on pods.

## Concept: investigating an attack

An attack often moves through several phases, each leaving different evidence:

1. Get in: an exploited app, a stolen token, a leaked kubeconfig.
2. Look around: list pods and Secrets, read files, scan the network.
3. Gain more rights: read a token with more power, start a privileged pod.
4. Reach the goal: steal data, run a miner, plant a backdoor.
5. Cover the tracks: delete logs, remove the pod.

The audit log shows API activity. Since 1.30, a ServiceAccount token's audit entry also names the pod and node it came from, so you can trace an API request to a pod. Falco shows activity inside containers, such as shells, file reads and downloads. Together, the two records can show an attack from start to finish.

Respond in a safe order. First contain the attack: scale the Deployment to zero or isolate the pod with a deny-all NetworkPolicy. Then preserve evidence by copying the logs before they rotate. After that, remove the cause and replace any credentials the attacker may have accessed.

**Exam traps.** Tasks may ask who deleted a Secret and which pod made the request, or which pod is searching for keys. In task 6, `user.username` identified the ServiceAccount and `user.extra` identified the pod. For a Falco alert, use `k8s_pod_name=` to find the pod, then check its owner with `k get pod -o jsonpath='{.metadata.ownerReferences}'`. Deleting a pod owned by a ReplicaSet only causes a replacement pod to start.

## The bigger picture: assume breach

Security teams cannot rely on a perfect wall. **Assume breach** means planning as if an attacker may already be inside, then working to detect and limit them. This module applies that approach:

1. Limit: read-only roots, seccomp and AppArmor shrink what a compromised container does.
2. See: Falco watches the kernel, and the audit log watches the API.
3. Respond: the investigation joins both records into one story.

Platform teams send audit logs and Falco alerts to a central system, often a **SIEM** (security information and event management system). If an attacker gains root on a node, those central records remain available. Teams may start seccomp and AppArmor in learning modes (`SCMP_ACT_LOG` and complain mode), then enforce the rules later. They also tune Falco rules over time: a tool that raises a hundred false alarms each day will be ignored.

## Why this way

**Why use both seccomp and AppArmor?** They check different things. seccomp checks which kernel feature a process requests; AppArmor checks the file path or capability. A process may need `openat`, but AppArmor can still block it from `/etc`.

**Why doesn't Falco block events?** Falco reads a copy of each event in user space after the kernel acts. Blocking would put a user-space program in the path of every syscall on the node. seccomp, AppArmor and admission block known risks; Falco reports unexpected activity.

**Why does the first matching audit rule win?** It makes the policy easy to read: check rules from the top, and use the first match. Put specific rules first and a catch-all rule last.

**Why log Secret access at Metadata instead of None?** You need to know who read each Secret and when, but you do not want its value copied into a log file that more people can read.

## Task 1: Turn on audit logging

**Time budget:** 10 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.6.1
```

**Result**

```text
== setup task 4.6.1
secret/token created
0
```

> Turn on audit logging in the API server:
>
> 1. The policy lives at `/etc/kubernetes/audit/policy.yaml`. It logs Secrets in every namespace at `Metadata`, everything in namespace `audit-me` at `RequestResponse`, and nothing else. Skip the `RequestReceived` stage.
> 2. The log goes to `/var/log/kubernetes/audit/audit.log`, kept 30 days, at most 10 old files of at most 100 MB each.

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
    resources: [secrets]
- level: RequestResponse
  namespaces: [audit-me]
- level: None
```

Rule order matters because the first match wins. Put the Secrets rule first, so a Secret in `audit-me` is logged at `Metadata` rather than `RequestResponse`, which would include its contents.

Back up the API server manifest, then add the four flags and two volumes:

```yaml
    - --audit-policy-file=/etc/kubernetes/audit/policy.yaml
    - --audit-log-path=/var/log/kubernetes/audit/audit.log
    - --audit-log-maxage=30
    - --audit-log-maxbackup=10
    - --audit-log-maxsize=100
...
    volumeMounts:
    - mountPath: /etc/kubernetes/audit
      name: audit-policy
      readOnly: true
    - mountPath: /var/log/kubernetes/audit
      name: audit-log
      readOnly: false
...
  volumes:
  - hostPath:
      path: /etc/kubernetes/audit
      type: DirectoryOrCreate
    name: audit-policy
  - hostPath:
      path: /var/log/kubernetes/audit
      type: DirectoryOrCreate
    name: audit-log
```

After the API server starts again, make a request and read the newest log entry:

**Command**

```bash
k -n audit-me get secret token
```

**Result**

```text
NAME    TYPE     DATA   AGE
token   Opaque   1      47s
```

**Command**

```bash
tail -1 /var/log/kubernetes/audit/audit.log | python3 -m json.tool | head -20
```

**Result**

```text
{
    "kind": "Event",
    "apiVersion": "audit.k8s.io/v1",
    "level": "Metadata",
    "auditID": "628cd862-0cb0-45ad-b3fc-70fd076e7d21",
    "stage": "ResponseComplete",
    "requestURI": "/api/v1/namespaces/audit-me/secrets/token",
    "verb": "get",
    "user": {
        "username": "kubernetes-admin",
        "groups": [
            "kubeadm:cluster-admins",
            "system:authenticated"
        ],
        "extra": {
            "authentication.kubernetes.io/credential-id": [
                "X509SHA256=97f9c84ba597c45dc5d5a74c174c4500e4168c67d3cb664da3bcf1e17c6ba026"
            ]
        }
    },
```

</details>

**Command**

```bash
./lab.sh task check 4.6.1
```

**Result**

```text
== check task 4.6.1
  PASS  --audit-policy-file is /etc/kubernetes/audit/policy.yaml
  PASS  --audit-log-path is /var/log/kubernetes/audit/audit.log
  PASS  --audit-log-maxage=30, maxbackup=10, maxsize=100
  PASS  a get on a Secret appears at level Metadata
  PASS  no Secret appears with its body
  PASS  a configmap create in audit-me appears at RequestResponse
  PASS  a configmap create in default does not appear
== task 4.6.1: 7 passed, 0 failed
```

The check makes three requests of its own and looks for each one in the log.

## Task 2: Catch a shell with Falco

**Time budget:** 8 minutes. **Host:** `practice-worker`.

**Command**

```bash
./lab.sh task setup 4.6.2
```

**Result**

```text
== setup task 4.6.2
pod/target created
pod/target condition met
active
```

> Write a Falco rule named `Shell in container (cks)` in `/etc/falco/rules.d/cks-shell.yaml`. It fires with priority `WARNING` whenever `sh`, `bash`, `ash` or `dash` starts in a container. Its output contains the namespace as `ns=<namespace>`, the pod as `pod=<pod>`, the user and the command line. Then open a shell in pod `target` in namespace `falco-test` and find the alert.

<details>
<summary>Solution</summary>

```yaml
- rule: Shell in container (cks)
  desc: A shell runs inside a container
  condition: spawned_process and container and proc.name in (sh, bash, ash, dash)
  output: "shell in container (time=%evt.time user=%user.name ns=%k8s.ns.name pod=%k8s.pod.name container=%container.name cmd=%proc.cmdline)"
  priority: WARNING
```

Save the file, and Falco reloads by itself. Check the reload in the journal, then fire the rule from `practice-control-plane`:

**Command**

```bash
journalctl -u falco-modern-bpf -n 20 | grep cks-shell        # "schema validation: ok"
```

**Result**

```text
Nov 15 15:17:26 practice-worker falco[35575]:    /etc/falco/rules.d/cks-shell.yaml | schema validation: ok
```

**Command**

```bash
k -n falco-test exec target -- sh -c 'echo hello'             # on practice-control-plane
```

**Result**

```text
hello
```

**Command**

```bash
journalctl -u falco-modern-bpf --since -1min | grep 'ns=falco-test'
```

**Result**

```text
Nov 15 15:17:33 practice-worker falco[35575]: 15:17:33.289362971: Warning shell in container (time=15:17:33.289362971 user=root ns=falco-test pod=target container=target cmd=sh -c echo hello) container_id=0d062466cf6a container_name=target container_image_repository=docker.io/library/nginx container_image_tag=1.27-alpine k8s_pod_name=target k8s_ns_name=falco-test
```

Falco's documentation, which the exam allows, lists every field under "Supported Fields". When a task asks for a format such as `%evt.time,%user.name,%proc.name`, copy it into `output` exactly, because the check compares the text.

</details>

**Command**

```bash
./lab.sh task check 4.6.2
```

**Result**

```text
== check task 4.6.2
  PASS  a rule named 'Shell in container (cks)' exists in /etc/falco/rules.d/
  PASS  falco accepts every rules file
  PASS  a shell in falco-test/target produces the alert with namespace, pod and command
== task 4.6.2: 3 passed, 0 failed
```

## Task 3: Make a container immutable

**Time budget:** 6 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.6.3
```

**Result**

```text
== setup task 4.6.3
deployment.apps/web created
service/web exposed
Waiting for deployment "web" rollout to finish: 0 of 1 updated replicas are available...
deployment "web" successfully rolled out
```

> Deployment `web` in namespace `immutable` runs nginx. Make its container's root file system read-only. nginx must keep serving.

<details>
<summary>Solution</summary>

Run `k -n immutable edit deploy web`, and add the setting and three writable folders to the pod template:

```yaml
      containers:
      - name: nginx
        securityContext:
          readOnlyRootFilesystem: true
        volumeMounts:
        - {name: cache, mountPath: /var/cache/nginx}
        - {name: run, mountPath: /run}
        - {name: tmp, mountPath: /tmp}
      volumes:
      - {name: cache, emptyDir: {}}
      - {name: run, emptyDir: {}}
      - {name: tmp, emptyDir: {}}
```

Without the volumes, nginx exits at start, and in the test run the pod went into `CrashLoopBackOff` with the log line `mkdir() "/var/cache/nginx/client_temp" failed (30: Read-only file system)`. Prove both sides, the refused write and the page that still serves:

**Command**

```bash
k -n immutable exec deploy/web -- touch /cks-was-here    # Read-only file system
```

**Result**

```text
touch: /cks-was-here: Read-only file system
command terminated with exit code 1
```

**Command**

```bash
k -n immutable run t --rm -i --restart=Never --image=busybox:1.36 -- wget -qO- http://web | head -4
```

**Result**

```text
All commands and output from this session will be recorded in container logs, including credentials and sensitive information passed through the command prompt.
If you don't see a command prompt, try pressing enter.
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

</details>

**Command**

```bash
./lab.sh task check 4.6.3
```

**Result**

```text
== check task 4.6.3
  PASS  container web has readOnlyRootFilesystem: true
  PASS  the Deployment's pod is Ready
  PASS  writing to / fails inside the pod
  PASS  nginx still serves on the Service
== task 4.6.3: 4 passed, 0 failed
```

## Task 4: A seccomp profile

**Time budget:** 6 minutes. **Hosts:** `practice-worker`, then `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.6.4
```

**Result**

```text
== setup task 4.6.4
-rw-r--r-- 1 root root 149 Nov 15 15:17 /root/cks/no-chmod.json
```

> The seccomp profile `/root/cks/no-chmod.json` on `practice-worker` blocks the `chmod` family of syscalls. Install it where the kubelet finds it, as `profiles/no-chmod.json`. Then create pod `locked` in namespace `seccomp` on `practice-worker` with image `busybox:1.36` and command `sleep 1d`, using that profile.

<details>
<summary>Solution</summary>

Copy the profile into the kubelet's seccomp folder on `practice-worker`, the node that will run the pod:

**Command**

```bash
mkdir -p /var/lib/kubelet/seccomp/profiles
```

**Result**

```text
No output.
```

**Command**

```bash
cp /root/cks/no-chmod.json /var/lib/kubelet/seccomp/profiles/
```

**Result**

```text
No output.
```

Then create the pod from `practice-control-plane`, pinned to `practice-worker`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: locked
  namespace: seccomp
spec:
  nodeName: practice-worker
  securityContext:
    seccompProfile:
      type: Localhost
      localhostProfile: profiles/no-chmod.json
  containers:
  - name: c
    image: busybox:1.36
    command: [sleep, 1d]
```

**Command**

```bash
k -n seccomp exec locked -- sh -c 'touch /tmp/f && chmod 600 /tmp/f'
```

**Result**

```text
chmod: /tmp/f: Operation not permitted
command terminated with exit code 1
```

In the test run, that printed `chmod: /tmp/f: Operation not permitted`, while writing the file worked. The path in `localhostProfile` is relative to `/var/lib/kubelet/seccomp/`, and with a wrong path the pod hangs in `CreateContainerError`, where the test run's message named the full path it tried: `cannot load seccomp profile "/var/lib/kubelet/seccomp/profiles/missing.json": open ...: no such file or directory`.

</details>

**Command**

```bash
./lab.sh task check 4.6.4
```

**Result**

```text
== check task 4.6.4
  PASS  the kubelet finds the profile at /var/lib/kubelet/seccomp/profiles/no-chmod.json
  PASS  pod locked in seccomp uses the Localhost profile profiles/no-chmod.json
  PASS  pod locked runs on practice-worker
  PASS  chmod fails inside pod locked
  PASS  other writes still work inside pod locked
== task 4.6.4: 5 passed, 0 failed
```

## Task 5: AppArmor, on a VM

The AppArmor tasks need a kernel with AppArmor turned on, which the kernel the kind nodes share lacks. Task 5 sits in [module 4.7](07-kernel-and-host-security.md#task-6-an-apparmor-profile) as its task 6.

## Task 6: Investigate an attack

**Time budget:** 8 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.6.6
```

**Result**

```text
== setup task 4.6.6
serviceaccount/ci-bot created
serviceaccount/docs-bot created
role.rbac.authorization.k8s.io/secret-admin created
rolebinding.rbac.authorization.k8s.io/ci-bot-secrets created
rolebinding.rbac.authorization.k8s.io/docs-bot-secrets created
secret/prod-db created
pod/nightly-cleanup created
Error from server (NotFound): secrets "prod-db" not found
```

The setup needs audit logging, so when task 1 isn't done, it applies task 1's solution first.

> Somebody deleted Secret `prod-db` in namespace `team-x`. Two service accounts there, `ci-bot` and `docs-bot`, may delete Secrets.
>
> 1. Use the audit log to find who deleted it, and from which pod. Write `<username> <pod name>` on one line to `/root/cks/culprit.txt`.
> 2. Remove the RoleBinding that gave that account the right. Leave the other account alone.

<details>
<summary>Solution</summary>

**Command**

```bash
grep '"verb":"delete"' /var/log/kubernetes/audit/audit.log | grep '"name":"prod-db"' | tail -1 | python3 -m json.tool
```

**Result**

```text
{
    "kind": "Event",
    "apiVersion": "audit.k8s.io/v1",
    "level": "Metadata",
    "auditID": "44486772-5b5f-4492-a70a-a0a2feadf0be",
    "stage": "ResponseComplete",
    "requestURI": "/api/v1/namespaces/team-x/secrets/prod-db",
    "verb": "delete",
    "user": {
        "username": "system:serviceaccount:team-x:ci-bot",
...
            "authentication.kubernetes.io/pod-name": [
                "nightly-cleanup"
            ],
...
    "sourceIPs": [
        "192.168.117.3"
    ],
    "userAgent": "curl/8.11.1",
...
```

The pod no longer exists, but its token carried the pod's name, so the log keeps it. The source IP is the node's rather than the pod's, because the request left the pod through the node.

**Command**

```bash
echo "system:serviceaccount:team-x:ci-bot nightly-cleanup" > /root/cks/culprit.txt
```

**Result**

```text
No output.
```

**Command**

```bash
k -n team-x get rolebinding -o wide | grep ci-bot
```

**Result**

```text
ci-bot-secrets     Role/secret-admin   5s                     team-x/ci-bot
```

**Command**

```bash
k -n team-x delete rolebinding ci-bot-secrets
```

**Result**

```text
rolebinding.rbac.authorization.k8s.io "ci-bot-secrets" deleted from team-x namespace
```

**Command**

```bash
k auth can-i delete secrets -n team-x --as=system:serviceaccount:team-x:ci-bot    # no
```

**Result**

```text
no
```

`userAgent: curl/8.11.1` is a clue in a real investigation, because kubectl and controllers identify themselves differently, so a curl call with a service account token points to a person or a script inside a pod.

</details>

**Command**

```bash
./lab.sh task check 4.6.6
```

**Result**

```text
== check task 4.6.6
  PASS  /root/cks/culprit.txt names the ServiceAccount and the pod
  PASS  RoleBinding ci-bot-secrets is gone
  PASS  docs-bot keeps its RoleBinding
  PASS  ci-bot may no longer delete Secrets in team-x
== task 4.6.6: 4 passed, 0 failed
```

## Task 7: A Falco rule with a list and a macro

**Time budget:** 8 minutes. **Host:** `practice-worker`.

**Command**

```bash
./lab.sh task setup 4.6.7
```

**Result**

```text
== setup task 4.6.7
active
```

> Create `/etc/falco/rules.d/cks-pkg.yaml` on `practice-worker` with:
>
> 1. A list `cks_pkg_mgrs` with `apk`, `apt`, `apt-get`, `dpkg` and `pip`.
> 2. A macro `cks_in_pod` that is true for processes in a container that belongs to a Kubernetes pod.
> 3. A rule `Package manager in pod` with priority `ERROR` that fires when a process from the list starts in a pod. Its output is exactly `package manager in pod (ns=%k8s.ns.name pod=%k8s.pod.name proc=%proc.name)`.

<details>
<summary>Solution</summary>

```yaml
- list: cks_pkg_mgrs
  items: [apk, apt, apt-get, dpkg, pip]

- macro: cks_in_pod
  condition: (container and k8s.ns.name exists)

- rule: Package manager in pod
  desc: A package manager runs inside a Kubernetes pod
  condition: spawned_process and cks_in_pod and proc.name in (cks_pkg_mgrs)
  output: "package manager in pod (ns=%k8s.ns.name pod=%k8s.pod.name proc=%proc.name)"
  priority: ERROR
```

Falco reloads by itself, so check the reload in the journal and then fire the rule from `practice-control-plane`:

**Command**

```bash
journalctl -u falco-modern-bpf -n 20 | grep cks-pkg         # "schema validation: ok"
```

**Result**

```text
Nov 15 15:18:21 practice-worker falco[35575]:    /etc/falco/rules.d/cks-pkg.yaml | schema validation: ok
```

**Command**

```bash
k -n falco-test exec target -- apk --version                # on practice-control-plane
```

**Result**

```text
apk-tools 2.14.6, compiled for aarch64.
```

**Command**

```bash
journalctl -u falco-modern-bpf --since -1min | grep 'package manager'
```

**Result**

```text
Nov 15 15:17:59 practice-worker falco[35575]: 15:17:59.158277787: Warning shell in container (time=15:17:59.158277787 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c bash -c 'journalctl -u falco-modern-bpf --since '\"'\"'2026-11-15 15:17:57'\"'\"' --no-pager | grep -qE '\"'\"'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)'\"'\"'') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:17:59 practice-worker falco[35575]: 15:17:59.160025966: Warning shell in container (time=15:17:59.160025966 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c journalctl -u falco-modern-bpf --since '2026-11-15 15:17:57' --no-pager | grep -qE 'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:01 practice-worker falco[35575]: 15:18:01.324540662: Warning shell in container (time=15:18:01.324540662 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c bash -c 'journalctl -u falco-modern-bpf --since '\"'\"'2026-11-15 15:17:59'\"'\"' --no-pager | grep -qE '\"'\"'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)'\"'\"'') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:01 practice-worker falco[35575]: 15:18:01.328347354: Warning shell in container (time=15:18:01.328347354 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c journalctl -u falco-modern-bpf --since '2026-11-15 15:17:59' --no-pager | grep -qE 'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:03 practice-worker falco[35575]: 15:18:03.493870205: Warning shell in container (time=15:18:03.493870205 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c bash -c 'journalctl -u falco-modern-bpf --since '\"'\"'2026-11-15 15:18:01'\"'\"' --no-pager | grep -qE '\"'\"'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)'\"'\"'') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:03 practice-worker falco[35575]: 15:18:03.495776405: Warning shell in container (time=15:18:03.495776405 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c journalctl -u falco-modern-bpf --since '2026-11-15 15:18:01' --no-pager | grep -qE 'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:05 practice-worker falco[35575]: 15:18:05.647359524: Warning shell in container (time=15:18:05.647359524 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c bash -c 'journalctl -u falco-modern-bpf --since '\"'\"'2026-11-15 15:18:03'\"'\"' --no-pager | grep -qE '\"'\"'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)'\"'\"'') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:05 practice-worker falco[35575]: 15:18:05.650652035: Warning shell in container (time=15:18:05.650652035 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c journalctl -u falco-modern-bpf --since '2026-11-15 15:18:03' --no-pager | grep -qE 'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:07 practice-worker falco[35575]: 15:18:07.807076247: Warning shell in container (time=15:18:07.807076247 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c bash -c 'journalctl -u falco-modern-bpf --since '\"'\"'2026-11-15 15:18:05'\"'\"' --no-pager | grep -qE '\"'\"'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)'\"'\"'') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:07 practice-worker falco[35575]: 15:18:07.808903124: Warning shell in container (time=15:18:07.808903124 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c journalctl -u falco-modern-bpf --since '2026-11-15 15:18:05' --no-pager | grep -qE 'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:09 practice-worker falco[35575]: 15:18:09.959029815: Warning shell in container (time=15:18:09.959029815 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c bash -c 'journalctl -u falco-modern-bpf --since '\"'\"'2026-11-15 15:18:07'\"'\"' --no-pager | grep -qE '\"'\"'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)'\"'\"'') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:09 practice-worker falco[35575]: 15:18:09.962051988: Warning shell in container (time=15:18:09.962051988 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c journalctl -u falco-modern-bpf --since '2026-11-15 15:18:07' --no-pager | grep -qE 'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:12 practice-worker falco[35575]: 15:18:12.140395932: Warning shell in container (time=15:18:12.140395932 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c bash -c 'journalctl -u falco-modern-bpf --since '\"'\"'2026-11-15 15:18:09'\"'\"' --no-pager | grep -qE '\"'\"'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)'\"'\"'') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:12 practice-worker falco[35575]: 15:18:12.143786722: Warning shell in container (time=15:18:12.143786722 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c journalctl -u falco-modern-bpf --since '2026-11-15 15:18:09' --no-pager | grep -qE 'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:14 practice-worker falco[35575]: 15:18:14.321263533: Warning shell in container (time=15:18:14.321263533 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c bash -c 'journalctl -u falco-modern-bpf --since '\"'\"'2026-11-15 15:18:12'\"'\"' --no-pager | grep -qE '\"'\"'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)'\"'\"'') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:14 practice-worker falco[35575]: 15:18:14.323704702: Warning shell in container (time=15:18:14.323704702 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c journalctl -u falco-modern-bpf --since '2026-11-15 15:18:12' --no-pager | grep -qE 'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:16 practice-worker falco[35575]: 15:18:16.498213500: Warning shell in container (time=15:18:16.498213500 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c bash -c 'journalctl -u falco-modern-bpf --since '\"'\"'2026-11-15 15:18:14'\"'\"' --no-pager | grep -qE '\"'\"'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)'\"'\"'') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:16 practice-worker falco[35575]: 15:18:16.501958783: Warning shell in container (time=15:18:16.501958783 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c journalctl -u falco-modern-bpf --since '2026-11-15 15:18:14' --no-pager | grep -qE 'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:18 practice-worker falco[35575]: 15:18:18.690149265: Warning shell in container (time=15:18:18.690149265 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c bash -c 'journalctl -u falco-modern-bpf --since '\"'\"'2026-11-15 15:18:16'\"'\"' --no-pager | grep -qE '\"'\"'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)'\"'\"'') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:18 practice-worker falco[35575]: 15:18:18.691812706: Warning shell in container (time=15:18:18.691812706 user=root ns=<NA> pod=<NA> container=<NA> cmd=bash -c journalctl -u falco-modern-bpf --since '2026-11-15 15:18:16' --no-pager | grep -qE 'Error package manager in pod \\(ns=falco-test pod=target proc=apk\\)') container_id=container/01 container_name=<NA> container_image_repository=<NA> container_image_tag=<NA> k8s_pod_name=<NA> k8s_ns_name=<NA>
Nov 15 15:18:23 practice-worker falco[35575]: 15:18:23.930796842: Error package manager in pod (ns=falco-test pod=target proc=apk) container_id=0d062466cf6a container_name=target container_image_repository=docker.io/library/nginx container_image_tag=1.27-alpine k8s_pod_name=target k8s_ns_name=falco-test
```

In the alert, everything after the closing bracket is the part Falco 0.45 appends by itself. `falco -V <file>` validates a rules file without starting a second Falco.

</details>

**Command**

```bash
./lab.sh task check 4.6.7
```

**Result**

```text
== check task 4.6.7
  PASS  /etc/falco/rules.d/cks-pkg.yaml defines the list cks_pkg_mgrs with apk, apt, apt-get, dpkg and pip
  PASS  /etc/falco/rules.d/cks-pkg.yaml defines the macro cks_in_pod, and the rule uses the macro and the list
  PASS  falco accepts the rules
  PASS  apk in falco-test/target raises an Error alert with ns, pod and process
== task 4.6.7: 4 passed, 0 failed
```

## Task 8: Change what a default Falco rule does

**Time budget:** 6 minutes. **Host:** `practice-worker`.

**Command**

```bash
./lab.sh task setup 4.6.8
```

**Result**

```text
== setup task 4.6.8
  /etc/falco/falco_rules.yaml matches the package
```

> On `practice-worker`, without editing `/etc/falco/falco_rules.yaml`:
>
> 1. Raise the priority of the rule `Read sensitive file untrusted` to `CRITICAL`.
> 2. Turn off the rule `Terminal shell in container`.

<details>
<summary>Solution</summary>

Write the overrides from the theory into `/etc/falco/rules.d/cks-override.yaml`, one for each default rule:

```yaml
- rule: Read sensitive file untrusted
  priority: CRITICAL
  override:
    priority: replace

- rule: Terminal shell in container
  enabled: false
  override:
    enabled: replace
```

Test from `practice-control-plane`. A shell "with a terminal" needs `-t`, which is what the second command adds:

**Command**

```bash
k -n falco-test exec target -- cat /etc/shadow > /dev/null
```

**Result**

```text
No output.
```

**Command**

```bash
k -n falco-test exec -it target -- sh -c 'echo hi'
```

**Result**

```text
hi
```

The transcript ran the second command inside `script`, which gives `kubectl exec -t` the terminal it needs outside an interactive shell.

On `practice-worker`, `journalctl -u falco-modern-bpf --since -1min` showed this line in the test run, and no line about a terminal shell:

```
Critical Sensitive file opened for reading by non-trusted program | file=/etc/shadow ... command=cat /etc/shadow ...
```

The rule's name and its output text differ, so find a rule by name with `grep -n 'rule: Read sensitive file untrusted' /etc/falco/falco_rules.yaml`, and an alert by its text.

</details>

**Command**

```bash
./lab.sh task check 4.6.8
```

**Result**

```text
== check task 4.6.8
  PASS  /etc/falco/falco_rules.yaml is unchanged
  PASS  reading /etc/shadow in falco-test/target raises a Critical alert
  PASS  a shell with a terminal in falco-test/target raises no alert
== task 4.6.8: 3 passed, 0 failed
```

## Task 9: Which pod hunts for keys?

**Time budget:** 6 minutes. **Hosts:** `practice-worker`, then `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.6.9
```

**Result**

```text
== setup task 4.6.9
deployment.apps/cart created
deployment.apps/inventory created
deployment.apps/reports created
```

> One of the three Deployments in namespace `shop-runtime` searches the file system for private keys, and a default Falco rule catches it. Write two lines to `/root/cks/falco-finding.txt` on `practice-control-plane`: the name of the Falco rule, then `<namespace>/<deployment>`. Then delete that Deployment.

<details>
<summary>Solution</summary>

On `practice-worker`, filter the alerts by namespace, because Falco adds the namespace to every line:

**Command**

```bash
journalctl -u falco-modern-bpf --since -5min | grep 'k8s_ns_name=shop-runtime' | tail -1
```

**Result**

```text
Nov 15 20:24:18 practice-worker falco[35575]: 16:19:29.686354270: Warning Grep private keys or passwords activities found | evt_type=execve user=root user_uid=0 user_loginuid=-1 process=find proc_exepath=/bin/find parent=sh command=find / -name id_rsa terminal=0 exe_flags=EXE_WRITABLE|EXE_LOWER_LAYER container_id=937f47cf6f85 container_name=busybox container_image_repository=docker.io/library/busybox container_image_tag=1.36 k8s_pod_name=inventory-fcc7f8846-852zt k8s_ns_name=shop-runtime
```

In the test run, the line began `Warning Grep private keys or passwords activities found | ... process=find ... command=find / -name id_rsa` and ended with `k8s_pod_name=inventory-fcc7f88...`. The alert shows the rule's output text rather than its name, so find the name from the text:

**Command**

```bash
grep -B20 'Grep private keys or passwords activities found' /etc/falco/falco_rules.yaml | grep 'rule:' | tail -1
```

**Result**

```text
- rule: Search Private Keys or Passwords
```

That prints `- rule: Search Private Keys or Passwords`. On `practice-control-plane`, the pod's `app` label names its Deployment, which is what you delete:

**Command**

```bash
k -n shop-runtime get pod <pod> --show-labels
```

**Result**

```text
NAME                        READY   STATUS    RESTARTS   AGE   LABELS
inventory-fcc7f8846-852zt   1/1     Running   0          41s   app=inventory,pod-template-hash=fcc7f8846
```

**Command**

```bash
printf 'Search Private Keys or Passwords\nshop-runtime/inventory\n' > /root/cks/falco-finding.txt
```

**Result**

```text
No output.
```

**Command**

```bash
k -n shop-runtime delete deploy inventory
```

**Result**

```text
deployment.apps "inventory" deleted from shop-runtime namespace
```

The transcript ran the first command with the name of the inventory pod from the alert in place of `<pod>`.

</details>

**Command**

```bash
./lab.sh task check 4.6.9
```

**Result**

```text
== check task 4.6.9
  PASS  /root/cks/falco-finding.txt holds the rule name and shop-runtime/inventory
  PASS  Deployment inventory is gone
  PASS  Deployments cart and reports still run
== task 4.6.9: 3 passed, 0 failed
```

## Task 10: Read the audit log like a detective

**Time budget:** 8 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.6.10
```

**Result**

```text
== setup task 4.6.10
role.rbac.authorization.k8s.io/secret-admin created
rolebinding.rbac.authorization.k8s.io/alice-secrets created
rolebinding.rbac.authorization.k8s.io/bob-secrets created
rolebinding.rbac.authorization.k8s.io/carol-secrets created
secret/salaries created
secret/old-salaries created
secret/bonus created
  somebody has been busy in namespace hr
```

The setup needs audit logging, so when task 1 isn't done, it applies task 1's solution first. Then three users, `alice`, `bob` and `carol`, work in namespace `hr` with client certificates.

> Use the audit log `/var/log/kubernetes/audit/audit.log` to answer three questions. Write one answer per line to `/root/cks/audit-answers.txt`:
>
> 1. Which user read Secret `salaries` in `hr`?
> 2. Which user deleted Secret `old-salaries` in `hr`?
> 3. How many times did `carol` list the Secrets in `hr`?
>
> Then take away the right to delete Secrets in `hr` from the user who deleted one. Leave the other two alone.

<details>
<summary>Solution</summary>

Search the log once for each question, and count only the `ResponseComplete` stage, because each request also produces other stages:

**Command**

```bash
L=/var/log/kubernetes/audit/audit.log
```

**Result**

```text
No output.
```

**Command**

```bash
grep '"name":"salaries"' $L | grep '"verb":"get"' | grep ResponseComplete | python3 -m json.tool | grep username
```

**Result**

```text
        "username": "alice",
```

**Command**

```bash
grep '"name":"old-salaries"' $L | grep '"verb":"delete"' | grep ResponseComplete | grep -o '"username":"[^"]*"'
```

**Result**

```text
"username":"bob"
```

**Command**

```bash
grep '"verb":"list"' $L | grep '"resource":"secrets","namespace":"hr"' | grep '"username":"carol"' | grep -c ResponseComplete
```

**Result**

```text
2
```

In the test run, the answers were `alice`, `bob` and `2`. Task 1's policy logs Secrets at `Metadata`, so each line names the user and the object but holds no Secret data.

**Command**

```bash
printf 'alice\nbob\n2\n' > /root/cks/audit-answers.txt
```

**Result**

```text
No output.
```

**Command**

```bash
k -n hr get rolebinding -o wide | grep bob
```

**Result**

```text
bob-secrets     Role/secret-admin   1s    bob              
```

**Command**

```bash
k -n hr delete rolebinding bob-secrets
```

**Result**

```text
rolebinding.rbac.authorization.k8s.io "bob-secrets" deleted from hr namespace
```

`grep` on a JSON line depends on the order of its fields, so test each pattern against one line first, and fall back to `python3` when a pattern finds nothing.

</details>

**Command**

```bash
./lab.sh task check 4.6.10
```

**Result**

```text
== check task 4.6.10
  PASS  line 1 of /root/cks/audit-answers.txt: alice read salaries
  PASS  line 2: bob deleted old-salaries
  PASS  line 3: carol listed the Secrets 2 times
  PASS  bob may no longer delete Secrets in hr, alice and carol keep their rights
== task 4.6.10: 4 passed, 0 failed
```

## Task 11: An audit policy per user and per resource

**Time budget:** 8 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.6.11
```

**Result**

```text
== setup task 4.6.11
rolebinding.rbac.authorization.k8s.io/alice-edit created
secret/s1 created
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages: [RequestReceived]
rules:
- level: Metadata
  resources:
  - group: ""
    resources: [secrets]
- level: RequestResponse
  namespaces: [audit-me]
- level: None
```

> Replace the audit policy `/etc/kubernetes/audit/policy.yaml`, keeping the API server's audit flags:
>
> 1. Log nothing from the user `system:kube-proxy`, and nothing about `events`.
> 2. Log Secrets and ConfigMaps at `Metadata`, for everybody.
> 3. Log everything else the user `alice` does at `RequestResponse`.
> 4. Log pod creations and deletions at `Request`.
> 5. Log nothing else. Skip the `RequestReceived` stage.

<details>
<summary>Solution</summary>

The order of the task is the order of the rules, because the first match wins:

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages: [RequestReceived]
rules:
- level: None
  users: ["system:kube-proxy"]
- level: None
  resources:
  - group: ""
    resources: [events]
- level: Metadata
  resources:
  - group: ""
    resources: [secrets, configmaps]
- level: RequestResponse
  users: [alice]
- level: Request
  verbs: [create, delete]
  resources:
  - group: ""
    resources: [pods]
- level: None
```

The API server reads the policy only at start, and the manifest doesn't change, so restart it by moving the manifest out and back, as in [module 4.4, task 5](04-hardening-workloads.md#task-5-rotate-the-encryption-key). In the test run, that took 42 seconds. Then make some traffic and read the newest lines:

**Command**

```bash
k -n audit-11 run p1 --image=busybox:1.36 -- sleep 1
```

**Result**

```text
pod/p1 created
```

**Command**

```bash
tail -3 /var/log/kubernetes/audit/audit.log | grep -o '"level":"[A-Za-z]*","auditID[^,]*,"stage":"[A-Za-z]*","requestURI":"[^"]*","verb":"[a-z]*"'
```

**Result**

```text
"level":"Metadata","auditID":"67d8da68-59fe-4e59-8bae-a7246e98ad01","stage":"ResponseStarted","requestURI":"/api/v1/namespaces/seccomp/configmaps?allowWatchBookmarks=true\u0026fieldSelector=metadata.name%3Dkube-root-ca.crt\u0026resourceVersion=1511\u0026resourceVersionMatch=NotOlderThan\u0026sendInitialEvents=true\u0026timeout=56m10s\u0026timeoutSeconds=3370\u0026watch=true","verb":"watch"
"level":"Metadata","auditID":"2fc51c1a-eaee-4119-95ba-0e8a2235e3c3","stage":"ResponseStarted","requestURI":"/api/v1/configmaps?allowWatchBookmarks=true\u0026labelSelector=OWNER%21%3DTILLER\u0026resourceVersion=1637\u0026resourceVersionMatch=NotOlderThan\u0026sendInitialEvents=true\u0026timeout=5m48s\u0026timeoutSeconds=348\u0026watch=true","verb":"watch"
"level":"Request","auditID":"e7e96e72-907f-4cb5-a7a3-3b6481421657","stage":"ResponseComplete","requestURI":"/api/v1/namespaces/audit-11/pods?fieldManager=kubectl-run","verb":"create"
```

</details>

**Command**

```bash
./lab.sh task check 4.6.11
```

**Result**

```text
== check task 4.6.11
  PASS  alice's get on a Secret appears at Metadata
  PASS  alice's Deployment create appears at RequestResponse
  PASS  an admin's pod create appears at Request
  PASS  an admin's pod get does not appear
  PASS  a ConfigMap create appears at Metadata
  PASS  events appear nowhere in the log since the change
== task 4.6.11: 6 passed, 0 failed
```

The check makes requests as `alice` and as the admin, then looks for each one, and in the test run it failed three of six items before the solution.

## Task 12: AppArmor for a Deployment, on a VM

This task sits in [module 4.7](07-kernel-and-host-security.md#task-7-apparmor-for-a-deployment) as its task 7, for the same reason as task 5.

## Task 13: Pods that are not immutable

**Time budget:** 5 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.6.13
```

**Result**

```text
== setup task 4.6.13
pod/frozen created
pod/frozen-too created
pod/writable created
pod/half-frozen created
pod/frozen-but-privileged created
  frozen
  frozen-but-privileged
  frozen-too
  half-frozen
  writable
```

> Namespace `immutable-check` runs five pods. Delete every pod in which some container may write to its root file system, or runs privileged. Leave the others running.

<details>
<summary>Solution</summary>

Print each container's two settings, one line per pod, so the pods that fail the test stand out:

**Command**

```bash
k -n immutable-check get pods -o jsonpath='{range .items[*]}{.metadata.name}{": ro="}{.spec.containers[*].securityContext.readOnlyRootFilesystem}{" priv="}{.spec.containers[*].securityContext.privileged}{"\n"}{end}'
```

**Result**

```text
frozen: ro=true priv=
frozen-but-privileged: ro=true priv=true
frozen-too: ro=true priv=
half-frozen: ro=true priv=
writable: ro= priv=
```

A pod is immutable only when every container says `ro=true` and none says `priv=true`. In the test run, three pods failed that test: `writable` (no setting), `half-frozen` (one of its two containers has no setting) and `frozen-but-privileged`, whose read-only root protects nothing, because a privileged container remounts any file system it likes.

**Command**

```bash
k -n immutable-check delete pod writable half-frozen frozen-but-privileged
```

**Result**

```text
pod "writable" deleted from immutable-check namespace
pod "half-frozen" deleted from immutable-check namespace
pod "frozen-but-privileged" deleted from immutable-check namespace
```

</details>

**Command**

```bash
./lab.sh task check 4.6.13
```

**Result**

```text
== check task 4.6.13
  PASS  writable, half-frozen and frozen-but-privileged are gone
  PASS  frozen and frozen-too still run
== task 4.6.13: 2 passed, 0 failed
```

## Clean up

Tasks 1, 10 and 11 changed the API server, and tasks 2, 4, 7 and 8 left files on `practice-worker`, so `./lab.sh practice reset` removes all of it, including the Falco rules.
