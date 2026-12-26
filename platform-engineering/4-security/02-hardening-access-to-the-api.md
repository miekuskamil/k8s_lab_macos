# Module 4.2: Hardening access to the API

> New to a term here, like resourceNames or AuthenticationConfiguration? The [glossary](../glossary.md#the-practice-cluster-and-the-security-modules) explains every term the security modules use.

**Before this module:** [module 4.1](01-setting-up-a-secure-cluster.md), and the practice cluster at v1.37.1, so run `./lab.sh practice reset` after module 4.1. This module changes the three gates every API request passes, which the first concept below recaps.

Changes to a cluster's stored state go through the API server. A stolen service-account token, a forgotten anonymous binding or a bug in an old version can all be used to send API requests. This module limits what each caller may do, repairs control-plane settings after a bad edit, and keeps the API server patched. It has 12 tasks and takes about 2 hours.

## The module in one table

Every API request passes the same gates. The tasks in this module change or test each gate:

| Gate or job | Tasks |
|---|---|
| Authentication: who may log in, with which token | 2, 3, 7, 8 |
| Authorization: what each caller may do | 1, 5, 6, 12 |
| Admission, and a control plane that runs at all | 9, 10, 11 |
| A patched API server | 4 |

First, follow one request through those gates. Then look at pod identities, control-plane static pods and the upgrades that keep the API server patched.

## Concept: one request, six steps

The API server is the entry point for changes to cluster state. `kubectl`, controllers, kubelets and pods all send requests through it; they do not write directly to etcd. Each API security control therefore checks the same request at a different point in its path.

![A request passes authentication, authorization, mutating admission, schema validation and validating admission before the API server writes it to etcd](../../docs/diagrams/chapters/cks-api-chain.svg)

A request that changes cluster state passes through six steps, in this order:

1. **Authentication** finds out who the caller is. It fails with `401 Unauthorized`.
2. **Authorization** decides whether that caller may do this verb on this resource. It fails with `403 Forbidden`.
3. **Mutating admission** may change the object, for example add a default or inject a sidecar.
4. **Schema validation** checks that the object is a well-formed object of its kind.
5. **Validating admission** accepts or refuses the final object, but never changes it.
6. The API server writes the object to etcd and answers the client.

Think of the request as a passenger at an airport. Passport control checks who they are. A boarding pass decides whether they may take this flight. Security checks their bag and may remove an item. A `get` or `list` request skips admission because it does not change an object.

### Step 1: authentication

Kubernetes has no user database. A caller's identity comes from a trusted credential. The API server checks the configured authentication methods, and the one that recognizes the credential identifies the caller:

| Method | What the caller shows | Typical caller |
|---|---|---|
| Client certificate | a certificate signed by the cluster's CA. The common name (CN) becomes the user name, and each organization (O) becomes a group | kubelets, admins with a kubeconfig |
| Service account token | a signed token (a JWT) for a ServiceAccount | pods |
| OIDC token | a token from a company identity provider | people in a company with single sign-on |
| Webhook | any token, checked by an outside service | special setups |

When a request has no credential and **anonymous authentication** is enabled, the API server calls the requester `system:anonymous` and puts it in the `system:unauthenticated` group. A bad credential does not become anonymous; the server immediately returns `401`.

kubeadm keeps anonymous authentication on because its health checks call `/livez`, `/readyz` and the startup endpoint without credentials. By default, RBAC lets anonymous callers read only those health and version endpoints. But a ClusterRoleBinding to `system:anonymous` can give anyone reaching port 6443 more access.

Turning anonymous access off completely breaks the cluster, but not at once. That delay can make the cause hard to find. In the test run, this happened:

1. The kubelet restarts the API server, and the new process starts serving within seconds.
2. The startup probe keeps failing with `HTTP probe failed with statuscode: 401`, so the pod stays `Ready: False`.
3. After 24 failures, 10 seconds apart, the kubelet kills the API server. In the test run, that took 4 minutes, and the loop repeats forever.

An **AuthenticationConfiguration** file allows anonymous access only on named paths, such as health checks, and refuses it elsewhere. The API server reads this file from the `--authentication-config` flag. This is like letting anyone read a shop's opening hours, while requiring a badge to enter.

**What this stops.** Limiting anonymous access prevents a forgotten binding for `system:anonymous` from opening the cluster to public reads. In the test run, the setup binding let an anonymous caller list pods with `200`; after the fix, the same request returned `401`.

**Exam traps.** Do not set `--anonymous-auth` together with an `anonymous` block in the file. The API server exits with `--anonymous-auth flag cannot be set when anonymous field is configured in authentication configuration file`. The configuration file is on the node, so the API server pod also needs a `hostPath` volume and a mount for the directory.

### Step 2: authorization

Once the API server identifies the caller, **authorization** checks the user, groups, verb, resource and namespace, then returns a decision. The `--authorization-mode` flag lists **authorizers** in order. Each can allow, deny or give "no opinion":

| Authorizer | What it decides |
|---|---|
| `Node` | requests from kubelets: a kubelet may read only what its own pods need. [Module 4.3](03-hardening-nodes.md#concept-a-stolen-kubelet-identity) explains it |
| `RBAC` | everything else, from Roles and bindings stored in the cluster |
| `Webhook` | asks an outside service with a SubjectAccessReview |
| `ABAC` | an old file of policies, read at start. Nobody uses it any more |
| `AlwaysAllow` | says yes to everything |
| `AlwaysDeny` | says no to everything, for tests |

The first authorizer with an opinion decides. If all say "no opinion", the server returns `403`. kubeadm sets `Node,RBAC`. RBAC does not return an explicit deny: it either finds an allowing rule or has no opinion. In practice, a request succeeds when a rule allows it and otherwise fails.

`AlwaysAllow` answers yes to every request, so every authenticated caller can do anything. Task 12 finds this setting on the practice cluster. The setup reports `may the default ServiceAccount list every Secret? yes`.

**What this stops.** Authorization limits what an authenticated caller can do. If a stolen CI token can update only one Deployment, it cannot be used to take over the whole cluster.

**Exam traps.** With only `AlwaysAllow`, the API server turns anonymous access off by itself. In the test run, both an anonymous request and kubeadm's health probes received `401`. The pod stayed `0/1`, and the kubelet restarted the API server after 24 failed probes. So `AlwaysAllow` can appear as a restart loop as well as an open door.

### Steps 3 to 5: admission

Authorization checks the request's verb, resource and name, but not the object being submitted. A user allowed to create pods could therefore request a privileged pod with the node's root folder mounted. RBAC does not inspect those fields. **Admission control** checks the object itself. An **admission controller** is code that examines it after authorization and before it is stored.

Admission has two phases, with schema validation between them. The validating phase therefore sees the final object:

1. Mutating controllers run first. They change the object: set a default ServiceAccount, add a toleration, inject a sidecar.
2. Schema validation checks the result.
3. Validating controllers run last. They accept or refuse, and never change anything. Because they run after every mutation, they judge exactly what etcd will store.

Some admission controllers are built into the API server and enabled with `--enable-admission-plugins`. kubeadm enables `NodeRestriction`, and Kubernetes enables defaults such as `ServiceAccount` and `PodSecurity`. Other checks run in **admission webhooks**: the API server sends the object to an HTTPS service and waits for its decision. Kyverno works this way. So does the service behind the ImagePolicyWebhook in [module 4.5](05-supply-chain-security.md#concept-admission-the-clusters-front-door); [module 2.7](../2-observability/07-kyverno-policy-as-code.md#concept-where-kyverno-sits) shows Kyverno in action. A third option is ValidatingAdmissionPolicy, a rule written in CEL that the API server runs itself without a webhook.

**What this stops.** Admission can reject objects that a caller is otherwise allowed to create, such as privileged pods, images from unknown registries or objects without required labels. It is the gate that inspects the object itself.

## Concept: RBAC, the permission model

**RBAC** (role-based access control) answers the authorization question: may this subject use this verb on this resource? A subject can be a user, group or ServiceAccount. RBAC uses four object types to define the answer:

| Object | Scope | Job |
|---|---|---|
| Role | one namespace | lists permissions |
| ClusterRole | the whole cluster | lists permissions, for cluster-wide resources or for reuse in many namespaces |
| RoleBinding | one namespace | hands a Role or a ClusterRole to subjects, inside that namespace |
| ClusterRoleBinding | the whole cluster | hands a ClusterRole to subjects, everywhere |

RBAC rules only add permissions; they do not take them away. A RoleBinding can refer to a ClusterRole, but grants its permissions only in the RoleBinding's namespace. One `pod-reader` ClusterRole can therefore be reused in fifty namespaces instead of copied fifty times.

A rule has three parts, and each part narrows the grant further:

| Part | Example | Too broad |
|---|---|---|
| `verbs` | `get`, `list`, `watch` | `*`, which includes `delete`, `escalate` and `impersonate` |
| `resources` | `pods` | `*`, which includes Secrets |
| `resourceNames` | `report-key` | missing, which means every object of that kind |

Three verbs need special care. `escalate` lets a subject create a Role with permissions it does not have. `bind` lets it assign roles it does not hold. `impersonate` lets it act as another user. RBAC blocks Role changes that grant more power than the editor has, unless the editor has `escalate` or `bind`. Those two verbs can therefore open access to the whole cluster.

**What this stops.** Narrow RBAC limits damage from a compromised workload or leaked credential. It can stop a caller from reading Secrets, creating privileged pods or deleting namespaces that it does not need to manage.

**Exam traps.** `list` on Secrets returns their contents, not just their names. So "may list Secrets" means "may read every Secret". `resourceNames` can limit `get`, `update` and `delete` to a named object, but it cannot limit `create`, `list` or `watch`; those requests do not name one object. In task 1, the setup Role failed three of seven checks, including the Secret-list check.

### Aggregated ClusterRoles

Some ClusterRoles gather rules from other ClusterRoles instead of storing their own rules directly. They have an `aggregationRule` with a label selector and an empty rule list. A controller in the controller manager finds ClusterRoles with matching labels and copies their rules into the aggregated role. The built-in `admin`, `edit` and `view` roles use this approach. For example, a ClusterRole labelled `rbac.authorization.k8s.io/aggregate-to-view: "true"` adds its rules to `view`. A CRD installer can then give viewers read access to a new resource without editing `view`.

This has two important effects:

1. To extend an aggregated role, create a new labelled ClusterRole. A rule written straight into the aggregated role disappears, because the controller overwrites the list.
2. A permission leaks through the label. An over-broad rule in any labelled role reaches everybody bound to the aggregated role. To take it away, fix the source role.

### Finding out who may do what

To investigate permissions, you often need to check what a caller can do without logging in as that caller. `kubectl auth can-i` asks the API server's authorizers on their behalf. These two forms are useful:

**Command**

```bash
k auth can-i get secrets -n kube-system --as=system:serviceaccount:apps:cleaner   # one verb, one caller
```

**Result**

```text
yes
```

**Command**

```bash
k auth can-i --list -n apps --as=system:serviceaccount:apps:viewer                 # everything one caller may do
```

**Result**

```text
Resources                                       Non-Resource URLs                      Resource Names   Verbs
selfsubjectreviews.authentication.k8s.io        []                                     []               [create]
selfsubjectaccessreviews.authorization.k8s.io   []                                     []               [create]
selfsubjectrulesreviews.authorization.k8s.io    []                                     []               [create]
pods                                            []                                     []               [get list watch]
services                                        []                                     []               [get list watch]
clustertrustbundles.certificates.k8s.io         []                                     []               [get list watch]
...
```

`--list` shows resources, resource names, non-resource URLs and verbs from the Roles and ClusterRoles that apply in the selected namespace. It does not show which binding grants each permission. Search the bindings for the subject next: `k get rolebinding,clusterrolebinding -A -o wide | grep apps/cleaner`. In task 6, a ClusterRoleBinding named `log-cleanup` granted `get`, `list` and `delete` on every Secret in the cluster.

## Concept: the identity every pod carries

Every pod runs under a **ServiceAccount**, an identity for software rather than a person. Unless configured otherwise, the kubelet mounts its token at `/var/run/secrets/kubernetes.io/serviceaccount/`. Even an application that never uses the Kubernetes API carries a credential for it. If an attacker gets a shell in the pod, they can use that token and the account's permissions.

### How tokens evolved

Kubernetes has issued ServiceAccount tokens in two ways. Both can appear in the exam:

The older method used a **legacy token**. A controller created a Secret of type `kubernetes.io/service-account-token` for each ServiceAccount, and pods mounted it. The token had no audience or expiry. Anyone who found it in etcd, a backup or `kubectl get secret -o yaml` could keep using it.

The newer method uses a **bound token**, issued by the **TokenRequest API**. The API server creates and signs the token when requested, and includes three limits:

1. An **audience**: the service that should accept the token. The Kubernetes API server accepts only tokens whose audience is its own.
2. An **expiry**: a time after which the token stops working.
3. A **binding** to one pod: when somebody deletes the pod, the token stops working too, even before it expires.

Since 1.22, each pod gets a bound token through a **projected volume**. The kubelet fills this volume with a fresh token and renews it before it expires. It renews the token after it reaches 80 percent of its lifetime or 24 hours old. Kubernetes stopped automatically creating legacy token Secrets in 1.24. Since 1.30, a controller labels, invalidates and eventually deletes legacy tokens that have not been used for a year.

`kubectl create token <sa> --audience=vault --duration=2h` asks for a bound token by hand. A pod asks for an extra token, for another audience, with a `serviceAccountToken` source in a projected volume:

```yaml
  volumes:
  - name: vault-token
    projected:
      sources:
      - serviceAccountToken:
          audience: vault
          expirationSeconds: 3600
          path: token
```

The audience protects you from a replay, which means reusing a stolen token against a different service. A token minted for Vault carries `aud: ["vault"]`, so the Kubernetes API server refuses it, and a thief who steals the Vault token gets nothing in the cluster. In task 7, the claims held `"aud":["vault"]`, and `exp` minus `iat` was exactly 7200 seconds.

### Two settings that shrink the risk

`automountServiceAccountToken: false` on the ServiceAccount stops the mount for every pod that uses the account, and the same field on a pod spec overrides the account's setting for that pod. Give each application its own account as well, so that a permission granted to one app never leaks to the others through the shared `default` account.

**What this stops.** No token in the pod means nothing for an attacker to steal. Bound tokens mean that a stolen token dies with its pod or its expiry, and never works against a service it wasn't minted for.

**Exam traps.** A legacy token keeps working until somebody deletes its Secret. In task 8, the setup's legacy token answered `200`, and after the delete it got `401` 8 seconds later, once the API server's token cache expired. `k get secrets -A --field-selector type=kubernetes.io/service-account-token` finds them all. The API server's `--service-account-extend-token-expiration`, on by default, stretches the tokens that pods get to a year, which kube-bench flags in [module 4.1](01-setting-up-a-secure-cluster.md#concept-a-checklist-for-the-control-plane).

## Concept: static pods and control plane repair

A kubeadm cluster runs the control plane as pods, including the API server. But pods normally need the API server to be created. **Static pods** solve this problem: the kubelet starts them from YAML files on the node, without asking the API server.

![You edit a manifest, the kubelet reads the folder and asks containerd to start the container, the container writes logs to /var/log/pods, and you read them with crictl](../../docs/diagrams/chapters/cks-static-pod-loop.svg)

When you edit a static pod manifest, the change follows these steps. The repair tools use the same path:

1. You edit a file in `/etc/kubernetes/manifests`, for example `kube-apiserver.yaml`.
2. The kubelet watches that folder and notices the change.
3. The kubelet stops the old container and asks containerd, the container runtime, to start a new one.
4. containerd runs the container with the new flags.
5. The container writes its output to `/var/log/pods/`.
6. You read that output with `crictl`, a command-line tool that talks to the container runtime directly.

The kubelet also creates a **mirror pod** in the API server for each static pod, so `kubectl get pods -n kube-system` can show it. The mirror only reflects the file on the node. Deleting the mirror with `kubectl` leaves the container running, and editing it with `kubectl` changes nothing. To stop a static pod, move its manifest out of the folder. To restart it without changing settings, move the file out and then back.

This design also explains how to repair the control plane. If the API server is down, `kubectl` cannot help. Use tools available on the node:

1. `crictl ps -a --name kube-apiserver` lists the containers, the exited ones too. A container that keeps exiting points to a bad flag or a missing file.
2. `crictl logs <container id>` prints that container's last words. They name the problem almost every time.
3. `/var/log/pods/kube-system_kube-apiserver-practice-control-plane_<uid>/kube-apiserver/` holds the same logs as files, which survive the container's removal.
4. `journalctl -u kubelet` shows what the kubelet thinks: a manifest it fails to parse never becomes a container, and only the kubelet's log mentions it.

The test run showed each failure. A misspelled admission plugin made the API server exit with `enable-admission-plugins plugin "AlwaysPullImage" is unknown`. A wrong certificate path made etcd exit with `open /etc/kubernetes/pki/etcd/server.cert: no such file or directory`. A misspelled flag made the controller manager exit with `unknown flag: --cluster-signing-keyfile`. When etcd is down, the API server also fails; its log says `dial tcp 127.0.0.1:2379: connect: connection refused`. Repair the lowest failed layer first: etcd, then the API server, then the scheduler and controller manager.

A broken scheduler or controller manager is harder to spot because `kubectl` still works. Look for these symptoms:

| Component down | What you notice |
|---|---|
| kube-scheduler | new pods stay `Pending` with no events |
| kube-controller-manager | a new Deployment gets no ReplicaSet, so no pods appear at all |

**Exam traps.** Keep manifest backups outside `/etc/kubernetes/manifests`. The kubelet reads every file in that folder, including a backup such as `kube-apiserver.yaml.bak`. If a new flag refers to a file, also add a `volumeMount` and `hostPath` volume. Otherwise the API server exits with "no such file". After a change, give the kubelet up to a minute to restart the static pod. In the test run, the API server answered again within a minute.

## Concept: upgrades and version skew

A security bug in the API server may get a CVE number, a fix and a public description. Once that information is available, attackers know what to try against clusters that have not upgraded. Keeping up with patch releases is therefore a security control, not just maintenance.

Each Kubernetes minor release, such as 1.37, gets patches for about 14 months. A patch release such as 1.37.2 fixes bugs and security issues without changing APIs, so these upgrades are usually small but important. Upgrade minor versions one at a time, such as from 1.36 to 1.37, not from 1.35 directly to 1.37.

During an upgrade the components run different versions for a while, and the **version skew** rules say how far apart they may drift:

| Component | Allowed versions, compared with the API server |
|---|---|
| kube-controller-manager, kube-scheduler | the same, or one minor older |
| kubelet, kube-proxy | the same, or up to three minors older. Never newer |
| kubectl | one minor older, the same, or one minor newer |

These rules allow a newer API server to work with older kubelets, but not the reverse. That is why kubeadm upgrades the control plane first.

kubeadm upgrades one node at a time. Follow the same order on each node:

1. Upgrade the `kubeadm` package.
2. Run `kubeadm upgrade apply` on the first control plane node, or `kubeadm upgrade node` on every other node. `kubeadm upgrade plan` shows the target versions first.
3. Drain the node, so its pods move elsewhere.
4. Upgrade the `kubelet` and `kubectl` packages and restart the kubelet.
5. Uncordon the node, so it accepts pods again.

`kubeadm upgrade apply` rewrites every static pod manifest and renews the control-plane certificates. Before a minor upgrade, update the package source to the new minor's repository on `pkgs.k8s.io`; each minor has its own repository.

**What this stops.** Patching removes known vulnerabilities that attackers could exploit by following public instructions.

**Exam traps.** `kubeadm upgrade apply` rebuilds static pod manifests from the stored kubeadm configuration, so it removes flags added by hand. In the test run, the upgrade removed `--profiling=false` from module 4.1 and `--authentication-config` from task 3. An anonymous request to list pods then returned `403` instead of `401`. To keep a flag through upgrades, put it in the `kubeadm-config` ConfigMap in `kube-system`, under `apiServer.extraArgs`. Add `extraVolumes` for any file the flag uses. Keep packages on hold with `apt-mark hold` so a routine `apt-get upgrade` does not move the kubelet ahead of the API server.

## The bigger picture: the API is the cluster

Requests that change cluster state pass through the API server. A stolen token, an anonymous binding, permission to create privileged pods or a known bug can all be used through API requests. The gates in this module give defenders four chances to stop them:

1. Authentication rejects credentials that are fake, expired or minted for another audience.
2. Authorization rejects callers who hold a real credential with too little right.
3. Admission rejects objects that are dangerous even for a caller with the right.
4. Patching removes bugs that would skip all three.

Platform teams rarely give people client certificates because those certificates remain valid after someone leaves the company. Instead, they connect the API server to the company's identity provider with OIDC, so access can end when the person leaves. They give each workload its own ServiceAccount and a narrow Role, review who can read Secrets, and upgrade on a schedule. They also store control-plane flags in kubeadm configuration instead of editing manifests by hand.

## Why this way

**Why does Kubernetes have no user database?** Companies already manage their users. Kubernetes trusts credentials from those systems and stores what each identity may do. A separate user database in every cluster could become outdated when someone leaves.

**Why does RBAC have no deny rule?** With allow-only rules, the answer to "why may this caller do this?" is the rule that allows it. Deny rules can make the result depend on which rule takes priority. Kubernetes handles denials through admission and authorizer webhooks instead.

**Why does admission run after authorization?** Admission checks the full object, which takes more work than checking the verb and resource. Running it only after authorization avoids that work for callers who cannot make the request and limits access to admission webhooks.

**Why do static pods exist?** The API server must start before Kubernetes can create pods through the API. The kubelet can start pods without the API server, so kubeadm gives it files instead of API objects. The trade-off is that the node's files, not the API, define the control plane.

**Why use bound tokens instead of a better Secret?** Stored Secrets can leak through backups, logs or broad RBAC permissions. The API server creates a bound token for one pod and one audience. It expires automatically, so a stolen token has a shorter useful life.

## Task 1: Trim an over-broad Role

**Time budget:** 6 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.2.1
```

**Result**

```text
== setup task 4.2.1
serviceaccount/reporter created
secret/report-key created
secret/db-password created
role.rbac.authorization.k8s.io/reporter-role created
rolebinding.rbac.authorization.k8s.io/reporter-binding created
```

> In namespace `finance`, ServiceAccount `reporter` is bound to Role `reporter-role`, which allows every verb on every resource.
>
> 1. Change `reporter-role` so it allows only `get`, `list` and `watch` on pods.
> 2. `reporter` must also read the Secret `report-key`, and no other Secret. Create a Role `secret-reader` and a RoleBinding `secret-reader` for that.

<details>
<summary>Solution</summary>

`kubectl create role ... --dry-run=client -o yaml | kubectl replace -f -` creates YAML and sends it straight to `kubectl replace`. This updates the Role without opening an editor:

**Command**

```bash
k -n finance create role reporter-role --verb=get,list,watch --resource=pods $do | k replace -f -
```

**Result**

```text
role.rbac.authorization.k8s.io/reporter-role replaced
```

**Command**

```bash
k -n finance create role secret-reader --verb=get --resource=secrets --resource-name=report-key
```

**Result**

```text
role.rbac.authorization.k8s.io/secret-reader created
```

**Command**

```bash
k -n finance create rolebinding secret-reader --role=secret-reader --serviceaccount=finance:reporter
```

**Result**

```text
rolebinding.rbac.authorization.k8s.io/secret-reader created
```

Then ask the API server what this account can still do:

**Command**

```bash
for q in "list pods" "delete pods" "get secret/report-key" "get secret/db-password" "list secrets"; do
```

**Result**

```text
  echo "$q: $(k auth can-i $q --as=system:serviceaccount:finance:reporter -n finance)"
done
list pods: yes
delete pods: no
get secret/report-key: yes
get secret/db-password: no
list secrets: no
```

`list secrets` should return `no`. With `--resource-name`, the Role allows `get` on one Secret. A `list` request does not name one object, so it does not match that rule.

</details>

**Command**

```bash
./lab.sh task check 4.2.1
```

**Result**

```text
== check task 4.2.1
  PASS  reporter lists pods
  PASS  reporter watches pods
  PASS  reporter does not delete pods
  PASS  reporter does not create deployments
  PASS  reporter gets the Secret report-key
  PASS  reporter does not get the Secret db-password
  PASS  reporter does not list Secrets
== task 4.2.1: 7 passed, 0 failed
```

In the test run, the setup's Role failed three of the seven checks, because it allowed deleting pods, reading `db-password` and listing Secrets.

## Task 2: Service account tokens

**Time budget:** 5 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.2.2
```

**Result**

```text
== setup task 4.2.2
deployment.apps/checkout created
Waiting for deployment "checkout" rollout to finish: 0 of 1 updated replicas are available...
deployment "checkout" successfully rolled out
```

> In namespace `payments`, Deployment `checkout` runs with the `default` ServiceAccount and never calls the Kubernetes API.
>
> 1. Stop the `default` ServiceAccount in `payments` from mounting tokens.
> 2. Create a ServiceAccount `checkout` that mounts no token either, and make the Deployment use it.

<details>
<summary>Solution</summary>

**Command**

```bash
k -n payments patch sa default -p '{"automountServiceAccountToken": false}'
```

**Result**

```text
serviceaccount/default patched
```

**Command**

```bash
k -n payments create sa checkout
```

**Result**

```text
serviceaccount/checkout created
```

**Command**

```bash
k -n payments patch sa checkout -p '{"automountServiceAccountToken": false}'
```

**Result**

```text
serviceaccount/checkout patched
```

**Command**

```bash
k -n payments set serviceaccount deploy checkout checkout
```

**Result**

```text
deployment.apps/checkout serviceaccount updated
```

**Command**

```bash
k -n payments rollout status deploy checkout
```

**Result**

```text
Waiting for deployment "checkout" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "checkout" rollout to finish: 1 old replicas are pending termination...
deployment "checkout" successfully rolled out
```

**Command**

```bash
k -n payments exec deploy/checkout -- ls /var/run/secrets/kubernetes.io/serviceaccount/
```

**Result**

```text
ls: /var/run/secrets/kubernetes.io/serviceaccount/: No such file or directory
command terminated with exit code 1
```

`set serviceaccount` changes the pod template, so the Deployment rolls out new pods. The old pods keep their token until they stop, because a ServiceAccount change never reaches running pods. The last command fails with `No such file or directory`, which is exactly the goal.

</details>

**Command**

```bash
./lab.sh task check 4.2.2
```

**Result**

```text
== check task 4.2.2
  PASS  ServiceAccount default in payments has automountServiceAccountToken: false
  PASS  ServiceAccount checkout exists, also without automount
  PASS  Deployment checkout runs as ServiceAccount checkout
  PASS  the running pod has no API token mounted
== task 4.2.2: 4 passed, 0 failed
```

## Task 3: Restrict anonymous access to the API

**Time budget:** 8 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.2.3
```

**Result**

```text
== setup task 4.2.3
clusterrolebinding.rbac.authorization.k8s.io/anonymous-view created
anonymous list of pods: 200
```

The setup creates a binding and prints what an anonymous caller gets, which in the test run was `anonymous list of pods: 200`.

> Somebody bound the ClusterRole `view` to `system:anonymous`.
>
> 1. Remove that ClusterRoleBinding.
> 2. Configure the API server so that anonymous requests work only for `/livez`, `/readyz` and `/healthz`. Use the file `/etc/kubernetes/auth/auth-config.yaml`.
> 3. The API server must stay healthy.

<details>
<summary>Solution</summary>

Start by finding and deleting the binding that opened the door:

**Command**

```bash
k get clusterrolebinding -o wide | grep system:anonymous
```

**Result**

```text
anonymous-view                                                          ClusterRole/view                                                                    1s      system:anonymous                                                                   
```

**Command**

```bash
k delete clusterrolebinding anonymous-view
```

**Result**

```text
clusterrolebinding.rbac.authorization.k8s.io "anonymous-view" deleted
```

Then write the configuration that keeps anonymous access for the health endpoints only:

**Command**

```bash
mkdir -p /etc/kubernetes/auth
```

**Result**

```text
No output.
```

**Command**

```bash
vim /etc/kubernetes/auth/auth-config.yaml
```

**Result**

```text
No output.
```

The transcript leaves out the editor session.

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AuthenticationConfiguration
anonymous:
  enabled: true
  conditions:
  - path: /livez
  - path: /readyz
  - path: /healthz
```

The API server runs in a container, so it sees the file only through a volume. Edit `/etc/kubernetes/manifests/kube-apiserver.yaml` after a backup, in three places:

```yaml
  - command:
    - kube-apiserver
    - --authentication-config=/etc/kubernetes/auth/auth-config.yaml
...
    volumeMounts:
    - mountPath: /etc/kubernetes/auth
      name: auth-config
      readOnly: true
...
  volumes:
  - hostPath:
      path: /etc/kubernetes/auth
      type: DirectoryOrCreate
    name: auth-config
```

Don't also set `--anonymous-auth`, because with both the API server exits at once with `--anonymous-auth flag cannot be set when anonymous field is configured in authentication configuration file`.

Wait for the API server to come back, then test with curl, which sends no credentials and so arrives as an anonymous caller:

**Command**

```bash
watch crictl ps --name kube-apiserver
```

**Result**

```text
CONTAINER           IMAGE               CREATED             STATE               NAME                ATTEMPT             POD ID              POD                     NAMESPACE
45dc14a403141       98d6e75e244ec       3 seconds ago       Running             kube-apiserver      0                   4bce357ebe11e       kube-apiserver-practice-control-plane   kube-system
```

**Command**

```bash
IP=$(hostname -I | cut -d' ' -f1)
```

**Result**

```text
No output.
```

**Command**

```bash
curl -sk -o /dev/null -w '%{http_code}\n' https://$IP:6443/api/v1/namespaces/default/pods   # 401
```

**Result**

```text
401
```

**Command**

```bash
curl -sk -o /dev/null -w '%{http_code}\n' https://$IP:6443/livez                            # 200
```

**Result**

```text
200
```

`watch` redraws its screen every 2 seconds until you press Ctrl-C, and the transcript shows one screen.

In the test run, the API server answered again within a minute of the manifest change.

</details>

**Command**

```bash
./lab.sh task check 4.2.3
```

**Result**

```text
== check task 4.2.3
  PASS  ClusterRoleBinding anonymous-view is gone
  PASS  an anonymous request for pods gets 401
  PASS  an anonymous request for /livez still gets 200
  PASS  the API server uses --authentication-config
  PASS  the API server pod is Ready
== task 4.2.3: 5 passed, 0 failed
```

`401` means "I don't know who you are". Before the fix, an anonymous caller without the binding got `403`, which means "I know you're anonymous, and anonymous may not". Both refuse the request, but `401` refuses it earlier, at the authentication gate.

## Task 4: Upgrade the cluster with kubeadm

**Time budget:** 12 minutes. **Hosts:** `practice-control-plane`, then `practice-worker`.

**Command**

```bash
./lab.sh task setup 4.2.4     # prints the node versions; both must say v1.37.1
```

**Result**

```text
== setup task 4.2.4
NAME     STATUS   ROLES           AGE     VERSION
practice-control-plane   Ready    control-plane   2m12s   v1.37.1
practice-worker   Ready    <none>          77s     v1.37.1
  the cluster must run v1.37.1 for this task; ./lab.sh practice reset puts it back there
```

> Upgrade the control plane and the worker from v1.37.1 to v1.37.2. Drain each node before you upgrade its kubelet, and make it schedulable again afterwards. Keep the packages on hold.

<details>
<summary>Solution</summary>

Start on `practice-control-plane`, which carries the control plane and therefore goes first:

**Command**

```bash
apt-mark unhold kubeadm
```

**Result**

```text
Canceled hold on kubeadm.
```

**Command**

```bash
apt-get update && apt-get install -y kubeadm=1.37.2-1.1
```

**Result**

```text
Hit:1 http://ports.ubuntu.com/ubuntu-ports noble InRelease
Hit:2 http://ports.ubuntu.com/ubuntu-ports noble-updates InRelease
Hit:4 http://ports.ubuntu.com/ubuntu-ports noble-security InRelease
Hit:3 https://prod-cdn.packages.k8s.io/repositories/isv:/kubernetes:/core:/stable:/v1.37/deb  InRelease
...
The following packages will be upgraded:
  kubeadm
...
1 upgraded, 0 newly installed, 0 to remove and 6 not upgraded.
...
Unpacking kubeadm (1.37.2-1.1) over (1.37.1-1.1)…
Setting up kubeadm (1.37.2-1.1)…
```

**Command**

```bash
apt-mark hold kubeadm
```

**Result**

```text
kubeadm set on hold.
```

**Command**

```bash
kubeadm upgrade plan v1.37.2
```

**Result**

```text
...
[upgrade] Running cluster health checks
[upgrade] Fetching available versions to upgrade to
[upgrade/versions] Cluster version: 1.37.1
[upgrade/versions] kubeadm version: v1.37.2
[upgrade/versions] Target version: v1.37.2
[upgrade/versions] Latest version in the v1.37 series: v1.37.2
...
Components that must be upgraded manually after you have upgraded the control plane with 'kubeadm upgrade apply':
COMPONENT   NODE      CURRENT   TARGET
kubelet     practice-control-plane    v1.37.1   v1.37.2
kubelet     practice-worker    v1.37.1   v1.37.2

Upgrade to the latest version in the v1.37 series:

COMPONENT                 NODE      CURRENT   TARGET
kube-apiserver            practice-control-plane    v1.37.1   v1.37.2
kube-controller-manager   practice-control-plane    v1.37.1   v1.37.2
kube-scheduler            practice-control-plane    v1.37.1   v1.37.2
kube-proxy                          1.37.1    v1.37.2
CoreDNS                             v1.14.6   v1.14.6
etcd                      practice-control-plane    3.7.0-0   3.7.0-0

You can now apply the upgrade by executing the following command:

	kubeadm upgrade apply v1.37.2
...
```

**Command**

```bash
kubeadm upgrade apply v1.37.2 -y --ignore-preflight-errors=SystemVerification
```

**Result**

```text
[upgrade] Reading configuration from the "kubeadm-config" ConfigMap in namespace "kube-system"...
[upgrade] Use 'kubeadm init phase upload-config kubeadm --config your-config-file' to re-upload it.
...
[upgrade] Running cluster health checks
...
[upgrade/versions] Cluster version: v1.37.1
[upgrade/versions] kubeadm version: v1.37.2
...
[upgrade/control-plane] Upgrading your static Pod-hosted control plane to version "v1.37.2" (timeout: 5m0s)...
...
[upgrade/staticpods] Component "etcd" upgraded successfully!
...
[upgrade/staticpods] Component "kube-apiserver" upgraded successfully!
...
[upgrade/staticpods] Component "kube-controller-manager" upgraded successfully!
...
[upgrade/staticpods] Component "kube-scheduler" upgraded successfully!
[upgrade/control-plane] The control plane instance for this node was successfully upgraded!
...
[upgrade] Backing up kubelet config file to /etc/kubernetes/tmp/kubeadm-kubelet-config-2026-11-14-23-38-14/config.yaml
...
[upgrade] SUCCESS! A control plane node of your cluster was upgraded to "v1.37.2".
...
[upgrade] Now please proceed with upgrading the rest of the nodes by following the right order.
```

**Command**

```bash
k drain practice-control-plane --ignore-daemonsets --delete-emptydir-data
```

**Result**

```text
node/practice-control-plane cordoned
Warning: ignoring DaemonSet-managed Pods: kube-system/calico-node-j6xqr, kube-system/kube-proxy-qltk8
evicting pod kube-system/coredns-559f6c778d-t5mx4
evicting pod kube-system/calico-kube-controllers-7dd56c9f7-xl84h
evicting pod kube-system/coredns-559f6c778d-p78fz
pod/calico-kube-controllers-7dd56c9f7-xl84h evicted
pod/coredns-559f6c778d-t5mx4 evicted
pod/coredns-559f6c778d-p78fz evicted
node/practice-control-plane drained
```

**Command**

```bash
apt-mark unhold kubelet kubectl
```

**Result**

```text
Canceled hold on kubelet.
Canceled hold on kubectl.
```

**Command**

```bash
apt-get install -y kubelet=1.37.2-1.1 kubectl=1.37.2-1.1
```

**Result**

```text
...
The following packages will be upgraded:
  kubectl kubelet
...
2 upgraded, 0 newly installed, 0 to remove and 4 not upgraded.
...
Unpacking kubectl (1.37.2-1.1) over (1.37.1-1.1)…
...
Unpacking kubelet (1.37.2-1.1) over (1.37.1-1.1)…
Setting up kubectl (1.37.2-1.1)…
Setting up kubelet (1.37.2-1.1)…
```

**Command**

```bash
apt-mark hold kubelet kubectl
```

**Result**

```text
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

**Command**

```bash
k drain practice-worker --ignore-daemonsets --delete-emptydir-data --force
```

**Result**

```text
node/practice-worker cordoned
Warning: ignoring DaemonSet-managed Pods: kube-system/calico-node-hfg7l, kube-system/kube-proxy-l5p8f
evicting pod kube-system/coredns-559f6c778d-sg722
evicting pod kube-system/calico-kube-controllers-7dd56c9f7-69xkx
evicting pod ingress-nginx/ingress-nginx-controller-8464654b6c-fdnh8
evicting pod kube-system/coredns-559f6c778d-dlj47
pod/calico-kube-controllers-7dd56c9f7-69xkx evicted
pod/coredns-559f6c778d-sg722 evicted
pod/coredns-559f6c778d-dlj47 evicted
pod/ingress-nginx-controller-8464654b6c-fdnh8 evicted
node/practice-worker drained
```

The flag `--ignore-preflight-errors=SystemVerification` matters on a Linux machine. kubeadm's preflight check reads the kernel's configuration, and a kind node there has neither `/proc/config.gz` nor `/boot`, so the check fails and stops the upgrade. The flag skips only that check, and on a real node you leave it out. `--force` lets the drain delete bare pods that no controller owns, such as the ones earlier tasks created. Then upgrade the worker on `practice-worker`:

**Command**

```bash
apt-mark unhold kubeadm kubelet kubectl
```

**Result**

```text
Canceled hold on kubeadm.
Canceled hold on kubelet.
Canceled hold on kubectl.
```

**Command**

```bash
apt-get update && apt-get install -y kubeadm=1.37.2-1.1
```

**Result**

```text
Hit:2 http://ports.ubuntu.com/ubuntu-ports noble InRelease
Hit:4 http://ports.ubuntu.com/ubuntu-ports noble-updates InRelease
Hit:1 https://d20hasrqv82i0q.cloudfront.net/packages/deb stable InRelease
Hit:5 http://ports.ubuntu.com/ubuntu-ports noble-security InRelease
Hit:3 https://prod-cdn.packages.k8s.io/repositories/isv:/kubernetes:/core:/stable:/v1.37/deb  InRelease
...
The following packages were automatically installed and are no longer required:
...
The following packages will be upgraded:
  kubeadm
...
1 upgraded, 0 newly installed, 0 to remove and 7 not upgraded.
...
Unpacking kubeadm (1.37.2-1.1) over (1.37.1-1.1)…
Setting up kubeadm (1.37.2-1.1)…
```

**Command**

```bash
kubeadm upgrade node
```

**Result**

```text
[upgrade] Reading configuration from the "kubeadm-config" ConfigMap in namespace "kube-system"...
[upgrade] Use 'kubeadm init phase upload-config kubeadm --config your-config-file' to re-upload it.
[upgrade/preflight] Running pre-flight checks
...
[upgrade/kubelet-config] The kubelet configuration for this node was successfully upgraded!
[upgrade/addon] Skipping the addon/coredns phase. Not a control plane node.
[upgrade/addon] Skipping the addon/kube-proxy phase. Not a control plane node.
```

**Command**

```bash
apt-get install -y kubelet=1.37.2-1.1 kubectl=1.37.2-1.1
```

**Result**

```text
...
The following packages were automatically installed and are no longer required:
...
The following packages will be upgraded:
  kubectl kubelet
...
2 upgraded, 0 newly installed, 0 to remove and 5 not upgraded.
...
Unpacking kubectl (1.37.2-1.1) over (1.37.1-1.1)…
...
Unpacking kubelet (1.37.2-1.1) over (1.37.1-1.1)…
Setting up kubectl (1.37.2-1.1)…
Setting up kubelet (1.37.2-1.1)…
```

**Command**

```bash
apt-mark hold kubeadm kubelet kubectl
```

**Result**

```text
kubeadm set on hold.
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

Finally, back on `practice-control-plane`, run `k uncordon practice-worker` so the worker accepts pods again, then `k get nodes`.

`apt-cache madison kubeadm` lists the exact package versions when you don't know the `-1.1` suffix. In the test run, the whole upgrade took 2 minutes 39 seconds, and `kubeadm` left backups of the old manifests and etcd data in `/etc/kubernetes/tmp/`.

</details>

**Command**

```bash
./lab.sh task check 4.2.4
```

**Result**

```text
== check task 4.2.4
  PASS  practice-control-plane kubelet reports v1.37.2
  PASS  practice-worker kubelet reports v1.37.2
  PASS  the API server runs image v1.37.2
  PASS  both nodes are schedulable
  PASS  kubeadm, kubelet and kubectl stay on hold on practice-worker
== task 4.2.4: 5 passed, 0 failed
```

## Task 5: Aggregated ClusterRoles

**Time budget:** 6 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.2.5
```

**Result**

```text
== setup task 4.2.5
serviceaccount/prom created
clusterrole.rbac.authorization.k8s.io/monitoring-reader created
clusterrole.rbac.authorization.k8s.io/monitoring-pods created
clusterrolebinding.rbac.authorization.k8s.io/prom created
  ["pods"] ["get","list","watch"]
  ["pods/exec"] ["create"]
```

> ServiceAccount `prom` in namespace `monitoring` is bound to the aggregated ClusterRole `monitoring-reader`.
>
> 1. `prom` must also get, list and watch `endpoints` and `services` in every namespace. Create a ClusterRole `monitoring-endpoints` for that, and don't edit `monitoring-reader`.
> 2. `prom` may exec into pods today. Take that right away.

<details>
<summary>Solution</summary>

Read how the aggregated role collects its rules, because the fix depends on where each rule comes from:

**Command**

```bash
k get clusterrole monitoring-reader -o yaml | grep -A4 aggregationRule
```

**Result**

```text
aggregationRule:
  clusterRoleSelectors:
  - matchLabels:
      rbac.cks.io/aggregate-to-monitoring: "true"
apiVersion: rbac.authorization.k8s.io/v1
--
      {"aggregationRule":{"clusterRoleSelectors":[{"matchLabels":{"rbac.cks.io/aggregate-to-monitoring":"true"}}]},"apiVersion":"rbac.authorization.k8s.io/v1","kind":"ClusterRole","metadata":{"annotations":{},"name":"monitoring-reader"},"rules":[]}
  creationTimestamp: "2026-11-14T23:38:49Z"
  name: monitoring-reader
  resourceVersion: "1633"
  uid: 40dad1a7-ffa0-464c-9b5f-462b77b5ec68
```

**Command**

```bash
k get clusterrole -l rbac.cks.io/aggregate-to-monitoring=true
```

**Result**

```text
NAME              CREATED AT
monitoring-pods   2026-11-14T23:38:49Z
```

Create the new role with the same label, so the controller copies its rules into the aggregated role:

**Command**

```bash
k create clusterrole monitoring-endpoints --verb=get,list,watch --resource=endpoints,services $do > me.yaml
```

**Result**

```text
No output.
```

**Command**

```bash
vim me.yaml        # add the label under metadata
```

**Result**

```text
No output.
```

**Command**

```bash
k apply -f me.yaml
```

**Result**

```text
clusterrole.rbac.authorization.k8s.io/monitoring-endpoints created
```

The transcript leaves out the editor session, which adds the label under `metadata`.

```yaml
metadata:
  name: monitoring-endpoints
  labels:
    rbac.cks.io/aggregate-to-monitoring: "true"
```

The `pods/exec` rule comes from the labelled role `monitoring-pods`, so remove it there with `k edit clusterrole monitoring-pods`. Editing `monitoring-reader` instead would last only until the controller copies the rules again.

**Command**

```bash
k auth can-i list endpoints -A --as=system:serviceaccount:monitoring:prom      # yes
```

**Result**

```text
yes
```

**Command**

```bash
k auth can-i create pods --subresource=exec -A --as=system:serviceaccount:monitoring:prom    # no
```

**Result**

```text
no
```

</details>

**Command**

```bash
./lab.sh task check 4.2.5
```

**Result**

```text
== check task 4.2.5
  PASS  ClusterRole monitoring-endpoints carries the aggregation label
  PASS  prom lists endpoints in every namespace
  PASS  prom watches services in every namespace
  PASS  prom still lists pods
  PASS  prom may no longer exec into pods
  PASS  monitoring-reader still aggregates, with no rules of its own written by hand
== task 4.2.5: 6 passed, 0 failed
```

In the test run, the check failed four of six items before the solution.

## Task 6: Who may read the Secrets?

**Time budget:** 6 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.2.6
```

**Result**

```text
== setup task 4.2.6
serviceaccount/builder created
serviceaccount/deployer created
serviceaccount/viewer created
serviceaccount/cleaner created
role.rbac.authorization.k8s.io/builder created
rolebinding.rbac.authorization.k8s.io/builder created
role.rbac.authorization.k8s.io/deployer created
rolebinding.rbac.authorization.k8s.io/deployer created
role.rbac.authorization.k8s.io/viewer created
rolebinding.rbac.authorization.k8s.io/viewer created
clusterrole.rbac.authorization.k8s.io/log-cleanup created
clusterrolebinding.rbac.authorization.k8s.io/log-cleanup created
```

> Namespace `apps` has four ServiceAccounts: `builder`, `deployer`, `viewer` and `cleaner`.
>
> 1. One of them may read Secrets in `kube-system`. Write its name to `/root/cks/secret-reader.txt`, and remove the binding that grants the right. Keep the ServiceAccount.
> 2. Write everything `viewer` may do in `apps`, as `kubectl auth can-i --list` prints it, to `/root/cks/viewer-perms.txt`.

<details>
<summary>Solution</summary>

Ask the API server once per account, because `can-i` answers for one caller at a time:

**Command**

```bash
for sa in builder deployer viewer cleaner; do
```

**Result**

```text
  echo "$sa: $(k auth can-i get secrets -n kube-system --as=system:serviceaccount:apps:$sa)"
done
builder: no
deployer: no
viewer: no
cleaner: yes
```

**Command**

```bash
echo cleaner > /root/cks/secret-reader.txt
```

**Result**

```text
No output.
```

**Command**

```bash
k get rolebinding,clusterrolebinding -A -o wide | grep apps/cleaner
```

**Result**

```text
            clusterrolebinding.rbac.authorization.k8s.io/log-cleanup                                                             ClusterRole/log-cleanup                                                             1s                                                                                         apps/cleaner
```

**Command**

```bash
k delete clusterrolebinding log-cleanup
```

**Result**

```text
clusterrolebinding.rbac.authorization.k8s.io "log-cleanup" deleted
```

**Command**

```bash
k auth can-i --list -n apps --as=system:serviceaccount:apps:viewer > /root/cks/viewer-perms.txt
```

**Result**

```text
No output.
```

The right came from a ClusterRoleBinding named `log-cleanup`, a harmless name for a role that may get, list and delete every Secret in the cluster. In the test run, `viewer-perms.txt` held these lines among the default ones every account has:

```
Resources                                       Non-Resource URLs   Resource Names   Verbs
pods                                            []                  []               [get list watch]
services                                        []                  []               [get list watch]
```

</details>

**Command**

```bash
./lab.sh task check 4.2.6
```

**Result**

```text
== check task 4.2.6
  PASS  /root/cks/secret-reader.txt names cleaner
  PASS  cleaner may no longer read Secrets in kube-system
  PASS  ServiceAccount cleaner still exists
  PASS  deployer keeps its rights
  PASS  /root/cks/viewer-perms.txt holds viewer's can-i list
== task 4.2.6: 5 passed, 0 failed
```

## Task 7: A bound token for another audience

**Time budget:** 7 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.2.7
```

**Result**

```text
== setup task 4.2.7
serviceaccount/vault-auth created
```

> In namespace `vault-client`, ServiceAccount `vault-auth` logs in to a Vault server.
>
> 1. Create a token for `vault-auth` with the audience `vault`, valid for 2 hours, and save it to `/root/cks/vault-token.txt`.
> 2. Create pod `client` (image `busybox:1.36`, command `sleep 1d`) that runs as `vault-auth`, mounts no default API token, and gets a token with audience `vault`, valid for 3600 seconds, at `/var/run/secrets/vault/token`.

<details>
<summary>Solution</summary>

**Command**

```bash
k -n vault-client create token vault-auth --audience=vault --duration=2h > /root/cks/vault-token.txt
```

**Result**

```text
No output.
```

The pod asks for its Vault token with a projected volume, as in the theory:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: vault-client
spec:
  serviceAccountName: vault-auth
  automountServiceAccountToken: false
  containers:
  - name: client
    image: busybox:1.36
    command: [sleep, 1d]
    volumeMounts:
    - {name: vault-token, mountPath: /var/run/secrets/vault, readOnly: true}
  volumes:
  - name: vault-token
    projected:
      sources:
      - serviceAccountToken:
          audience: vault
          expirationSeconds: 3600
          path: token
```

`automountServiceAccountToken: false` stops only the default token, so a projected `serviceAccountToken` that you spell out still arrives. To read a token's claims, decode its middle part, which is plain base64-encoded JSON:

**Command**

```bash
cut -d. -f2 /root/cks/vault-token.txt | tr '_-' '/+' | base64 -d 2>/dev/null; echo
```

**Result**

```text
{"aud":["vault"],"exp":1794705542,"iat":1794698342,"iss":"https://kubernetes.default.svc.cluster.local","jti":"5f257a59-860e-4cae-be2f-d51fc14230a4","kubernetes.io":{"namespace":"vault-client","serviceaccount":{"name":"vault-auth","uid":"cc64eef3-41e6-43c0-a53f-b0daf18e0e8a"}},"nbf":1794698342,"sub":"system:serviceaccount:vault-client:vault-auth"}
```

In the test run, the claims held `"aud":["vault"]`, and `exp` minus `iat` was exactly 7200 seconds, which matches the two hours the task asked for.

</details>

**Command**

```bash
./lab.sh task check 4.2.7
```

**Result**

```text
== check task 4.2.7
  PASS  /root/cks/vault-token.txt is a token for vault-auth with audience vault, valid 2 hours
  PASS  pod client runs as vault-auth without the default token
  PASS  a projected token with audience vault and 3600 seconds sits at /var/run/secrets/vault/token
== task 4.2.7: 3 passed, 0 failed
```

## Task 8: Clean up legacy token Secrets

**Time budget:** 4 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.2.8
```

**Result**

```text
== setup task 4.2.8
serviceaccount/old-ci created
secret/old-ci-token created
serviceaccount/old-batch created
secret/old-batch-token created
secret/app-config created
  old-ci's legacy token against the API: 200
  label legacy-token-last-used: 2026-11-14
```

The setup creates two legacy token Secrets and uses one of them, and in the test run it printed `old-ci's legacy token against the API: 200` and `label legacy-token-last-used: 2026-11-14`.

> Namespace `legacy` still holds Secrets of type `kubernetes.io/service-account-token`. Delete all of them, so that their tokens stop working. Keep the ServiceAccounts and every other Secret.

<details>
<summary>Solution</summary>

A field selector finds Secrets by their type, and the same selector deletes them:

**Command**

```bash
k get secrets -A --field-selector type=kubernetes.io/service-account-token
```

**Result**

```text
NAMESPACE   NAME              TYPE                                  DATA   AGE
legacy      old-batch-token   kubernetes.io/service-account-token   3      63s
legacy      old-ci-token      kubernetes.io/service-account-token   3      63s
```

**Command**

```bash
k -n legacy delete secret --field-selector type=kubernetes.io/service-account-token
```

**Result**

```text
secret "old-batch-token" deleted from legacy namespace
secret "old-ci-token" deleted from legacy namespace
```

Secret `app-config` has type `Opaque`, so the selector leaves it alone. In the test run, the deleted token got `401` 8 seconds after the delete, once the API server's token cache had expired.

</details>

**Command**

```bash
./lab.sh task check 4.2.8
```

**Result**

```text
== check task 4.2.8
  PASS  no Secret of type kubernetes.io/service-account-token is left in legacy
  PASS  old-ci's old token no longer authenticates (401)
  PASS  both ServiceAccounts and Secret app-config still exist
== task 4.2.8: 3 passed, 0 failed
```

## Task 9: Repair the API server

**Time budget:** 8 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.2.9
```

**Result**

```text
== setup task 4.2.9
  a colleague edited the API server manifest at 23:38:55
```

> A colleague enabled the `AlwaysPullImages` admission plugin, and the API server never came back. Get it running with `NodeRestriction` and `AlwaysPullImages` enabled. Change nothing else that worked before.

<details>
<summary>Solution</summary>

`kubectl` fails while the API server is down, so look on the node, as the theory describes:

**Command**

```bash
crictl ps -a --name kube-apiserver
```

**Result**

```text
CONTAINER           IMAGE               CREATED             STATE               NAME                ATTEMPT             POD ID              POD                     NAMESPACE
02b4d931b9b58       a6d02e64d4827       11 seconds ago      Exited              kube-apiserver      2                   317638bcd0558       kube-apiserver-practice-control-plane   kube-system
```

**Command**

```bash
crictl logs <id of the newest exited container>
```

**Result**

```text
...
E1114 23:39:49.860527       1 run.go:72] "command failed" err="enable-admission-plugins plugin \"AlwaysPullImage\" is unknown"
```

The transcript ran `crictl logs` with the ID of the newest exited container.

The setup broke two lines, and the API server reports only the first problem it meets. The transcript above met the plugin name first, while another test run met the CA path first, and its first log ended with:

```
"command failed" err="error creating storage factory: open /etc/kubernetes/pki/etcd/ca.cert: no such file or directory"
```

After that path was fixed, the next container failed on the plugin name:

```
"command failed" err="enable-admission-plugins plugin \"AlwaysPullImage\" is unknown"
```

So fix one problem, wait, and read the log again until the container stays up. `ls /etc/kubernetes/pki/etcd/` shows the real file name, which is `ca.crt`.

Fix both lines in `/etc/kubernetes/manifests/kube-apiserver.yaml`:

```yaml
    - --enable-admission-plugins=NodeRestriction,AlwaysPullImages
    - --etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt
```

Then `watch crictl ps --name kube-apiserver` until a container stays up, and run `k get nodes`. AlwaysPullImages sets `imagePullPolicy: Always` on every new pod, so a pod on a shared node never starts from an image that somebody else pulled with their own credentials:

**Command**

```bash
k run pull-test --image=busybox:1.36 --image-pull-policy=IfNotPresent --dry-run=server -o yaml -- sleep 1 | grep imagePullPolicy
```

**Result**

```text
    imagePullPolicy: Always
```

</details>

**Command**

```bash
./lab.sh task check 4.2.9
```

**Result**

```text
== check task 4.2.9
  PASS  the API server answers and its pod is Ready
  PASS  the admission plugins are NodeRestriction and AlwaysPullImages
  PASS  --etcd-cafile points to the etcd CA
  PASS  AlwaysPullImages sets imagePullPolicy Always on a new pod
== task 4.2.9: 4 passed, 0 failed
```

## Task 10: Repair etcd

**Time budget:** 8 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.2.10
```

**Result**

```text
== setup task 4.2.10
configmap/cks-canary created
  someone edited etcd's manifest at 23:40:55
```

> Somebody edited etcd's manifest, and now the whole control plane is down. Repair it without losing any data.

<details>
<summary>Solution</summary>

Start at the bottom layer, because the API server depends on etcd and fails whenever etcd fails:

**Command**

```bash
crictl ps -a --name etcd
```

**Result**

```text
CONTAINER           IMAGE               CREATED             STATE               NAME                ATTEMPT             POD ID              POD                 NAMESPACE
692ac1801f589       c2e426bbd1cd6       20 seconds ago      Exited              etcd                2                   a097efbb04db6       etcd-practice-control-plane         kube-system
```

**Command**

```bash
crictl logs <id of the newest etcd container>
```

**Result**

```text
...
{"level":"fatal","ts":"2026-11-14T23:42:58.103816Z","caller":"etcdmain/etcd.go:172","msg":"listener failed","error":"open /etc/kubernetes/pki/etcd/server.cert: no such file or directory","stacktrace":"go.etcd.io/etcd/server/v3/etcdmain.startEtcdOrProxyV2\n\tgo.etcd.io/etcd/server/v3/etcdmain/etcd.go:172\ngo.etcd.io/etcd/server/v3/etcdmain.Main\n\tgo.etcd.io/etcd/server/v3/etcdmain/main.go:40\nmain.main\n\tgo.etcd.io/etcd/server/v3/main.go:31\nruntime.main\n\truntime/proc.go:290"}
```

The transcript ran `crictl logs` with the ID of the newest exited container.

In the test run, etcd exited with the `server.cert` error that the last line of the transcript shows.

Fix the path in `/etc/kubernetes/manifests/etcd.yaml` to `server.crt`. etcd then starts, but the API server still fails, and its log says why:

```
Error while dialing: dial tcp 127.0.0.1:2379: connect: connection refused
```

The API server talks to etcd at `https://127.0.0.1:2379`, the value of its `--etcd-servers` flag, so compare that address with etcd's own flags:

**Command**

```bash
grep etcd-servers /etc/kubernetes/manifests/kube-apiserver.yaml
```

**Result**

```text
    - --etcd-servers=https://127.0.0.1:2379
```

**Command**

```bash
grep -E 'listen-client-urls|advertise-client-urls' /etc/kubernetes/manifests/etcd.yaml
```

**Result**

```text
    kubeadm.kubernetes.io/etcd.advertise-client-urls: https://192.168.117.2:2379
    - --advertise-client-urls=https://192.168.117.2:2379
    - --listen-client-urls=https://127.0.0.1:2378,https://192.168.117.2:2379
```

**Command**

```bash
ss -tlnp | grep etcd
```

**Result**

```text
LISTEN 0      4096   192.168.117.2:2380       0.0.0.0:*    users:(("etcd",pid=84124,fd=4))           
LISTEN 0      4096   192.168.117.2:2379       0.0.0.0:*    users:(("etcd",pid=84124,fd=8))           
LISTEN 0      4096         127.0.0.1:2378       0.0.0.0:*    users:(("etcd",pid=84124,fd=7))           
LISTEN 0      4096         127.0.0.1:2381       0.0.0.0:*    users:(("etcd",pid=84124,fd=13))          
```

`--listen-client-urls` says `https://127.0.0.1:2378`. Put the port back to 2379, and the API server connects on its next restart.

Never change `--data-dir` or the `etcd-data` volume to make etcd start, because etcd pointed at an empty folder starts happily as a brand-new cluster with nothing in it.

</details>

**Command**

```bash
./lab.sh task check 4.2.10
```

**Result**

```text
== check task 4.2.10
  PASS  the API server answers again
  PASS  etcd uses its server certificate
  PASS  etcd listens for clients on 127.0.0.1:2379
  PASS  the cluster's data survived: ConfigMap cks-canary still exists
  PASS  the etcd pod is Ready
== task 4.2.10: 5 passed, 0 failed
```

## Task 11: No pods for a new Deployment

**Time budget:** 7 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.2.11
```

**Result**

```text
== setup task 4.2.11
deployment.apps/canary created
```

> Deployment `canary` in namespace `default` gets no pods. Find out why and fix the control plane.

<details>
<summary>Solution</summary>

**Command**

```bash
k get deploy,rs,pods -l app=canary      # a Deployment, no ReplicaSet: the controller manager
```

**Result**

```text
NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/canary   0/1     0            0           2m50s
```

**Command**

```bash
k -n kube-system get pods -l tier=control-plane
```

**Result**

```text
NAME                             READY   STATUS             RESTARTS        AGE
etcd-practice-control-plane                      1/1     Running            0               20m
kube-apiserver-practice-control-plane            1/1     Running            4 (3m44s ago)   7m8s
kube-controller-manager-practice-control-plane   0/1     CrashLoopBackOff   5 (18s ago)     3m
kube-scheduler-practice-control-plane            0/1     CrashLoopBackOff   4 (87s ago)     3m1s
```

In the test run, both `kube-controller-manager-practice-control-plane` and `kube-scheduler-practice-control-plane` showed `CrashLoopBackOff`. The API server runs, so `k logs` works here:

**Command**

```bash
k -n kube-system logs kube-scheduler-practice-control-plane
```

**Result**

```text
I1114 23:26:39.133846       1 serving.go:411] Generated self-signed cert in-memory
E1114 23:26:39.133939       1 run.go:72] "command failed" err="stat /etc/kubernetes/scheduler.config: no such file or directory"
```

**Command**

```bash
k -n kube-system logs kube-controller-manager-practice-control-plane
```

**Result**

```text
...
Error: unknown flag: --cluster-signing-keyfile
```

The scheduler said `"command failed" err="stat /etc/kubernetes/scheduler.config: no such file or directory"`, and the controller manager said `Error: unknown flag: --cluster-signing-keyfile`. Fix `--kubeconfig=/etc/kubernetes/scheduler.conf` in `kube-scheduler.yaml` and `--cluster-signing-key-file=` in `kube-controller-manager.yaml`. The controller manager comes first, because it creates the ReplicaSet and the pod, and only then does the scheduler have something to place. In the test run, the Deployment rolled out 36 seconds after both fixes.

</details>

**Command**

```bash
./lab.sh task check 4.2.11
```

**Result**

```text
== check task 4.2.11
  PASS  kube-scheduler runs and is Ready
  PASS  kube-controller-manager runs and is Ready
  PASS  Deployment canary has a ready pod
  PASS  the manifests use scheduler.conf and --cluster-signing-key-file
== task 4.2.11: 4 passed, 0 failed
```

## Task 12: An API server that allows everything

**Time budget:** 5 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.2.12
```

**Result**

```text
== setup task 4.2.12
  may the default ServiceAccount list every Secret? yes
```

The setup prints what the cluster allows now, which in the test run was `may the default ServiceAccount list every Secret? yes`.

> Every authenticated caller may do anything on this cluster. Restore the authorizers kubeadm sets, in the right order.

<details>
<summary>Solution</summary>

**Command**

```bash
grep authorization-mode /etc/kubernetes/manifests/kube-apiserver.yaml     # AlwaysAllow
```

**Result**

```text
    - --authorization-mode=AlwaysAllow
```

Change the flag to this value:

```yaml
    - --authorization-mode=Node,RBAC
```

Node comes first, so a kubelet's requests get the Node authorizer's narrow answer before RBAC looks at them.

The setup's message shows the danger, because every ServiceAccount token, and so every pod, may read every Secret. Anonymous callers are the one group the mode doesn't open up. In the test run, an anonymous request under `AlwaysAllow` got `401`, because the API server turns anonymous access off by itself when `AlwaysAllow` is the only authorizer. After the fix, the same request got `403`, the normal answer for an anonymous caller without a binding.

The same switch has a side effect that shows within minutes. kubeadm's health probes for the API server send no credentials, so under `AlwaysAllow` they get `401` too. In the test run, `k -n kube-system describe pod kube-apiserver-practice-control-plane` showed `Startup probe failed: HTTP probe failed with statuscode: 401`, the pod stayed `0/1`, and the kubelet restarted the API server after its 24 failed probes, the same loop the theory describes for anonymous access. An API server that keeps restarting is therefore a hint to read its authorization flags.

</details>

**Command**

```bash
./lab.sh task check 4.2.12
```

**Result**

```text
== check task 4.2.12
  PASS  the API server uses --authorization-mode=Node,RBAC
  PASS  an anonymous request for kube-system Secrets gets 403
  PASS  the default ServiceAccount may not list Secrets
  PASS  the nodes stay Ready
== task 4.2.12: 4 passed, 0 failed
```

## Clean up

Tasks 9 to 12 change static pods, and each solution puts them back as kubeadm wrote them. Task 4 is one-way, because the packages stay at 1.37.2, so `./lab.sh practice reset` puts both nodes back at 1.37.1 and rebuilds the cluster.
