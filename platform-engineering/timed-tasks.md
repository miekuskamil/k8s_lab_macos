# Timed tasks and exam preparation

> New to a term here? The [glossary](glossary.md) explains every term in the course, with the security terms under [the practice cluster and the security modules](glossary.md#the-practice-cluster-and-the-security-modules) and the application terms under [applications on Kubernetes](glossary.md#applications-on-kubernetes).

Modules 1.2 to 1.6 and 4.1 to 4.7 follow a different rhythm from the lab modules. Each begins with course-style theory, concepts and diagrams, then gives you short, timed tasks on the [practice cluster](practice-cluster.md). The goal is to practise fixing a known problem quickly from a terminal. This page explains the task format, where to work, a suggested order through the modules, and terminal habits that can save time. The appendix maps each timed-task topic to the lab modules that already explain it.

## A task, step by step

Each task has a title, time budget and host, followed by a short brief in a quote block. Its solution is inside a folded `<details>` block. The task ID combines the module number and task number: task 3 in module 4.1 is `4.1.3`. Run `./lab.sh task list` to see all 115 IDs. The [Practice cluster and timed tasks](../README.md#practice-cluster-and-timed-tasks) section of the guide walks through a task: `setup` creates its starting state, `check` prints PASS or FAIL for each requirement, and `solve` applies the reference solution.

Read the brief, start a timer, and work on the node it names. Open the solution only when time is up, then run the check whether or not you needed the solution. Each setup starts the task's namespace from scratch, so run setup again whenever you want to repeat it.

The six timed practice exams use the same format across a full exam, run with `./lab.sh exam`. Exams 1 to 3 cover application modules and appear at the end of [track 1](../README.md#1-applications); exams 4 to 6 cover security modules and appear at the end of [track 4](../README.md#4-cluster-security). Each exam gives you 2 hours to complete 16 or 17 tasks worth 100 points. `score` reports the minutes elapsed since `setup` and flags runs longer than 120 minutes. You can also score selected tasks with `./lab.sh exam score 4 3 9`, which scores tasks 3 and 9, or apply one task's reference solution with `./lab.sh exam solve 4 9`.

Testing on the live clusters confirmed that every task check failed after setup and passed after applying its reference solution. Each practice exam scored 0 on a fresh setup and 100 after its reference solutions. On 21 November 2026, all six exams were repeated from a fresh clone with only Docker, git and Lima on the PATH, using the documented resets between exams. Exam 2 initially scored 94: the reference LimitRange in task 6 filled the quota, leaving no room for the rolling restart. After its defaults were fixed, the exam scored 100, like the other five. A full setup, score, solve and score cycle took between 3 and 14 minutes.

## Where you type

Unless a command starts with `./lab.sh` or is a script it calls, run it on a node in a root shell. `./lab.sh practice shell` opens a root shell on the control plane; `./lab.sh practice shell worker` opens one on the worker. Both shells have the `k` alias set. `./platform-engineering/practice/cluster/lima.sh shell` opens a root shell on the Lima VM required by [module 4.7](../README.md#the-vm-for-the-kernel-tasks). The same command works with OrbStack machines or your own VMs because `./lab.sh` uses the platform setting described on the [practice cluster page](practice-cluster.md#other-platforms-orbstack-machines-and-your-own-vms).

Tasks don't require repo files on the nodes: each setup writes the files it needs directly onto the node. Application-task files live under `/opt/apps` on `practice-control-plane`, much like teams might keep task files under a directory such as `/opt/course`.

When a task guide includes a shell transcript, bold **Command** and **Result** labels separate the copyable command from its output. The prompt shows where to type: `$` means your Mac, in the repo folder; `root@practice-control-plane:~#`, `root@practice-worker:~#` and `root@cks-lima:~#` mean root shells on those nodes. A line containing only `...` indicates omitted output. Pod names, IP addresses, container IDs, ages, digests and keys will differ in your run.

## An order through the modules

Plan on about three weeks for application modules 1.2 to 1.6 if you study for an hour a day:

1. Build the cluster and the extras, as steps 1 and 2 of the guide's [practice cluster section](../README.md#practice-cluster-and-timed-tasks) show.
2. Work through modules 1.2 to 1.6 in order. Later tasks build on the pods and workloads introduced in module 1.2; module 1.6 also assumes you know the Services from module 1.4's debugging task. Read each module's theory, then attempt its tasks within their time budgets.
3. Reset between modules with the command from the guide's reset table.
4. A few days later, repeat any task for which you needed the solution. Keep practising until you can finish within its time budget.
5. Take practice exams 1, 2 and 3 in order, each after a reset and with its 2-hour clock, and review every lost point before the next one. 80 points or more on exam 3 inside the time leaves a safe margin.

Plan on about four weeks for security modules 4.1 to 4.7 at an hour a day:

1. Build both clusters: the practice cluster from the guide's [practice cluster section](../README.md#practice-cluster-and-timed-tasks), and the Lima VM from [the VM for module 4.7](../README.md#the-vm-for-the-kernel-tasks).
2. Work through modules 4.1 to 4.6 in order. Do each module 4.7 task after the module it relates to. Module 4.2 teaches the static pod repairs used in later API server tasks; module 4.6 builds on the audit-logging and Falco basics introduced in its first tasks.
3. Reset between modules with the commands from the guide's reset table, because some tasks change the API server, upgrade the cluster or load kernel profiles.
4. After a few days, repeat any task for which you needed the solution. Practise until you can complete it within its time budget.
5. Take practice exams 4, 5 and 6 in order, each on freshly reset clusters and with its 2-hour clock. Leave a few days between them, and aim for 80 points or more on exam 6 inside the time.

## Which modules cover each exam domain

This map aligns the modules with the Certified Kubernetes Application Developer (CKAD) and Certified Kubernetes Security Specialist (CKS) curricula for Kubernetes v1.37, as read in November 2026. Both exams run for 2 hours and contain 15 to 20 tasks on live clusters. CKAD has no prerequisite and requires 66% to pass. CKS requires you to pass CKA first. Both exam browsers provide access to the Kubernetes documentation, so practise finding examples quickly on kubernetes.io.

| Exam domain (weight) | Modules |
|---|---|
| CKAD: Application design and build (20%) | 33 |
| CKAD: Application deployment (20%) | 34 |
| CKAD: Application observability and maintenance (15%) | 35 |
| CKAD: Application environment, configuration and security (25%) | 36 |
| CKAD: Services and networking (20%) | 37 |
| CKAD: mock exams | practice exams 1 to 3 |
| CKS: Cluster setup (15%) | 38, and 44 tasks 1 to 3 |
| CKS: Cluster hardening (15%) | 39 |
| CKS: System hardening (10%) | 40, and 44 task 4 |
| CKS: Minimize microservice vulnerabilities (20%) | 41, and 44 task 5 |
| CKS: Supply chain security (20%) | 42 |
| CKS: Monitoring, logging and runtime security (20%) | 43, and 44 tasks 6 and 7 |
| CKS: mock exams | practice exams 4 to 6 |

## Working fast at the terminal

Time management matters: an exam's 16 tasks in 120 minutes allow about 7 minutes per task, including reading. On the practice cluster, `/etc/bash.bashrc` sets up the `k` alias with completion and defines `do` as `export do="--dry-run=client -o yaml"`. Add `$do` to an imperative command to generate YAML. For example, `k create deploy web --image=nginx:1.27-alpine $do > web.yaml` writes a Deployment that you can edit, rather than typing the YAML from memory. This is often faster and less error-prone. The commands below cover many of the objects used in the tasks:

| Object | Command that writes it |
|---|---|
| Pod | `k run NAME --image=IMG --port=80 -l app=x $do -- sleep 1d` |
| Deployment | `k create deploy NAME --image=IMG --replicas=3 --port=80 $do` |
| Service | `k expose deploy NAME --port=80 --target-port=8080 [--type=NodePort]` |
| Job, CronJob | `k create job NAME --image=IMG $do -- CMD`, `k create cronjob NAME --image=IMG --schedule='*/5 * * * *' $do -- CMD` |
| ConfigMap, Secret | `k create cm NAME --from-literal=K=V --from-file=F`, `k create secret generic NAME --from-literal=K=V` |
| ServiceAccount, Role, RoleBinding | `k create sa NAME`, `k create role NAME --verb=get,list --resource=pods`, `k create rolebinding NAME --role=R --serviceaccount=NS:SA` |
| Ingress | `k create ingress NAME --class=nginx --rule='host/path*=svc:80'` |
| ResourceQuota | `k create quota NAME --hard=pods=5,requests.cpu=1` |
| Token | `k create token SA --duration=1h` |

Some changes don't require editing YAML because `kubectl` can update the field directly. Examples include `k set image deploy/web nginx=nginx:1.28-alpine`, `k set env deploy/web KEY=V`, `k set resources deploy/web --requests=cpu=100m`, `k set serviceaccount deploy web SA`, `k scale`, `k label` and `k annotate`.

If you aren't sure where a field belongs, use `k explain` to query the cluster's API schema. `k explain pod.spec.containers.livenessProbe` describes one field; `k explain deploy.spec --recursive | less` shows the full tree. `k api-resources` lists resources, their short names and their API groups, helping you choose the correct `apiVersion` for a manifest.

Security tasks often involve editing static pods. These habits reduce the risk of a bad edit:

- Before changing a static pod manifest, back it up with `cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/`. Keep the backup outside the manifests folder; the kubelet starts every file in that directory.
- After editing the API server manifest, wait for the API server to return by watching `watch crictl ps`, then check with `k get nodes`.
- If it doesn't return, inspect `/var/log/pods/kube-system_kube-apiserver-*/kube-apiserver/*.log` or run `crictl logs`.

These habits also help across tasks:

- Check the task's namespace and host carefully; a correct solution in the wrong namespace earns no points.
- When a task has many commands, set its namespace once with `k config set-context --current --namespace=NS`.
- Before recreating a pod, use `k delete pod NAME --force --grace-period=0` to avoid the 30-second wait measured in [module 1.2](1-applications/02-building-and-running-applications.md#task-2-change-a-dockerfile-and-roll-the-new-image-out) for a `sh` process.
- Set `~/.vimrc` to `set expandtab tabstop=2 shiftwidth=2` so `vim` doesn't insert tabs into YAML, which `kubectl` rejects.

## Appendix: where the lab modules explain each topic

These tables cover the topics practised by timed tasks. When the middle column points to a lab module, read that explanation first; the right column identifies where to practise the topic against the clock.

### Application modules

| Competency | The lab modules already show | Practise it in |
|---|---|---|
| **Application design and build** | | |
| Define, build and modify container images | nothing | [module 1.2, tasks 1 and 2](1-applications/02-building-and-running-applications.md#task-1-build-an-image-and-push-it) |
| Choose and use the right workload resource | Deployments everywhere; a Job in [module 2.6](2-observability/06-gitops-with-argocd.md) | [module 1.2, tasks 5, 6, 7 and 9](1-applications/02-building-and-running-applications.md#task-5-a-job-with-parallel-completions) |
| Understand multi-container pod design patterns | sidecar injection and native sidecars in [module 3.9](3-istio/09-sidecar-mode.md) | [module 1.2, tasks 3, 4 and 10](1-applications/02-building-and-running-applications.md#task-3-an-init-container-prepares-the-content) |
| Utilize persistent and ephemeral volumes | nothing | [module 1.2, tasks 3 and 8](1-applications/02-building-and-running-applications.md#task-8-a-persistentvolume-a-claim-and-a-pod) |
| **Application deployment** | | |
| Use primitives for blue/green or canary | a canary with Istio weights in [module 3.14](3-istio/14-istio-api.md) | [module 1.3, tasks 3 and 4](1-applications/03-deploying-and-updating-applications.md#task-3-blue-green) |
| Understand Deployments and rolling updates | nothing | [module 1.3, tasks 1, 2 and 10](1-applications/03-deploying-and-updating-applications.md#task-1-roll-back-a-broken-update) |
| Use the Helm package manager to deploy existing packages | Helm installs in [module 2.6](2-observability/06-gitops-with-argocd.md) and [module 2.7](2-observability/07-kyverno-policy-as-code.md) | [module 1.3, tasks 5, 6 and 7](1-applications/03-deploying-and-updating-applications.md#task-5-install-a-helm-chart-from-a-registry) |
| Kustomize | base and overlays in the GitOps repo of [module 2.6](2-observability/06-gitops-with-argocd.md) | [module 1.3, tasks 8 and 9](1-applications/03-deploying-and-updating-applications.md#task-8-a-kustomize-overlay-for-production) |
| **Application observability and maintenance** | | |
| Understand API deprecations | nothing | [module 1.4, task 7](1-applications/04-observing-and-debugging-applications.md#task-7-manifests-written-for-apis-that-no-longer-exist) |
| Implement probes and health checks | nothing | [module 1.4, tasks 1 and 2](1-applications/04-observing-and-debugging-applications.md#task-1-readiness-liveness-and-startup-probes) |
| Use built-in CLI tools to monitor applications | metrics with Prometheus in [module 2.1](2-observability/01-prometheus-and-alerting.md) | [module 1.4, task 4](1-applications/04-observing-and-debugging-applications.md#task-4-which-pod-uses-the-most-cpu) |
| Utilize container logs | logs in an incident in [module 3.7](3-istio/07-incidents.md) | [module 1.4, task 3](1-applications/04-observing-and-debugging-applications.md#task-3-logs-of-a-container-that-crashed) |
| Debugging in Kubernetes | incident hunting in [module 3.7](3-istio/07-incidents.md) | [module 1.4, tasks 5, 6 and 8](1-applications/04-observing-and-debugging-applications.md#task-5-debug-a-container-that-has-no-shell) |
| **Application environment, configuration and security** | | |
| Discover and use resources that extend Kubernetes (CRD, operators) | Istio's and Kyverno's CRDs in [module 3.14](3-istio/14-istio-api.md) and [module 2.7](2-observability/07-kyverno-policy-as-code.md) | [module 1.5, task 11](1-applications/05-configuration-and-secrets.md#task-11-use-a-customresourcedefinition) |
| Understand authentication, authorization and admission control | the API server's gates in [module 3.15](3-istio/15-life-of-a-request.md) | [module 1.5, tasks 8, 9 and 12](1-applications/05-configuration-and-secrets.md#task-8-a-role-for-a-ci-pipeline) |
| Understand requests, limits, quotas | nothing | [module 1.5, tasks 4, 5 and 6](1-applications/05-configuration-and-secrets.md#task-4-a-deployment-that-a-quota-keeps-from-starting) |
| Define resource requirements | nothing | [module 1.5, task 4](1-applications/05-configuration-and-secrets.md#task-4-a-deployment-that-a-quota-keeps-from-starting) |
| Understand ConfigMaps | ConfigMaps as files in [module 2.2](2-observability/02-grafana-as-code.md) | [module 1.5, tasks 1 and 3](1-applications/05-configuration-and-secrets.md#task-1-a-configmap-from-a-file-and-a-literal) |
| Create and consume Secrets | nothing | [module 1.5, task 2](1-applications/05-configuration-and-secrets.md#task-2-a-secret-as-an-environment-variable-and-as-a-file) |
| Understand ServiceAccounts | service accounts as mesh identity in [module 3.2](3-istio/02-identity-and-mtls.md) | [module 1.5, tasks 7 and 9](1-applications/05-configuration-and-secrets.md#task-7-serviceaccounts-and-their-tokens) |
| Understand application security (SecurityContexts, capabilities) | nothing; [module 4.4](4-security/04-hardening-workloads.md) goes deeper | [module 1.5, tasks 10 and 12](1-applications/05-configuration-and-secrets.md#task-10-a-security-context-field-by-field) |
| **Services and networking** | | |
| Demonstrate basic understanding of NetworkPolicies | NetworkPolicy against Istio's AuthorizationPolicy in [module 3.3](3-istio/03-authorization.md) | [module 1.6, tasks 6 to 9](1-applications/06-services-and-networking.md#task-6-deny-by-default-then-allow-one-path) |
| Provide and troubleshoot access to applications via services | a request through kube-proxy in [module 3.15](3-istio/15-life-of-a-request.md) | [module 1.6, tasks 1, 2, 3 and 10](1-applications/06-services-and-networking.md#task-1-a-clusterip-service); [module 1.4, task 8](1-applications/04-observing-and-debugging-applications.md#task-8-a-client-that-never-reaches-its-backend) |
| Use Ingress rules to expose applications | the Gateway API instead of Ingress in [module 3.10](3-istio/10-edge-tls.md) | [module 1.6, tasks 4 and 5](1-applications/06-services-and-networking.md#task-4-an-ingress-with-two-paths) |

The application modules cover Ingress. The lab modules instead use the Gateway API, starting in module 3.4.

### Security modules

| Competency | The lab modules already explain | Practise it in |
|---|---|---|
| **Cluster setup** | | |
| Use network security policies to restrict cluster-level access | NetworkPolicy against Istio's AuthorizationPolicy in [module 3.3](3-istio/03-authorization.md#concept-authorizationpolicy-compared-with-networkpolicy); a NetworkPolicy that locks a pod in, in [module 3.11](3-istio/11-egress.md#4-lock-the-course-client-in); generated default-deny policies in [module 2.7](2-observability/07-kyverno-policy-as-code.md); where the kernel enforces policy (kube-router) in [module 3.15](3-istio/15-life-of-a-request.md#security-checkpoints-end-to-end); Cilium and eBPF in [module 3.21](3-istio/21-ebpf-and-cilium.md) | [module 4.1, tasks 1, 2 and 6 to 8](4-security/01-setting-up-a-secure-cluster.md#task-1-default-deny-and-one-allowed-path); Cilium in [module 4.7, tasks 1 to 3](4-security/07-kernel-and-host-security.md#task-1-a-ciliumnetworkpolicy-at-layers-3-and-4) |
| Use the CIS benchmark to review component configuration | nothing | [module 4.1, tasks 3 and 12](4-security/01-setting-up-a-secure-cluster.md#task-3-fix-cis-findings-with-kube-bench) |
| Properly set up Ingress objects with TLS | TLS, certificates and trust in [module 3.10](3-istio/10-edge-tls.md#concept-how-a-client-decides-to-trust-a-certificate), with the Gateway API instead of Ingress | [module 4.1, task 4](4-security/01-setting-up-a-secure-cluster.md#task-4-an-ingress-with-tls) |
| Protect node metadata and endpoints | nothing | [module 4.1, tasks 2 and 13](4-security/01-setting-up-a-secure-cluster.md#task-2-block-the-node-metadata-endpoint) |
| Verify platform binaries before deploying | nothing | [module 4.1, task 5](4-security/01-setting-up-a-secure-cluster.md#task-5-verify-a-platform-binary) |
| **Cluster hardening** | | |
| Use RBAC to minimize exposure | the API server's gates and `system:masters` in [module 3.15](3-istio/15-life-of-a-request.md#concept-inside-the-api-server); an agent that borrows cluster-admin in [module 5.3](5-ai/03-ai-agents.md#concept-whose-permissions-a-tool-uses) | [module 4.2, tasks 1, 5, 6 and 12](4-security/02-hardening-access-to-the-api.md#task-1-trim-an-over-broad-role) |
| Exercise caution with service accounts | service accounts as mesh identity in [module 3.2](3-istio/02-identity-and-mtls.md#concept-an-identity-per-service-account); a tool server's token in [module 5.3](5-ai/03-ai-agents.md#6-take-the-agents-write-access-away) | [module 4.2, tasks 2, 7 and 8](4-security/02-hardening-access-to-the-api.md#task-2-service-account-tokens) |
| Restrict access to the Kubernetes API | authentication, authorization and admission in [module 3.15](3-istio/15-life-of-a-request.md#concept-inside-the-api-server) | [module 4.2, task 3](4-security/02-hardening-access-to-the-api.md#task-3-restrict-anonymous-access-to-the-api); a broken control plane in [module 4.2, tasks 9 to 11](4-security/02-hardening-access-to-the-api.md#task-9-repair-the-api-server) |
| Upgrade Kubernetes to avoid vulnerabilities | why clusters fall behind, and a k3s upgrade in [module 2.9](2-observability/09-k3s-lifecycle.md#the-bigger-picture-why-clusters-fall-behind); drains in [module 2.8](2-observability/08-nodes-and-cleanup.md#concept-cordon-drain-delete) | [module 4.2, task 4](4-security/02-hardening-access-to-the-api.md#task-4-upgrade-the-cluster-with-kubeadm) |
| **System hardening** | | |
| Minimize host OS footprint | nothing | [module 4.3, tasks 1, 4 and 7](4-security/03-hardening-nodes.md#task-1-remove-a-service-nobody-needs) |
| Use least-privilege identity and access management | nothing on node users; the Node authorizer in [module 3.15](3-istio/15-life-of-a-request.md#concept-inside-the-api-server) | [module 4.3, tasks 2, 3, 5 and 6](4-security/03-hardening-nodes.md#task-2-a-user-with-too-much-power) |
| **Minimize microservice vulnerabilities** | | |
| Use appropriate Pod Security Standards | why sidecar mode needs more than `baseline`, in [module 3.9](3-istio/09-sidecar-mode.md#why-this-way-and-why-ambient-exists); policies that refuse workloads in [module 2.7](2-observability/07-kyverno-policy-as-code.md) | [module 4.4, tasks 1, 6, 7 and 8](4-security/04-hardening-workloads.md#task-1-enforce-the-restricted-standard) |
| Manage Kubernetes Secrets | etcd and the datastore in [module 2.9](2-observability/09-k3s-lifecycle.md#concept-where-k3s-keeps-its-state) | [module 4.4, tasks 2, 3 and 5](4-security/04-hardening-workloads.md#task-2-encrypt-secrets-at-rest) |
| Isolation techniques: multi-tenancy, sandboxed containers | namespaces as tenants with generated defaults in [module 2.7](2-observability/07-kyverno-policy-as-code.md); kernel space against user space in [module 3.21](3-istio/21-ebpf-and-cilium.md#concept-kernel-space-and-user-space) | [module 4.4, tasks 4 and 9](4-security/04-hardening-workloads.md#task-4-sandbox-a-pod-with-gvisor) |
| Pod-to-pod encryption with Cilium or Istio | Istio mTLS and HBONE in [module 3.2](3-istio/02-identity-and-mtls.md); Cilium's WireGuard and IPsec in [module 3.21](3-istio/21-ebpf-and-cilium.md#why-this-way-the-two-designs-share-one-idea) | [module 4.7, task 5](4-security/07-kernel-and-host-security.md#task-5-pod-to-pod-encryption-with-cilium), on one node: it proves the setting, not traffic between nodes |
| **Supply chain security** | | |
| Minimize base image footprint | nothing | [module 4.5, task 1](4-security/05-supply-chain-security.md#task-1-shrink-a-dockerfile) |
| Understand your supply chain: SBOM, CI/CD, artifact repositories | GitOps from a Git server in [module 2.6](2-observability/06-gitops-with-argocd.md) | [module 4.5, tasks 3 and 10](4-security/05-supply-chain-security.md#task-3-write-an-sbom) |
| Secure your supply chain: permitted registries, signatures | admission webhooks and Kyverno's `verifyImages` in [module 2.7](2-observability/07-kyverno-policy-as-code.md#concept-four-things-a-policy-does) | [module 4.5, tasks 5 to 8](4-security/05-supply-chain-security.md#task-5-allow-only-approved-registries); signatures in theory only |
| Static analysis of workloads and images | nothing | [module 4.5, tasks 2, 4 and 9](4-security/05-supply-chain-security.md#task-2-find-and-remove-vulnerable-images) |
| **Monitoring, logging and runtime security** | | |
| Behavioral analytics to detect malicious activity | eBPF, the technique Falco uses, in [module 3.21](3-istio/21-ebpf-and-cilium.md#concept-what-ebpf-is) | [module 4.6, tasks 2, 7 and 8](4-security/06-runtime-security-and-auditing.md#task-2-catch-a-shell-with-falco) |
| Minimize external access to the network | egress lock-down in [module 3.11](3-istio/11-egress.md#the-bigger-picture-why-egress-control-matters) | [module 4.1, tasks 1, 6 and 11](4-security/01-setting-up-a-secure-cluster.md#task-6-egress-to-dns-and-the-api-server-only) |
| Detect threats in infrastructure, apps, networks, data, users and workloads | metrics and alerts in [module 2.1](2-observability/01-prometheus-and-alerting.md) | [module 4.6, tasks 2, 6 and 9](4-security/06-runtime-security-and-auditing.md#task-9-which-pod-hunts-for-keys) |
| Kernel hardening tools: AppArmor, seccomp | nothing | [module 4.6, task 4](4-security/06-runtime-security-and-auditing.md#task-4-a-seccomp-profile) and [module 4.7, tasks 6 and 7](4-security/07-kernel-and-host-security.md#task-6-an-apparmor-profile); kernel modules in [module 4.7, task 4](4-security/07-kernel-and-host-security.md#task-4-keep-a-kernel-module-out) |
| Investigate phases of an attack and bad actors | incident hunting in [module 3.7](3-istio/07-incidents.md) | [module 4.6, tasks 6 and 10](4-security/06-runtime-security-and-auditing.md#task-6-investigate-an-attack) |
| Ensure immutability of containers at runtime | nothing | [module 4.6, tasks 3 and 13](4-security/06-runtime-security-and-auditing.md#task-3-make-a-container-immutable) |
| Use Kubernetes audit logs to monitor access | nothing | [module 4.6, tasks 1, 10 and 11](4-security/06-runtime-security-and-auditing.md#task-1-turn-on-audit-logging) |

Two things aren't exercised in this setup. Cilium's WireGuard runs on a single node, so no packet traverses the tunnel. Testing cosign signatures requires a registry you can push to, so the modules cover signatures in theory only.
