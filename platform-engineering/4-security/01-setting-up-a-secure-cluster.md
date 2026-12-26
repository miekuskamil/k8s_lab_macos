# Module 4.1: Setting up a secure cluster

> New to a term here, like CIS benchmark or ipBlock? The [glossary](../glossary.md#the-practice-cluster-and-the-security-modules) explains every term the security modules use.

**Before this module:** the practice cluster from `./lab.sh practice up`, as [the practice cluster in depth](../practice-cluster.md) explains. This module starts from the basics of NetworkPolicy and TLS.

A new kubeadm cluster lets every pod reach every other pod. It also exposes profiling data about its processes and runs binaries placed on its nodes. This module closes those openings before workloads arrive, so a problem in one application is less likely to spread. It has 10 tasks here and 3 Cilium tasks in module 4.7. Allow about 2 hours, including the explanations.

## The module in one table

The module covers five topics, and each task answers one concrete question about them:

| Question | Tool | Task |
|---|---|---|
| Which pods may talk to which? | NetworkPolicy | 1, 6, 7, 8 |
| Which pods may talk to which, on a Cilium cluster, down to the HTTP path? | CiliumNetworkPolicy | module 4.7, tasks 1 to 3 |
| May a pod reach the cloud's metadata service? | NetworkPolicy with `ipBlock` | 2 |
| Do the control plane flags follow the industry baseline? | kube-bench | 3 |
| Do the control plane and the kubelet speak only modern TLS? | `--tls-min-version`, `--tls-cipher-suites` | 12, 13 |
| Do the kubelet's own endpoints refuse strangers? | the kubelet config file | 13 |
| Does the Ingress serve real TLS? | Ingress with a `tls` section | 4 |
| Are the binaries on the node the ones Kubernetes released? | `sha512sum` | 5 |

Each section starts with a problem a default leaves open, explains how a control works, then shows what it stops and what to watch for in the exam.

## Concept: a flat network and the allow list that closes it

By default, a pod can reach any other pod in the cluster, on any port and across namespaces and nodes. Kubernetes allows this so that applications do not need to know which node another pod uses. It makes networking simple, but it also means there is no barrier between teams.

This is a **flat network**: every pod can reach every other pod. Imagine an office where every badge opens every door. A stolen badge could open the server room, finance office and CEO's office. In a cluster, one compromised pod could reach the database, API server, node services and other teams' workloads. When an attacker moves from one system to another, this is called **lateral movement**.

A **NetworkPolicy** narrows this access with an allow list. It selects pods by label, then lists which other pods may connect to them (**ingress**) and which destinations they may connect to (**egress**). Three rules explain how these policies work:

1. A pod that no policy selects accepts everything. Kubernetes isolates a pod only once a policy selects it.
2. Once a policy selects a pod for a direction (`Ingress` or `Egress`), that direction allows only what some policy lists.
3. Policies only add. Two policies that select the same pod allow the union of their lists, and no policy ever subtracts.

Together, these rules suggest a two-part approach. A **default-deny** policy selects every pod with `podSelector: {}` and allows no traffic in the directions it names. Smaller policies then allow only the paths each application needs. It is like locking every door first, then giving out only the keys people need.

Egress rules need one extra allowance that is easy to miss: DNS. If a default-deny policy blocks DNS, a pod cannot resolve a name such as `api`, so it fails before trying to connect. The error looks like a name-resolution problem. For this reason, egress policies usually allow UDP and TCP port 53 to CoreDNS in `kube-system`.

**What this stops.** Default deny limits how far a compromised pod can reach. The attacker may have a shell, but cannot reach the database, other namespaces or the cloud metadata service unless a policy allows that traffic.

### How a policy becomes a packet filter

![A NetworkPolicy goes from kubectl to the API server, a CNI agent watches it and writes packet filter rules on every node, and each packet passes Service DNAT before the filter allows or drops it](../../docs/diagrams/chapters/cks-netpol-enforce.svg)

The API server does not inspect each packet. Pod traffic passes between pods through the node's kernel. The API server stores the NetworkPolicy, while each node applies its rules:

1. You apply the policy with `kubectl`.
2. The API server stores it in etcd, and the **CNI plugin**'s agent on each node watches for it. The CNI plugin is the network component that gives each pod its address and connects it to the network.
3. The agent translates the policy into packet filter rules in the node's kernel.
4. A pod sends a packet, for example to a Service address.
5. kube-proxy's DNAT rule rewrites the Service address into a real pod address. DNAT (destination network address translation) means the kernel swaps the packet's destination on the way.
6. The packet filter compares the packet with its rules and allows or drops it.

The CNI plugin implements the filtering on each node. **Calico** runs an agent called Felix on every node. Felix writes iptables rules, or eBPF programs when Calico uses its eBPF data plane. **Cilium** compiles eBPF programs and attaches them to pod network interfaces. Cilium also assigns a number, called a security identity, to each set of pod labels. Its programs can compare these identities instead of long lists of IP addresses. [Module 3.21](../3-istio/21-ebpf-and-cilium.md#concept-what-ebpf-is) explains eBPF.

NetworkPolicy works only if the CNI plugin enforces it. flannel by itself accepts the policy object but does not filter traffic. The API server stores it either way, so `kubectl get netpol` can look correct while all packets still pass. Always test policies with real traffic.

**Exam traps.** Step 5 explains a common mistake. kube-proxy changes a Service address into a pod or node address before Calico checks the packet. So an `ipBlock` for the `kubernetes` Service at `10.96.0.1/32` port 443 does not match the packet Calico sees. That packet goes to the API server's real address on port 6443. In the test, the `10.96.0.1/32` rule timed out, while the control-plane address and port 6443 worked. Run `k get endpointslice -l kubernetes.io/service-name=kubernetes` to find that address; task 6 uses it.

### Four NetworkPolicy details the exam likes

The three rules above cover most tasks. Four more details help with harder questions and can cost points if missed.

The first detail is how selectors are grouped. A `from` or `to` list contains peers, one per list item. If `namespaceSelector` and `podSelector` are in the same item, both must match. If they are separate items, either may match. One dash changes the meaning:

```yaml
  - from:
    - namespaceSelector: {matchLabels: {team: api}}   # one item: pods labelled app=api
      podSelector: {matchLabels: {app: api}}          #   in namespaces labelled team=api
  - from:
    - namespaceSelector: {matchLabels: {team: api}}   # two items: every pod in team=api namespaces,
    - podSelector: {matchLabels: {app: api}}          #   or app=api pods in this namespace
```

A `podSelector` without a `namespaceSelector` matches pods in the policy's namespace only. Task 7 fixes a policy with the dash in the wrong place, a common source of mistakes.

The second detail is **deny-all egress**. A policy with `policyTypes: [Egress]` and no `egress` rules blocks all outgoing traffic, including DNS. The pod then reports name errors instead of connection errors, which can hide the policy problem.

The third detail is the **Service address**. Write rules for the address the packet filter sees: the pod or node address, not the Service address used by the client.

The fourth detail is **port ranges**. `port: 7000` with `endPort: 7100` allows ports 7000 through 7100 in one rule. Ranges need a numeric port; they do not work with a named port. Task 8 uses this form.

## Concept: layer 3 and 4, and layer 7

Network protocols are often described in layers. Three matter here: layer 3 is the IP address, layer 4 is the protocol and port (such as TCP 80), and layer 7 is the application request (such as an HTTP method and path). A standard NetworkPolicy works at layers 3 and 4. It can allow pod A to reach pod B on TCP port 80, but it cannot inspect the request sent over that connection.

This leaves a gap when a service has public and private endpoints on one port. A frontend that needs `GET /public` may also reach `DELETE /admin`, because both use the same TCP port. To allow one and block the other, a component must read and check each HTTP request.

**Cilium** fills the gap with its own resource, the **CiliumNetworkPolicy** (short name `cnp`), and it enforces ordinary NetworkPolicies as well. The exam allows the Cilium docs, and its tasks expect three features that the Kubernetes NetworkPolicy lacks:

| Cilium feature | What it adds | Task |
|---|---|---|
| `toPorts.rules.http` | layer 7 rules: allow `GET /public/.*` and refuse everything else with `403` | 10 |
| `toEntities` | named groups of peers, such as `kube-apiserver`, `world` (everything outside the cluster), `host` or `cluster` | 11 |
| `ingressDeny`, `egressDeny` | rules that subtract. A deny wins over every allow | 11 |

A CiliumNetworkPolicy selects pods with `endpointSelector` instead of `podSelector`. Peers sit in `fromEndpoints` and `toEndpoints`, and a peer in another namespace carries the label `k8s:io.kubernetes.pod.namespace`. Once a policy selects a pod for a direction, that direction becomes an allow list, which is the same rule a NetworkPolicy follows.

Layer 7 filtering needs an extra step. eBPF handles layers 3 and 4 in the kernel, while a proxy is needed to read HTTP. Cilium sends selected traffic through Envoy on the node. Envoy checks each request and returns `403 Forbidden` when no rule matches. At layer 4, the kernel drops blocked packets, so the connection times out instead. The different results show which layer blocked the request.

The practice cluster runs Calico, so the Cilium tasks run on the third practice machine, the [Lima VM](../../README.md#the-vm-for-the-kernel-tasks) `cks-lima`. It holds a one-node kubeadm cluster with Cilium 1.20.4, and `./platform-engineering/practice/cluster/lima.sh shell` opens a root shell there.

**What this stops.** An HTTP rule can stop a compromised frontend from calling admin endpoints on a service it needs to use. An `egressDeny` to `world` can stop a pod from sending stolen data to the internet, even if another team adds an allow rule later.

**Exam traps.** In the test run, a refused HTTP request printed `wget: server returned error: HTTP/1.1 403 Forbidden`. Envoy returned that response; nginx did not see the request. A pod without layer 4 permission instead saw `wget: download timed out`, because the kernel dropped its packets. Cilium deny rules override allows. Standard NetworkPolicies only add permissions and cannot subtract them.

## Concept: the metadata endpoint

Cloud virtual machines often provide an HTTP service at `169.254.169.254`, called the **metadata service**. It returns information about the machine, such as its name and network, and may provide temporary cloud credentials. The address is **link-local**, meaning it is available only on the machine's own network segment. Processes on the machine can reach it without a password.

Pods on the node can reach this address too, because their traffic passes through the node. This makes the metadata service a target for **server-side request forgery (SSRF)**. In an SSRF attack, someone tricks an application into fetching a URL they choose. If it fetches `http://169.254.169.254/...`, it may return the node's cloud credentials. An attacker could then use those credentials outside the cluster.

An egress NetworkPolicy can block this path from pods. It allows `0.0.0.0/0` except `169.254.169.254/32`, so other traffic still works while the metadata address is denied. Cloud providers add their own protections. AWS IMDSv2, for example, requires a session token requested with a PUT. A hop limit controls how many network hops the token response may travel. AWS warns that a hop limit of 1 causes problems for containers, which can be useful when pods should not reach metadata.

Your Mac has no metadata service. In this lab, you apply the policy and test that other traffic still works.

**What this stops.** A pod with an SSRF bug or a stolen shell no longer turns into the node's cloud identity. That is often the difference between one compromised pod and a compromised cloud account.

## Concept: a checklist for the control plane

A new kubeadm cluster works, but hardening it means checking many settings. Someone must decide which of the API server's flags matter for security. Repeating that work from scratch on each cluster takes time and can miss important settings.

The **CIS Kubernetes Benchmark** provides a shared checklist. The Center for Internet Security, a non-profit that publishes hardening guides, lists about 130 settings for the API server, etcd, scheduler, controller manager and kubelet. Each item explains the setting, why it matters, how to check it and how to fix it. Automated items can be checked by a program. Manual items need a person to judge, such as whether access to Secrets is limited.

**kube-bench**, a tool from Aqua Security, runs the checks on a node:

1. It detects the Kubernetes version and picks the matching benchmark version.
2. It loads the checks for the target you name: `master` for the control plane components, `node` for the kubelet, `etcd`, and `policies`.
3. For each check, it runs an audit command on the node, such as `ps -ef | grep kube-apiserver` or `stat -c %a /var/lib/kubelet/config.yaml`.
4. It compares the output with the expected value, for example "the flag `--profiling` is set to `false`".
5. It prints `[PASS]`, `[FAIL]` or `[WARN]` per item, and a remediation for each failure.

On a new practice cluster, test runs reported 37 to 39 passes, 10 to 12 failures and 11 warnings for the master target. Profiling failed for all three components. Profiling exposes `/debug/pprof`, which reports details about process memory and threads. It helps developers debug, but production does not need to expose it to attackers.

**What this stops.** The benchmark helps prevent clusters from drifting into different and weaker settings. It gives security teams one shared checklist to review instead of relying on many separate opinions.

**Exam traps.** kube-bench checks flags on running processes. A flag change takes effect only after the kubelet restarts the static pod, so the solution waits for the API server before running kube-bench again. A file-permission check such as 4.1.9 reads the file on disk and passes as soon as the mode is fixed. A later `kubeadm upgrade` rewrites the manifests and removes manually added flags, as [module 4.2](02-hardening-access-to-the-api.md#task-4-upgrade-the-cluster-with-kubeadm) shows.

## Concept: TLS versions, cipher suites and downgrades

Kubernetes components use TLS to encrypt traffic and prove a server's identity. Older versions, including SSL 3.0, TLS 1.0 and TLS 1.1, and some older algorithms have known weaknesses that attackers can exploit with ready-made tools.

A TLS connection begins with a **handshake**, a short negotiation before data is sent:

1. The client sends a hello that lists the TLS versions and cipher suites it supports. A **cipher suite** is the set of algorithms that encrypts and signs the traffic.
2. The server picks the highest version and the best suite that both sides support.
3. The server sends its certificate, and both sides agree on fresh keys.
4. Everything after that travels encrypted.

This negotiation can allow a **downgrade attack**. An attacker between the client and server may change the hello or block early attempts, making both sides choose an old version or weak cipher suite. The attacker can then attack that weaker connection. TLS 1.3 includes a signal for detecting this tampering, but both sides must also refuse old versions. That is why the CIS benchmark requires a minimum version and strong cipher suites: a server that refuses TLS 1.0 cannot be forced to use it.

Each component spells the setting differently, and the exam checks the exact spelling:

| Component | Where | Minimum version | Cipher suites |
|---|---|---|---|
| API server | flag in its static pod | `--tls-min-version=VersionTLS12` | `--tls-cipher-suites=TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,...` |
| etcd | flag in its static pod | `--tls-min-version=TLS1.3` | `--cipher-suites=...` |
| kubelet | `/var/lib/kubelet/config.yaml` | `tlsMinVersion: VersionTLS13` | `tlsCipherSuites: [...]` |

TLS 1.3 has a fixed, short list of cipher suites, so the configured suite list applies only to TLS 1.2. kubeadm signs its certificates with RSA keys, so choose `ECDHE_RSA` suites. If you configure only `ECDHE_ECDSA` suites, the API server has no suite compatible with its certificate.

Run `openssl s_client` on the node to test the settings. `-tls1_2` and `-tls1_1` force a TLS version, while `-cipher` offers one cipher suite. In the test output, `Cipher is ...` names the selected suite when the connection succeeds. `(NONE)` means the server refused it.

**What this stops.** A minimum TLS version and a strong suite list prevent downgrade attacks and prevent clients from choosing known-weak algorithms. Older, unpatched tools may no longer connect, which is often the intended result.

**Exam traps.** Before the fix, the API server in the test run still accepted `ECDHE-RSA-CHACHA20-POLY1305`, even though the task did not list it. OpenSSL and Go use different names for cipher suites. OpenSSL's `ECDHE-RSA-AES128-GCM-SHA256` becomes `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` in a flag. Restarting the API server and etcd together took 2 minutes 24 seconds in the test run, so wait for them before testing.

## Concept: the kubelet's own API

Each kubelet runs an HTTPS API on port 10250. The API server uses it for `kubectl logs`, `exec` and `port-forward`. The API can list pods on the node or run a command in a container. Anyone who can use it without checks can control every container on that node.

![A caller reaches port 10250, the kubelet authenticates it, asks the API server whether RBAC allows the call, and only then serves pod data. Port 10255 serves pod specs with no checks](../../docs/diagrams/chapters/cks-kubelet-ports.svg)

With the right settings, a request to port 10250 passes four checks:

1. A caller connects to port 10250 over HTTPS.
2. The kubelet authenticates the caller: a client certificate signed by the cluster's certificate authority, or a bearer token that the kubelet checks with the API server.
3. The kubelet asks the API server whether this caller may do this action on this node, and the API server answers with an RBAC decision.
4. Only then does the kubelet hand out logs, run `exec` or list pods.

Three settings in the kubelet config determine whether these checks happen. kubeadm sets them correctly, but a careless edit can remove that protection:

1. `authentication.anonymous.enabled: false` turns away requests without a certificate or token. With it on, step 2 lets strangers through as `system:anonymous`.
2. `authorization.mode: Webhook` makes the kubelet ask the API server in step 3. `AlwaysAllow` skips step 3 and lets any authenticated caller do anything.
3. `readOnlyPort: 0` turns off the old **read-only port** 10255. That port speaks plain HTTP, checks nobody, and hands out pod specs to anybody, and pod specs often carry environment variables with passwords in them.

The kubelet reads the file only at start, so every change needs `systemctl restart kubelet`. Task 13 finds all three settings undone on `practice-worker`. In the test run, before the fix, an anonymous `curl` to `https://127.0.0.1:10250/pods` returned `200` with every pod on the node, and the read-only port answered `200` as well.

**What this stops.** These settings stop a pod on the node network, or a neighbour on the same network, from running commands in every container on the node. Without them, one reachable kubelet hands out a cluster-wide foothold.

**Exam traps.** `kubectl logs` keeps working after the fix, because the API server logs in to the kubelet with its own client certificate, and kubeadm grants that identity the `system:kubelet-api-admin` ClusterRole. In the test run, the kubelet answered again 2 seconds after the restart. Edit the config file rather than the systemd unit, because the file is what kubeadm manages.

## Concept: Ingress with TLS

Traffic from outside the cluster needs a front door that knows which host name and path lead to which Service. An **Ingress** holds those HTTP routing rules, and an Ingress controller, ingress-nginx in this lab, carries them out. Serving that traffic over TLS takes two objects:

1. A Secret of type `kubernetes.io/tls` that holds the certificate and its private key.
2. A `tls` section in the Ingress that names the host and that Secret.

When the Secret is missing or the names don't match, ingress-nginx keeps serving instead of failing. It presents its own "Kubernetes Ingress Controller Fake Certificate" and carries on, so the site looks up while every browser rejects it. The course's [module 3.10](../3-istio/10-edge-tls.md#concept-how-a-client-decides-to-trust-a-certificate) explains why a client refuses such a certificate.

**What this stops.** Real TLS at the edge stops anybody on the path between the user and the cluster from reading or changing the traffic, and the redirect from HTTP stops users from landing on the unencrypted port by accident.

**Exam traps.** A check that looks only at the HTTP status code misses the fake certificate, so look at the certificate's subject instead, which the test run printed as `subject=CN = shop.cks.local`. ingress-nginx redirects plain HTTP to HTTPS with `308` once TLS is set, so a `308` on port 80 is a good sign, not an error.

## Concept: trust the binaries you run

The kubelet, kubectl and kube-proxy are binaries that run with great power on every node. A kubelet from a random mirror, or one that somebody changed on the node after an intrusion, might carry a backdoor, and nothing in Kubernetes checks the binary it runs.

A **checksum** solves that by giving each file a fingerprint. A hash function such as SHA-512 reads every byte of the file and produces a fixed-length value, and changing a single byte changes that value completely. Kubernetes publishes a SHA-512 checksum next to every binary on `dl.k8s.io`, so checking a binary takes three steps:

1. Download the published checksum for the exact version, operating system and CPU architecture.
2. Compute the checksum of the file on the node with `sha512sum`.
3. Compare the two. Any difference means the file isn't the release.

A checksum proves that the file matches what the release page lists, but it says nothing about who wrote the release page. For that, Kubernetes also signs its release artifacts with cosign, the signing tool that [module 4.5](05-supply-chain-security.md#concept-signatures) explains, and a signature ties the file to the Kubernetes release process itself.

**What this stops.** A checksum stops a tampered or corrupted binary from running unnoticed. In task 5, the setup appended three bytes to `kube-proxy`, and `sha512sum -c` reported `FAILED`.

**Exam traps.** The checksum file on `dl.k8s.io` holds only the hash, so add the file name before you run `sha512sum -c`. Pick the right architecture as well, because the practice cluster runs `linux/arm64` and an `amd64` checksum fails for every file.

## The bigger picture: a fresh cluster has wide doors

A kubeadm cluster arrives tuned to work, not to resist an attacker. Every control in this module closes one wide door that the defaults leave open:

1. The network door: every pod reaches every pod. NetworkPolicy closes it, and Cilium narrows it to single HTTP paths.
2. The cloud door: every pod reaches the metadata service. An egress `except` closes it.
3. The configuration door: flags drift from the baseline. kube-bench finds the drift.
4. The wire door: old TLS stays possible. A minimum version and a suite list close it.
5. The node door: the kubelet's API answers strangers. Three config lines close it.
6. The software door: nobody checks the binaries. A checksum closes it.

Real platform teams rarely make these changes by hand on each cluster, because hand edits drift. They bake the controls into the cluster's build instead: a Terraform module or a kubeadm config file with the hardened flags, a default-deny policy in every namespace template, and kube-bench as a scheduled job that alerts when a check flips to `FAIL`. The exam asks you to make each change by hand, because a person who knows the steps writes better automation later.

## Why this way

**Why allow lists and not deny lists?** A deny list names what is bad, and attackers invent new bad things every day, so the list is always one step behind. An allow list names what is needed, which changes rarely and fits on one page. Kubernetes NetworkPolicy has no deny rule at all, so the only way to use it is the safe way.

**Why does the CNI enforce policies, not the API server?** The API server never sees pod traffic, because packets go straight from one pod to another through the node's kernel. The only place that sees every packet is therefore the kernel of each node, and the CNI agent is the component that programs it.

**Why does the policy name the pod address and not the Service address?** kube-proxy translates the Service address before the packet filter looks at the packet. The filter judges the packet as it is at that moment, which is pod to pod.

**Why keep the kubelet API at all?** `kubectl logs`, `exec` and the API server's health checks depend on it, so turning it off breaks the cluster. Locking it down with authentication and webhook authorization keeps those features and closes the door to everyone else.

**Why check checksums when HTTPS already protects the download?** HTTPS protects the trip, not the source. A mirror that serves a backdoored file over perfect HTTPS still serves a backdoored file, and only the checksum compares the file with the official release.

## Task 1: Default-deny and one allowed path

**Time budget:** 7 minutes. **Host:** `practice-control-plane`.

Prepare the task from your Mac, which creates the namespace, the three pods and their Services:

**Command**

```bash
./lab.sh task setup 4.1.1
```

**Result**

```text
== setup task 4.1.1
pod/frontend created
pod/api created
service/api created
pod/db created
service/db created
pod/api condition met
pod/db condition met
pod/frontend condition met
```

> Namespace `team-app` runs three pods: `frontend` (label `app=frontend`), `api` (`app=api`, port 80) and `db` (`app=db`, port 80), each with a Service of the same name.
>
> 1. Create a NetworkPolicy `default-deny` that blocks all ingress and all egress for every pod in `team-app`.
> 2. Allow `frontend` to reach `api` on TCP port 80, and nothing else. `frontend` must still resolve Service names.
> 3. `db` must not reach `api`.

These commands show the pods, their labels and the policies, and they test a connection from one pod to another:

**Command**

```bash
k -n team-app get pods --show-labels
```

**Result**

```text
NAME       READY   STATUS    RESTARTS   AGE   LABELS
api        1/1     Running   0          1s    app=api
db         1/1     Running   0          1s    app=db
frontend   1/1     Running   0          1s    app=frontend
```

**Command**

```bash
k -n kube-system get pods -l k8s-app=kube-dns --show-labels
```

**Result**

```text
NAME                       READY   STATUS    RESTARTS   AGE    LABELS
coredns-559f6c778d-658ss   1/1     Running   0          119s   k8s-app=kube-dns,pod-template-hash=559f6c778d
coredns-559f6c778d-vvm8z   1/1     Running   0          119s   k8s-app=kube-dns,pod-template-hash=559f6c778d
```

**Command**

```bash
k explain networkpolicy.spec.egress.to
```

**Result**

```text
GROUP:      networking.k8s.io
KIND:       NetworkPolicy
VERSION:    v1

FIELD: to <[]NetworkPolicyPeer>


DESCRIPTION:
    to is a list of destinations for outgoing traffic of pods selected for this
    rule. Items in this list are combined using a logical OR operation. If this
    field is empty or missing, this rule matches all destinations (traffic not
    restricted by destination). If this field is present and contains at least
    one item, this rule allows traffic only if the traffic matches at least one
    item in the to list.
    NetworkPolicyPeer describes a peer to allow traffic to/from. Only certain
    combinations of fields are allowed
    
FIELDS:
  ipBlock	<IPBlock>
    ipBlock defines policy on a particular IPBlock. If this field is set then
    neither of the other fields can be.
...
```

**Command**

```bash
k -n team-app exec frontend -- wget -qO- -T 3 http://api
```

**Result**

```text
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
```

<details>
<summary>Solution</summary>

The solution needs three policies: the deny itself, an ingress rule on `api`, and an egress rule on `frontend` that also opens DNS, because a pod that resolves no names reaches nothing.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: team-app
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-api
  namespace: team-app
spec:
  podSelector:
    matchLabels: {app: api}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector:
        matchLabels: {app: frontend}
    ports:
    - {protocol: TCP, port: 80}
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-egress
  namespace: team-app
spec:
  podSelector:
    matchLabels: {app: frontend}
  policyTypes: [Egress]
  egress:
  - to:
    - podSelector:
        matchLabels: {app: api}
    ports:
    - {protocol: TCP, port: 80}
  - to:
    - namespaceSelector:
        matchLabels: {kubernetes.io/metadata.name: kube-system}
      podSelector:
        matchLabels: {k8s-app: kube-dns}
    ports:
    - {protocol: UDP, port: 53}
    - {protocol: TCP, port: 53}
```

Save all three as `np.yaml` with `vim np.yaml` and apply them with `k apply -f np.yaml`.

Two details decide whether the policies work, and both come from the theory:

- The `namespaceSelector` and the `podSelector` of the DNS rule sit in **one** list item, so both must match, which selects CoreDNS pods in `kube-system`. As two separate items, with a dash before each, the rule would allow every pod in `kube-system` or any pod labelled `k8s-app=kube-dns` in `team-app`.
- The port is the pod's port, not the Service's, because Calico checks packets after kube-proxy has translated the Service address into a pod address. Here both happen to be 80.

</details>

Run the check from your Mac, which tests each allowed and refused path with real connections:

**Command**

```bash
./lab.sh task check 4.1.1
```

**Result**

```text
== check task 4.1.1
  PASS  NetworkPolicy default-deny selects every pod, Ingress and Egress
  PASS  frontend reaches api on port 80, by name
  PASS  frontend does not reach db
  PASS  db does not reach api
== task 4.1.1: 4 passed, 0 failed
```

In the test run, the check failed three of four items before the solution and passed all four after it.

## Task 2: Block the node metadata endpoint

**Time budget:** 4 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.1.2
```

**Result**

```text
== setup task 4.1.2
pod/worker created
pod/worker condition met
```

> Pods in namespace `batch` must not reach the node metadata service at `169.254.169.254`. All other egress stays allowed. Create a NetworkPolicy named `deny-metadata`.

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-metadata
  namespace: batch
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except: [169.254.169.254/32]
```

The policy selects every pod for egress, so egress becomes an allow list, and that list holds the whole IPv4 range minus one address. DNS keeps working, because CoreDNS's pod IP sits inside `0.0.0.0/0`.

</details>

**Command**

```bash
./lab.sh task check 4.1.2
```

**Result**

```text
== check task 4.1.2
  PASS  NetworkPolicy deny-metadata exists and selects every pod
  PASS  it allows 0.0.0.0/0 except 169.254.169.254/32
  PASS  the worker still resolves names and reaches the API server
== task 4.1.2: 3 passed, 0 failed
```

In the test run, the worker pod reached the API server's port both before and after the policy. The check reads the policy's structure for the block itself, because your Mac has no metadata service that would refuse the connection.

## Task 3: Fix CIS findings with kube-bench

**Time budget:** 8 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.1.3     # seeds nothing: a fresh kubeadm cluster fails these checks already
```

**Result**

```text
== setup task 4.1.3
  nothing to seed: a fresh kubeadm cluster already fails these checks
```

> Run kube-bench against the control plane node `practice-control-plane` and fix these findings: 1.2.15, 1.3.2 and 1.4.1 (profiling on the API server, controller manager and scheduler), and 4.1.9 (the kubelet's config file permissions). The control plane must keep running.

Start by reading the report, which lists every check of the master target with its result and, for each failure, a remediation:

**Command**

```bash
kube-bench run --targets master | grep -E '^\[FAIL\]|checks (PASS|FAIL|WARN)'
```

**Result**

```text
[FAIL] 1.1.7 Ensure that the etcd pod specification file permissions are set to 600 or more restrictive (Automated)
[FAIL] 1.1.8 Ensure that the etcd pod specification file ownership is set to root:root (Automated)
[FAIL] 1.1.12 Ensure that the etcd data directory ownership is set to etcd:etcd (Automated)
[FAIL] 1.2.5 Ensure that the --kubelet-certificate-authority argument is set as appropriate (Automated)
[FAIL] 1.2.15 Ensure that the --profiling argument is set to false (Automated)
[FAIL] 1.2.16 Ensure that the --audit-log-path argument is set (Automated)
[FAIL] 1.2.17 Ensure that the --audit-log-maxage argument is set to 30 or as appropriate (Automated)
[FAIL] 1.2.18 Ensure that the --audit-log-maxbackup argument is set to 10 or as appropriate (Automated)
[FAIL] 1.2.19 Ensure that the --audit-log-maxsize argument is set to 100 or as appropriate (Automated)
[FAIL] 1.2.30 Ensure that the --service-account-extend-token-expiration parameter is set to false (Automated)
[FAIL] 1.3.2 Ensure that the --profiling argument is set to false (Automated)
[FAIL] 1.4.1 Ensure that the --profiling argument is set to false (Automated)
37 checks PASS
12 checks FAIL
11 checks WARN
37 checks PASS
12 checks FAIL
11 checks WARN
```

**Command**

```bash
kube-bench run --targets master --check 1.2.15     # one check, with its remediation
```

**Result**

```text
[INFO] 1 Control Plane Security Configuration
[INFO] 1.2 API Server
[FAIL] 1.2.15 Ensure that the --profiling argument is set to false (Automated)

== Remediations master ==
1.2.15 Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml
on the control plane node and set the below parameter.
--profiling=false
...
```

**Command**

```bash
kube-bench run --targets node --check 4.1.9
```

**Result**

```text
[INFO] 4 Worker Node Security Configuration
[INFO] 4.1 Worker Node Configuration Files
[FAIL] 4.1.9 If the kubelet config.yaml configuration file is being used validate permissions set to 600 or more restrictive (Automated)

== Remediations node ==
4.1.9 Run the following command (using the config file location identified in the Audit step)
chmod 600 /var/lib/kubelet/config.yaml
...
```

On a fresh cluster, the test runs printed 37 to 39 passes, 10 to 12 failures and 11 warnings for the master target. The failures were profiling on all three components, four audit log flags, etcd's data directory owner, `--kubelet-certificate-authority` and `--service-account-extend-token-expiration`. Minutes after a reset, kube-bench also failed 1.1.7 and 1.1.8, the mode and owner of etcd's manifest, and both passed when it ran again later. Audit logging comes in [module 4.6](06-runtime-security-and-auditing.md#task-1-turn-on-audit-logging).

<details>
<summary>Solution</summary>

Each profiling fix is one flag in a static pod manifest. Back the files up outside the manifests folder first, because the kubelet starts every file inside that folder, backups included:

**Command**

```bash
cp /etc/kubernetes/manifests/kube-{apiserver,controller-manager,scheduler}.yaml /root/
```

**Result**

```text
No output.
```

**Command**

```bash
vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

**Result**

```text
No output.
```

The transcript leaves out the editor session.

In each of the three files, add one line under the component's command:

```yaml
  - command:
    - kube-apiserver
    - --profiling=false
```

Then fix the permissions of the kubelet's config file and wait until the control plane runs again with the new flags:

**Command**

```bash
chmod 600 /var/lib/kubelet/config.yaml
```

**Result**

```text
No output.
```

**Command**

```bash
watch crictl ps                                        # the three containers restart
```

**Result**

```text
CONTAINER           IMAGE               CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                       NAMESPACE
4f12f796cfbbe       98d6e75e244ec       21 seconds ago      Running             kube-apiserver            0                   8f4e3dee2d32d       kube-apiserver-practice-control-plane                     kube-system
c2af601e4936d       9b3e36c80c30c       47 seconds ago      Running             kube-controller-manager   0                   f4f4b91a0d99e       kube-controller-manager-practice-control-plane            kube-system
3a0934b56ea01       49e9d3ff0096f       48 seconds ago      Running             kube-scheduler            0                   4152f9479e584       kube-scheduler-practice-control-plane                     kube-system
...
```

**Command**

```bash
k -n kube-system get pods -l tier=control-plane
```

**Result**

```text
NAME                             READY   STATUS    RESTARTS   AGE
etcd-practice-control-plane                      1/1     Running   4          3m20s
kube-apiserver-practice-control-plane            1/1     Running   0          21s
kube-controller-manager-practice-control-plane   1/1     Running   0          3m20s
kube-scheduler-practice-control-plane            1/1     Running   0          2s
```

**Command**

```bash
kube-bench run --targets master,node --check 1.2.15,1.3.2,1.4.1,4.1.9
```

**Result**

```text
...
[PASS] 1.2.15 Ensure that the --profiling argument is set to false (Automated)
...
[PASS] 1.3.2 Ensure that the --profiling argument is set to false (Automated)
...
[PASS] 1.4.1 Ensure that the --profiling argument is set to false (Automated)
...
[PASS] 4.1.9 If the kubelet config.yaml configuration file is being used validate permissions set to 600 or more restrictive (Automated)
...
```

`watch` redraws its screen every 2 seconds until you press Ctrl-C, and the transcript shows one screen.

In the test run, the three pods came back in under a minute, and kube-bench then printed `[PASS]` for all four checks.

</details>

**Command**

```bash
./lab.sh task check 4.1.3
```

**Result**

```text
== check task 4.1.3
  PASS  kube-bench 1.2.15 passes
  PASS  kube-bench 1.3.2 passes
  PASS  kube-bench 1.4.1 passes
  PASS  kube-bench 4.1.9 passes
  PASS  every control plane pod runs
== task 4.1.3: 5 passed, 0 failed
```

## Task 4: An Ingress with TLS

**Time budget:** 6 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.1.4
```

**Result**

```text
== setup task 4.1.4
deployment.apps/shop created
service/shop exposed
Waiting for deployment "shop" rollout to finish: 0 of 1 updated replicas are available...
deployment "shop" successfully rolled out
-rw-r--r-- 1 root root 1164 Nov 14 22:51 /root/cks/shop.crt
-rw------- 1 root root 1704 Nov 14 22:51 /root/cks/shop.key
```

> Namespace `web` runs Deployment `shop` behind Service `shop` on port 80. A certificate and key for `shop.cks.local` wait in `/root/cks/shop.crt` and `/root/cks/shop.key`.
>
> 1. Store them in a TLS Secret named `shop-tls` in `web`.
> 2. Create an Ingress `shop` with class `nginx` that serves `https://shop.cks.local/` from Service `shop` with that certificate.
> 3. Plain HTTP must redirect to HTTPS.

The ingress controller listens on NodePort 30443 for HTTPS and on 30080 for HTTP, on both nodes, so you test it from the node with those ports.

<details>
<summary>Solution</summary>

Two imperative commands create the Secret and the Ingress, so no YAML is needed:

**Command**

```bash
k -n web create secret tls shop-tls --cert=/root/cks/shop.crt --key=/root/cks/shop.key
```

**Result**

```text
secret/shop-tls created
```

**Command**

```bash
k -n web create ingress shop --class=nginx --rule="shop.cks.local/*=shop:80,tls=shop-tls"
```

**Result**

```text
ingress.networking.k8s.io/shop created
```

The `tls=shop-tls` part of `--rule` writes the Ingress's `tls` section. ingress-nginx redirects HTTP to HTTPS by itself, with status 308, for every host that has TLS, so step 3 needs nothing extra.

Test it from the node. `--resolve` makes curl send the right host name to an IP address without touching DNS, which is how you reach a host name that no DNS server knows:

**Command**

```bash
curl -sk -o /dev/null -w '%{http_code}\n' --resolve shop.cks.local:30443:127.0.0.1 https://shop.cks.local:30443/
```

**Result**

```text
200
```

**Command**

```bash
echo | openssl s_client -connect 127.0.0.1:30443 -servername shop.cks.local 2>/dev/null | openssl x509 -noout -subject
```

**Result**

```text
subject=CN = shop.cks.local
```

**Command**

```bash
curl -s -o /dev/null -w '%{http_code}\n' --resolve shop.cks.local:30080:127.0.0.1 http://shop.cks.local:30080/
```

**Result**

```text
308
```

In the test run, these printed `200`, `subject=CN = shop.cks.local` and `308`. The controller reloaded nginx about 3 seconds after the Ingress appeared, so a test right after the create may still see the old configuration.

</details>

**Command**

```bash
./lab.sh task check 4.1.4
```

**Result**

```text
== check task 4.1.4
  PASS  Secret shop-tls has type kubernetes.io/tls
  PASS  HTTPS on shop.cks.local:30443 answers 200
  PASS  the certificate served is CN=shop.cks.local, not the controller's fake one
  PASS  plain HTTP redirects to HTTPS (308)
== task 4.1.4: 4 passed, 0 failed
```

## Task 5: Verify a platform binary

**Time budget:** 3 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.1.5
```

**Result**

```text
== setup task 4.1.5
total 98120
-rwxr-xr-x 1 root root 57868450 Nov 14 22:51 kubectl
-rwxr-xr-x 1 root root 42598565 Nov 14 22:52 kube-proxy
```

> `/opt/security/bin` holds `kubectl` and `kube-proxy`, both claiming to be Kubernetes v1.37.1 for linux/arm64. Delete every binary that doesn't match the official release.

<details>
<summary>Solution</summary>

The checksum file on `dl.k8s.io` holds only the hash, so add the file name before you pass it to `sha512sum -c`:

**Command**

```bash
cd /opt/security/bin
```

**Result**

```text
No output.
```

**Command**

```bash
for b in kubectl kube-proxy; do
```

**Result**

```text
  echo "$(curl -fsSL https://dl.k8s.io/release/v1.37.1/bin/linux/arm64/$b.sha512) $b" | sha512sum -c || rm -f "$b"
done
kubectl: OK
kube-proxy: FAILED
sha512sum: WARNING: 1 computed checksum did NOT match
```

The setup had appended three bytes to `kube-proxy`, which changed its checksum completely. In the exam, the task often gives the expected hash in its text instead, and then you compare by eye: run `sha512sum kube-proxy` and look at the first and last few characters.

</details>

**Command**

```bash
./lab.sh task check 4.1.5
```

**Result**

```text
== check task 4.1.5
  PASS  the tampered kube-proxy is gone
  PASS  kubectl stays, and matches the official v1.37.1 sha512
== task 4.1.5: 2 passed, 0 failed
```

## Task 6: Egress to DNS and the API server only

**Time budget:** 7 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.1.6
```

**Result**

```text
== setup task 4.1.6
pod/agent created
pod/web created
service/web created
pod/agent condition met
pod/web condition met
```

> Namespace `egress-lab` runs pod `agent` (label `app=agent`) and pod `web` (label `app=web`, with a Service `web`).
>
> 1. Create a NetworkPolicy `deny-all-egress` that blocks all egress for every pod in `egress-lab`.
> 2. Create a NetworkPolicy `agent-egress` so that `agent` resolves names through CoreDNS and connects to the Kubernetes API server, and nothing else.

<details>
<summary>Solution</summary>

Find the API server's real address first, because the theory showed that the Service address never matches:

**Command**

```bash
k get endpointslice -n default -l kubernetes.io/service-name=kubernetes
```

**Result**

```text
NAME         ADDRESSTYPE   PORTS   ENDPOINTS         AGE
kubernetes   IPv4          6443    192.168.117.2   4m26s
```

In the test run, that printed the control plane's address with port 6443, which goes into the policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-egress
  namespace: egress-lab
spec:
  podSelector: {}
  policyTypes: [Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: agent-egress
  namespace: egress-lab
spec:
  podSelector:
    matchLabels: {app: agent}
  policyTypes: [Egress]
  egress:
  - to:
    - namespaceSelector:
        matchLabels: {kubernetes.io/metadata.name: kube-system}
      podSelector:
        matchLabels: {k8s-app: kube-dns}
    ports:
    - {protocol: UDP, port: 53}
    - {protocol: TCP, port: 53}
  - to:
    - ipBlock:
        cidr: <the address>/32
    ports:
    - {protocol: TCP, port: 6443}
```

Test from the pod, with one name lookup, one connection to the API server and one connection that the policy must refuse:

**Command**

```bash
k -n egress-lab exec agent -- nc -z -w 3 kubernetes.default.svc.cluster.local 443 && echo api ok
```

**Result**

```text
api ok
```

**Command**

```bash
k -n egress-lab exec agent -- wget -qO- -T 3 http://web      # download timed out
```

**Result**

```text
wget: download timed out
command terminated with exit code 1
```

The `nc` goes to the Service's port 443 while the policy names port 6443, and both are right, because kube-proxy rewrites the packet to port 6443 before Calico looks at it. In the test run, the same policy with `cidr: 10.96.0.1/32` and port 443 left `nc` waiting until its timeout.

</details>

**Command**

```bash
./lab.sh task check 4.1.6
```

**Result**

```text
== check task 4.1.6
  PASS  NetworkPolicy deny-all-egress selects every pod for Egress and allows nothing
  PASS  agent resolves kubernetes.default
  PASS  agent reaches the API server through the kubernetes Service
  PASS  agent does not reach web
  PASS  web reaches nothing, not even the API server
== task 4.1.6: 5 passed, 0 failed
```

In the test run, the check failed three of five items before the solution and passed all five after it.

## Task 7: One rule or two

**Time budget:** 5 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.1.7
```

**Result**

```text
== setup task 4.1.7
pod/db created
service/db created
pod/api created
pod/debug created
pod/api created
networkpolicy.networking.k8s.io/db-ingress created
  db-ingress is in place; debug in team-api reaches db: yes
```

> NetworkPolicy `db-ingress` in namespace `team-db` should let only pods labelled `app=api` in namespaces labelled `team=api` reach pod `db` on TCP port 80. Pod `debug` in `team-api` still gets in. Fix the policy and keep its name.

<details>
<summary>Solution</summary>

Read the policy and count the dashes under `from`, because each dash starts a separate peer:

**Command**

```bash
k -n team-db get netpol db-ingress -o yaml
```

**Result**

```text
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  annotations:
...
  creationTimestamp: "2026-11-14T22:52:15Z"
  generation: 1
  name: db-ingress
  namespace: team-db
  resourceVersion: "1415"
  uid: 20ccfe40-9c27-4be2-90e3-e8da848c4162
spec:
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          team: api
    - podSelector:
        matchLabels:
          app: api
    ports:
    - port: 80
      protocol: TCP
  podSelector:
    matchLabels:
      app: db
  policyTypes:
  - Ingress
```

The `from` list has two items, so either selector lets a pod in, and `debug` lives in a `team=api` namespace. Merge them into one item with `k -n team-db edit netpol db-ingress`:

```yaml
  ingress:
  - from:
    - namespaceSelector:
        matchLabels: {team: api}
      podSelector:
        matchLabels: {app: api}
    ports:
    - {protocol: TCP, port: 80}
```

The only change is the dash before `podSelector`, which goes away. Then test both sides, the pod that must get in and the pod that must not:

**Command**

```bash
k -n team-api exec api -- wget -qO- -T 3 http://db.team-db | head -4
```

**Result**

```text
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

**Command**

```bash
k -n team-api exec debug -- wget -qO- -T 3 http://db.team-db       # download timed out
```

**Result**

```text
wget: download timed out
command terminated with exit code 1
```

</details>

**Command**

```bash
./lab.sh task check 4.1.7
```

**Result**

```text
== check task 4.1.7
  PASS  NetworkPolicy db-ingress still exists
  PASS  api in team-api reaches db
  PASS  debug in team-api does not reach db
  PASS  api in team-web does not reach db
== task 4.1.7: 4 passed, 0 failed
```

In the test run, the setup printed `debug in team-api reaches db: yes`, and the check failed one item before the fix.

## Task 8: A port range

**Time budget:** 4 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.1.8
```

**Result**

```text
== setup task 4.1.8
pod/server created
pod/client created
pod/client condition met
pod/server condition met
```

> Pod `server` in namespace `ports` listens on TCP ports 7000, 7050, 7100 and 8000. Create a NetworkPolicy `server-ports` so that `server` accepts TCP ports 7000 to 7100 from pods in its own namespace, and nothing else. Use one port entry for the whole range.

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: server-ports
  namespace: ports
spec:
  podSelector:
    matchLabels: {app: server}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: {}
    ports:
    - {protocol: TCP, port: 7000, endPort: 7100}
```

`podSelector: {}` inside `from` means every pod in the policy's namespace. Test with the pod's address, because `server` has no Service:

**Command**

```bash
IP=$(k -n ports get pod server -o jsonpath='{.status.podIP}')
```

**Result**

```text
No output.
```

**Command**

```bash
k -n ports exec client -- wget -qO- -T 3 http://$IP:7050/       # ok
```

**Result**

```text
ok
```

**Command**

```bash
k -n ports exec client -- wget -qO- -T 3 http://$IP:8000/       # download timed out
```

**Result**

```text
wget: download timed out
command terminated with exit code 1
```

</details>

**Command**

```bash
./lab.sh task check 4.1.8
```

**Result**

```text
== check task 4.1.8
  PASS  NetworkPolicy server-ports opens one port entry, 7000 to 7100 with endPort
  PASS  client reaches server on 7000, 7050 and 7100
  PASS  client does not reach server on 8000
== task 4.1.8: 3 passed, 0 failed
```

## Tasks 9 to 11: Cilium, on a VM

The three Cilium tasks need a cluster whose kernel belongs to one machine, because Cilium loads its programs into that kernel. They sit in [module 4.7](07-kernel-and-host-security.md#task-1-a-ciliumnetworkpolicy-at-layers-3-and-4) as its tasks 1 to 3, next to the other tasks that run on a VM.

## Task 12: TLS versions and ciphers for the API server and etcd

**Time budget:** 8 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.1.12
```

**Result**

```text
== setup task 4.1.12
/etc/kubernetes/manifests/kube-apiserver.yaml:    - --tls-cert-file=/etc/kubernetes/pki/apiserver.crt
/etc/kubernetes/manifests/kube-apiserver.yaml:    - --tls-private-key-file=/etc/kubernetes/pki/apiserver.key
New, TLSv1.2, Cipher is ECDHE-RSA-CHACHA20-POLY1305
```

The setup shows that the API server still accepts an old suite, which in the test run read `New, TLSv1.2, Cipher is ECDHE-RSA-CHACHA20-POLY1305`.

> 1. The API server accepts TLS 1.2 or newer, and on TLS 1.2 only the cipher suites `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` and `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`.
> 2. etcd accepts only TLS 1.3.
> 3. Both keep running.

<details>
<summary>Solution</summary>

Back up both manifests, then change etcd first. The API server is etcd's client and already speaks TLS 1.3, so it keeps working while etcd moves:

**Command**

```bash
cp /etc/kubernetes/manifests/{etcd,kube-apiserver}.yaml /root/
```

**Result**

```text
No output.
```

**Command**

```bash
vim /etc/kubernetes/manifests/etcd.yaml
```

**Result**

```text
No output.
```

The transcript leaves out the editor session.

```yaml
  - command:
    - etcd
    - --tls-min-version=TLS1.3
```

Wait until `crictl ps --name etcd` shows a new container, then edit the API server in the same way:

```yaml
  - command:
    - kube-apiserver
    - --tls-min-version=VersionTLS12
    - --tls-cipher-suites=TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
```

Test both from the node, with one refused version, one allowed suite and one refused suite:

**Command**

```bash
echo | openssl s_client -connect 127.0.0.1:6443 -tls1_2 -cipher ECDHE-RSA-CHACHA20-POLY1305 2>/dev/null | grep 'Cipher is'
```

**Result**

```text
New, (NONE), Cipher is (NONE)
```

**Command**

```bash
echo | openssl s_client -connect 127.0.0.1:6443 -tls1_2 -cipher ECDHE-RSA-AES128-GCM-SHA256 2>/dev/null | grep 'Cipher is'
```

**Result**

```text
New, TLSv1.2, Cipher is ECDHE-RSA-AES128-GCM-SHA256
```

**Command**

```bash
echo | openssl s_client -connect 127.0.0.1:2379 -tls1_2 2>/dev/null | grep 'Cipher is'
```

**Result**

```text
New, (NONE), Cipher is (NONE)
```

OpenSSL names the suites differently from Go, so `ECDHE-RSA-AES128-GCM-SHA256` is `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`. In the test run, the first and third commands printed `Cipher is (NONE)`, and the second printed `Cipher is ECDHE-RSA-AES128-GCM-SHA256`. Both restarts together took 2 minutes 24 seconds before the pods were Ready again.

</details>

**Command**

```bash
./lab.sh task check 4.1.12
```

**Result**

```text
== check task 4.1.12
  PASS  the API server sets --tls-min-version=VersionTLS12 and the two cipher suites
  PASS  the API server accepts ECDHE-RSA-AES128-GCM-SHA256 on TLS 1.2
  PASS  the API server refuses ECDHE-RSA-CHACHA20-POLY1305 on TLS 1.2
  PASS  etcd sets --tls-min-version=TLS1.3
  PASS  etcd refuses TLS 1.2 on 2379
  PASS  etcd accepts TLS 1.3 on 2379
  PASS  the API server and etcd pods are Ready
== task 4.1.12: 7 passed, 0 failed
```

## Task 13: Harden the kubelet

**Time budget:** 6 minutes. **Host:** `practice-worker`.

**Command**

```bash
./lab.sh task setup 4.1.13
```

**Result**

```text
== setup task 4.1.13
  read-only port /pods: 200
  anonymous /pods on 10250: 200
```

The setup prints what a stranger gets from the kubelet, which in the test run was `read-only port /pods: 200` and `anonymous /pods on 10250: 200`.

> Fix the kubelet on `practice-worker` through its config file:
>
> 1. Anonymous requests get refused.
> 2. The kubelet asks the API server whether a caller may do something.
> 3. The read-only port is off.
> 4. The kubelet accepts only TLS 1.3.
>
> `kubectl logs` must keep working for pods on `practice-worker`.

<details>
<summary>Solution</summary>

`systemctl cat kubelet` shows where the config file lives, `--config=/var/lib/kubelet/config.yaml`. Back it up and edit it:

**Command**

```bash
cp /var/lib/kubelet/config.yaml /root/
```

**Result**

```text
No output.
```

**Command**

```bash
vim /var/lib/kubelet/config.yaml
```

**Result**

```text
No output.
```

The transcript leaves out the editor session.

```yaml
authentication:
  anonymous:
    enabled: false
...
authorization:
  mode: Webhook
...
readOnlyPort: 0
tlsMinVersion: VersionTLS13
```

Then restart the kubelet, because it reads the file only at start, and test again:

**Command**

```bash
systemctl restart kubelet
```

**Result**

```text
No output.
```

**Command**

```bash
curl -s http://127.0.0.1:10255/pods; echo "rc=$?"                     # rc=7, connection refused
```

**Result**

```text
rc=7
```

**Command**

```bash
curl -sk -o /dev/null -w '%{http_code}\n' https://127.0.0.1:10250/pods  # 401
```

**Result**

```text
401
```

`kubectl logs` keeps working because the API server logs in to the kubelet with a client certificate, and kubeadm granted that identity the `system:kubelet-api-admin` ClusterRole. With `mode: Webhook`, the kubelet asks the API server, and RBAC says yes. In the test run, the kubelet answered again 2 seconds after the restart.

</details>

**Command**

```bash
./lab.sh task check 4.1.13
```

**Result**

```text
== check task 4.1.13
  PASS  nothing answers on the read-only port 10255
  PASS  an anonymous request to the kubelet API gets 401
  PASS  the kubelet config sets authorization mode Webhook
  PASS  the kubelet refuses TLS 1.2
  PASS  practice-worker is Ready and kubectl logs still works for its pods
== task 4.1.13: 5 passed, 0 failed
```

## Clean up

Tasks 1, 2 and 4 to 8 leave only namespaces and files behind, while tasks 3 and 12 changed static pods and task 13 changed the kubelet on `practice-worker`. To start the next module from a fresh cluster, run the reset, which deletes both node containers and builds the cluster again from the cached node image:

**Command**

```bash
./lab.sh practice reset
```

**Result**

```text
Deleting cluster "practice" ...
...
=== 1/6 node image practice-node:v1.37.1
...
=== 2/6 kind cluster practice: practice-control-plane and practice-worker
...
=== 3/6 Calico 3.32.3 (enforces NetworkPolicy)
...
=== 4/6 node services: gVisor and Falco on practice-worker, the image policy back end on practice-control-plane
...
=== 5/6 registry registry.practice:5000 (container practice-registry on the kind network)
...
=== 6/6 ingress-nginx 1.15.1 on NodePorts 30080 and 30443
...
=== ready
NAME                     STATUS   ROLES           AGE   VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE                       KERNEL-VERSION                                CONTAINER-RUNTIME
practice-control-plane   Ready    control-plane   82s   v1.37.1   192.168.117.2   <none>        Debian GNU/Linux 13 (trixie)   7.2.12-orbstack-00394-gbecdd6130068 (arm64)   containerd://2.3.4
practice-worker          Ready    <none>          73s   v1.37.1   192.168.117.3   <none>        Debian GNU/Linux 13 (trixie)   7.2.12-orbstack-00394-gbecdd6130068 (arm64)   containerd://2.3.4
...
```
