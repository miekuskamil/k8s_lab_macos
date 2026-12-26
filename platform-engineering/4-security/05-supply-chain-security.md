# Module 4.5: Supply chain security

> New to a term here, like SBOM or ImagePolicyWebhook? The [glossary](../glossary.md#the-practice-cluster-and-the-security-modules) explains every term the security modules use.

**Before this module:** [module 4.4](04-hardening-workloads.md), whose admission configuration file task 5 extends.

Most code in a container image comes from other projects: the base image, system packages and language libraries. If one part is vulnerable or poisoned, it runs in your cluster with your permissions. This module checks the path from the Dockerfile to the API server. It has ten tasks and takes about 1 hour 40 minutes.

## The module in one table

Each task checks one part of the path, from the files inside the image to the cluster's decision to run it:

| Question | Tool | Task |
|---|---|---|
| Does the image carry more than the app needs? | a smaller base image, a non-root `USER` | 1 |
| Which images hold known vulnerabilities? | trivy | 2, 9 |
| What exactly is inside an image? | an SBOM from bom or trivy | 3, 10 |
| Does the manifest ask for dangerous settings? | kubesec | 4 |
| Does the cluster run only images from trusted registries? | ImagePolicyWebhook | 5, 6, 7 |
| Does the cluster run exactly the build you checked? | an image digest | 8 |

## Concept: the supply chain, from source to running pod

Your application code is often only a small part of an image. The base image, system packages, language libraries and build tools usually come from elsewhere. The **software supply chain** is every component and process between writing code and running it in a pod. A vulnerable or poisoned component in that chain can run in your cluster with your permissions.

An attacker who compromises a popular library or build system can reach thousands of users at once. That can be easier than attacking each user separately. Defenders reduce the risk by checking each step of the supply chain.

![Supply chain checks: kubesec on the Dockerfile and manifests, trivy and bom at build, cosign at the registry, ImagePolicyWebhook at admission, Falco on the node](../../docs/diagrams/chapters/cks-supply-chain.svg)

An image passes through five stages before it runs. Each stage has a different check:

1. The Dockerfile and the Kubernetes manifest. A small base image and a non-root user shrink what an attacker finds. **kubesec** reads the manifest and scores its security settings.
2. The build. **trivy** lists known vulnerabilities in the image, and an **SBOM** lists everything inside it.
3. The registry. A signature, made with a tool such as cosign, proves who built the image.
4. The API server. An admission check refuses images from registries you don't trust.
5. The node. Falco watches what the container does, which is [module 4.6](06-runtime-security-and-auditing.md#task-2-catch-a-shell-with-falco).

No single check is enough. trivy can find only vulnerabilities that are already known. A signature proves who built an image, not that it is safe. Admission is the only check the cluster enforces itself. Food safety works in a similar way: farms, factories, trucks and shops each check different risks. Problems can follow when one stage skips its check.

## Concept: image layers and small images

An image is built from **layers**. Each Dockerfile instruction that changes files, such as `RUN apt-get install` or `COPY`, adds a layer containing those changes. At run time, the container runtime combines the layers into one filesystem and adds a small writable layer. Images with the same base can share its layers, saving disk space and download time.

Layers have two security effects:

1. Everything in every layer ships with the image. A file that a later layer deletes still sits in the earlier layer, and anybody who pulls the image extracts it. A password copied in and deleted two lines later is still in the image.
2. Every package in any layer counts. Scanners read the package lists of the whole stack, and so do attackers.

Every package adds code an attacker might use. `curl` and `wget` download files, a shell runs commands, and a package manager can add more software. Packages may also contain CVEs. A smaller image can mean fewer findings and fewer urgent rebuilds. The test run built the same three-line Python app twice:

| Base | Extra packages | Runs as | Size |
|---|---|---|---|
| `ubuntu:latest` | python3, curl, wget, netcat, vim | root | 425 MB |
| `python:3.13-alpine` | none | `nobody` (65534) | 74.4 MB |

These three habits help keep images small:

1. Pin the base image to a tag or digest, because `latest` changes under you.
2. Pick a minimal variant: `-alpine`, `-slim`, or a **distroless** image. A distroless image holds the app's runtime and its libraries, and no shell, no package manager and no tools.
3. End with a `USER` that isn't root.

A **multi-stage build** helps with this. One stage contains compilers and build tools. The final stage copies only the finished program into a minimal base image, so the build tools are not shipped.

**What this stops.** A small image gives an attacker fewer tools to use, such as download utilities, shells and package managers. It also removes many vulnerability findings from packages the application does not need.

**Exam traps.** Alpine includes `wget` and `apk` through BusyBox, as the test run confirmed. A distroless image removes those tools. Exam tasks may ask for several Dockerfile changes together: pin the base image, remove packages and set a non-root `USER`.

## Concept: vulnerability scanning

Researchers regularly find security bugs in popular packages. Each gets a public record called a **CVE** (Common Vulnerabilities and Exposures), with an ID such as `CVE-2024-6387` and a severity. Severity usually comes from a CVSS score from 0 to 10, grouped as `LOW`, `MEDIUM`, `HIGH` or `CRITICAL`.

**trivy**, a scanner from Aqua Security, compares the packages in an image with these CVE records:

1. It downloads its vulnerability database the first time it runs, which took about 30 seconds in the test run. The database merges advisories from Linux distributions, from language ecosystems and from the national CVE database.
2. It unpacks the image and reads the package lists inside: the operating system packages and the language libraries.
3. It compares each package version with the database.
4. It prints each finding with its severity, the installed version, and the fixed version when one exists.

The fixed-version column helps decide what to do. A **fixable** finding has a newer package version that removes the bug, so rebuilding can remove it. An **unfixable** finding has no fix yet. You may need to accept it, change the base image or remove the package. `--ignore-unfixed` hides findings with no fix, which can help a CI gate avoid failing on a problem nobody can yet repair. The test run scanned these images:

| Image | CRITICAL findings in the test run |
|---|---|
| `nginx:1.19.0` | 44 |
| `redis:6.0.5` | 22 |
| `nginx:1.27-alpine` | 3 |
| `busybox:1.36` | 0 |
| `registry.k8s.io/pause:3.10` | 0 |

**What this stops.** Scanning helps catch images with known, published vulnerabilities before they reach production. Attackers can read the same CVE lists.

**Exam traps.** Finding counts can grow even when an image does not change, because new vulnerabilities are found in old code. A task may ask you to delete pods whose image has CRITICAL findings. Scan each distinct image, not each pod, and use `--severity CRITICAL` to shorten the output. `trivy image` prints no results when an image has no findings, so an empty `Total` line means it is clean.

## Concept: tags move, digests don't

A tag such as `nginx:1.27-alpine` is a name that its owner can point to a new build. Two nodes that pull it a week apart may therefore get different code. A **digest** is the SHA-256 checksum of an image manifest, written like `nginx@sha256:6564...`. Changing any byte changes the digest. An image pinned by digest always refers to one exact build, so a compromised registry cannot silently replace it under the same digest.

The image digest is in the pod status at `containerStatuses[].imageID`. On the node, `crictl inspecti <image>` shows it as `repoDigests`. Task 8 pins a Deployment to a digest.

**What this stops.** A digest prevents a moved tag or tampered registry from silently changing the image that runs. It also ties the running image to the one trivy scanned. A tag alone cannot prove that.

**Exam traps.** With both a tag and a digest in the image name, the runtime ignores the tag, so in task 8 both `nginx@sha256:...` and `nginx:1.27-alpine@sha256:...` worked.

## Concept: SBOMs, the list of ingredients

A scan can tell you what is vulnerable today, but not quickly where a library is used when a new CVE appears. Searching every image in every registry can take hours.

An **SBOM** (software bill of materials) is a machine-readable list of an image's packages, versions and licenses. It works like an ingredient list on food packaging. When a new CVE appears, a team can search SBOM files instead of scanning every image again. Two formats are common:

1. **SPDX**, from the Linux Foundation, also an ISO standard.
2. **CycloneDX**, from OWASP, built for security use.

The exam allows documentation for **bom**, a Kubernetes SIG tool that writes SPDX. trivy can write both formats and scan an SBOM file with `trivy sbom`.

**What this stops.** An SBOM makes it faster to find affected packages when a new CVE appears. It also records what you shipped, which customers and regulators increasingly request.

**Exam traps.** Tools may count different things. In task 3, bom listed 266 packages and trivy listed 172 components for the same image. bom also lists every Go module inside the Kubernetes binaries. In task 10, scanning three SBOM files took under a second each and needed no registry. `app-2.cdx.json` showed `Total: 44 (CRITICAL: 44)`.

## Concept: static analysis of manifests

**Static analysis** checks a file without running it. kubesec applies these checks to Kubernetes manifests. It scores safe settings, such as `readOnlyRootFilesystem` and resource limits, and marks dangerous settings, such as `privileged` or `hostPID`, as critical. KubeLinter uses a different rule set for manifests, while tools such as hadolint check Dockerfiles.

Static analysis can run in an editor or pull request, where a mistake is cheap to fix. If admission finds it, the deployment may fail. If Falco finds it, the mistake may already have caused an incident.

**What this stops.** Static analysis can catch unsafe settings before they leave the developer's machine and reach a cluster.

**Exam traps.** A pod with any critical finding fails, whatever its points. In task 4, the setup's manifest scored `-39` with `Privileged` and `HostPID`, and the fixed one scored 10.

## Concept: admission, the cluster's front door

The checks so far run outside the cluster, such as in CI, on a laptop or in a registry. The cluster does not automatically trust them. A developer can skip CI, and someone with `create pods` permission can choose an image. **Admission control**, the object-checking step in [module 4.2's request chain](02-hardening-access-to-the-api.md#concept-one-request-six-steps), is the cluster's own enforcement point.

### Allowing only approved registries

There are two common ways to restrict images:

1. **ImagePolicyWebhook**, a built-in admission plugin. For every new pod, the API server POSTs an `ImageReview` with the image names to an outside service, and that service answers allowed or denied.
2. A policy engine such as Kyverno, or a ValidatingAdmissionPolicy, which the course's [module 2.7](../2-observability/07-kyverno-policy-as-code.md) covers. These read the whole pod and express rules such as "images only from `registry.example.com`" as cluster objects.

![The API server sends an ImageReview to the policy back end and gets a verdict. When the back end doesn't answer, defaultAllow decides between failing closed and failing open](../../docs/diagrams/chapters/cks-image-policy.svg)

ImagePolicyWebhook checks an image in four steps:

1. A client creates a pod.
2. At admission, the API server sends an `ImageReview` with the pod's images to the back end.
3. The back end answers with a verdict: allowed, or denied with a reason. The API server caches the answer for `allowTTL` or `denyTTL` seconds.
4. If the back end doesn't answer, `defaultAllow` decides.

ImagePolicyWebhook needs three pieces of configuration. Exam tasks usually provide the last two partly completed:

1. The API server flags `--enable-admission-plugins=...,ImagePolicyWebhook` and `--admission-control-config-file=<file>`.
2. The admission configuration, an `AdmissionConfiguration` that points to a kubeconfig and sets the TTLs, the retry backoff and `defaultAllow`.
3. That kubeconfig, whose `cluster.server` is the webhook's URL and whose `certificate-authority` checks the webhook's certificate.

### Fail closed or fail open

Every admission webhook must decide what to do when its back end does not answer. **Fail closed** means refusing requests until the check works again. **Fail open** means allowing requests. `defaultAllow: false` fails closed; `defaultAllow: true` fails open.

Failing closed is safer for a security rule, so production webhooks need high availability. In the test, the back end was stopped while `defaultAllow: false` was set. Every new pod failed with `Post "https://localhost:8443/review?timeout=30s": dial tcp [::1]:8443: connect: connection refused`. Fail open keeps deployments running during an outage, but the security rule is not applied.

The first symptom depends on which part is broken:

| Fault | What you see |
|---|---|
| a path in the admission configuration or the API server flag that doesn't exist, or isn't mounted | the API server exits at start; `crictl logs` names the file |
| the webhook kubeconfig's `certificate-authority` doesn't sign the back end's certificate | the API server runs, and every new pod fails with an `x509` error, because the call fails and `defaultAllow: false` refuses |
| the back end is down, with `defaultAllow: true` | everything works, including images the policy forbids. Nobody notices |

The practice cluster runs a small back end on `practice-control-plane` at `https://localhost:8443/review`. Its files are in `platform-engineering/practice/cluster/image-policy/`. It allows image prefixes listed in `/etc/image-policy/allowed-registries`, refuses `latest` and untagged images, and logs each decision to `journalctl -u image-policy`.

**What this stops.** Admission can prevent images from unknown registries, `latest` tags and untagged references from running, even if a deployment skips CI.

**Exam traps.** Task 7 shows the risk in the last row: a webhook that fails open can look healthy until tested with an image it should refuse. In the test run, `quay.io/evil/miner:1` returned `pod/probe created` while the back end was down. A missing volume mount is a common reason the API server fails to start. The test log said `couldn't init admission plugin "ImagePolicyWebhook": stat /etc/kubernetes/policy-webhook/kubeconfig.yaml: no such file or directory`.

## Concept: signatures

A registry allow list checks where an image is stored, but not who built it. Someone who steals a CI token could push a poisoned image to a trusted registry, and the allow list would accept it.

A **signature** links an image digest to the key or identity that built it. Signing works in three steps:

1. The build system signs the image's digest with a private key, after the scans pass.
2. The signature goes to the registry, stored next to the image.
3. At admission, a policy checks the signature with the matching public key, and refuses images without a valid one.

**cosign**, from the Sigstore project, performs steps 1 and 2. It can sign with a key pair (`cosign sign --key cosign.key <image>@<digest>`, then `cosign verify --key cosign.pub <image>`) or without a stored key. Keyless signing uses a short-lived certificate tied to an identity, such as a CI login. It also writes the signature to a public **transparency log**, an append-only record that anyone can check later. Kubernetes signs its release binaries this way. Kyverno's `verifyImages` rule or the Sigstore policy controller performs step 3.

Sign the digest, not the tag. A tag can move, so a signature for the tag does not prove which build will run later.

The practice cluster has no image-signing flow because it would need a registry to push to. Learn the command sequence for the exam.

**What this stops.** A signature check can reject images that your build system did not produce, even if they are stored under a familiar name in your own registry.

## The bigger picture: trust nothing you didn't check

Supply-chain controls answer three separate questions. kubesec, smaller images and scans ask whether an image has risky settings or known vulnerabilities. Signatures and digests check whether it is the image you reviewed. Admission decides whether the cluster may run it. Each question needs its own control because each can fail in a different way.

**Provenance** is a verifiable record of where an artifact came from and what happened to it. Frameworks such as SLSA describe levels of provenance, from a script that runs a build to a hardened service that signs a record of every input. A common production flow is: CI builds from a minimal base image, scans it, creates an SBOM, signs its digest and pushes it. A policy engine in each cluster then allows only signed images from the company registry, pinned by digest. Teams continue scanning images after release because new CVEs appear in old code.

## Why this way

**Why scan both when building and later?** A build-time scan checks the image against the database at that time. The CVE database changes, so the same image may have new findings after release. Task 9 scans the images currently running in the cluster for this reason.

**Why does admission call a webhook instead of reading a list?** Each company may use different rules for registries, tags, signatures and scan results. A webhook keeps those rules outside the API server, so a team can update them without restarting the control plane.

**Why fail closed?** If a security check switches itself off during an outage, it protects nothing while it is down. Failing closed makes the outage visible and blocks new requests until someone repairs the check.

**Why use digests as well as signatures?** Admission checks the signature, while the digest ensures that the node pulls that exact build. A tag could point to a different build by the time the node pulls it.

## Task 1: Shrink a Dockerfile

**Time budget:** 4 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.5.1
```

**Result**

```text
== setup task 4.5.1
FROM ubuntu:latest
RUN apt-get update && apt-get install -y python3 curl wget netcat-openbsd vim
COPY app.py /app/app.py
USER root
CMD ["python3", "/app/app.py"]
```

> Fix `/root/cks/app/Dockerfile`:
>
> 1. Use `python:3.13-alpine` as the base image.
> 2. Install nothing besides what the base image brings.
> 3. Run the app as user `65534`, not root.
>
> Don't build the image.

<details>
<summary>Solution</summary>

```dockerfile
FROM python:3.13-alpine
COPY app.py /app/app.py
USER 65534
CMD ["python3", "/app/app.py"]
```

The Alpine image already contains `python3`, so remove the `RUN` line. Replace `USER root` with `USER 65534`. Some exam files have a second `USER root` near the end. The last `USER` instruction takes effect, so check the whole file.

</details>

**Command**

```bash
./lab.sh task check 4.5.1
```

**Result**

```text
== check task 4.5.1
  PASS  the base image has an explicit tag, not latest
  PASS  the base image is a slim, alpine or distroless variant
  PASS  no RUN line installs curl, wget, netcat or vim
  PASS  the last USER is neither root nor 0
== task 4.5.1: 4 passed, 0 failed
```

## Task 2: Find and remove vulnerable images

**Time budget:** 6 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.5.2
```

**Result**

```text
== setup task 4.5.2
pod/web created
pod/cache created
pod/tools created
pod/cache condition met
pod/tools condition met
pod/web condition met
```

> Namespace `scan` runs three pods. Use trivy to find the pods whose image has at least one CRITICAL vulnerability, and delete those pods. Leave the others running.

<details>
<summary>Solution</summary>

First list the images, then scan each distinct image:

**Command**

```bash
k -n scan get pods -o custom-columns=POD:.metadata.name,IMAGE:.spec.containers[0].image
```

**Result**

```text
POD     IMAGE
cache   redis:6.0.5
tools   busybox:1.36
web     nginx:1.19.0
```

**Command**

```bash
trivy image --severity CRITICAL --quiet nginx:1.19.0 | grep Total
```

**Result**

```text
Total: 44 (CRITICAL: 44)
```

**Command**

```bash
trivy image --severity CRITICAL --quiet redis:6.0.5 | grep Total
```

**Result**

```text
Total: 17 (CRITICAL: 17)
Total: 5 (CRITICAL: 5)
```

**Command**

```bash
trivy image --severity CRITICAL --quiet busybox:1.36 | grep Total
```

**Result**

```text
No output.
```

**Command**

```bash
k -n scan delete pod web cache
```

**Result**

```text
pod "web" deleted from scan namespace
pod "cache" deleted from scan namespace
```

`--quiet` hides the progress bars. The `Total` line shows the findings for each image. In the test run, trivy found 44 CRITICAL issues in `nginx:1.19.0`, 22 in `redis:6.0.5` and none in `busybox:1.36`.

</details>

**Command**

```bash
./lab.sh task check 4.5.2
```

**Result**

```text
== check task 4.5.2
  PASS  pod web (nginx:1.19.0, CRITICAL findings) is gone
  PASS  pod cache (redis:6.0.5, CRITICAL findings) is gone
  PASS  pod tools (busybox:1.36, no CRITICAL findings) still runs
== task 4.5.2: 3 passed, 0 failed
```

## Task 3: Write an SBOM

**Time budget:** 5 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.5.3
```

**Result**

```text
== setup task 4.5.3
  /root/cks is ready
```

> For the image `registry.k8s.io/kube-proxy:v1.37.1`:
>
> 1. Write an SPDX JSON SBOM with bom to `/root/cks/kube-proxy.spdx.json`.
> 2. Write a CycloneDX SBOM with trivy to `/root/cks/kube-proxy.cdx.json`.
> 3. Write the version of the package `iptables`, as the SPDX SBOM lists it, to `/root/cks/iptables-version.txt`.

<details>
<summary>Solution</summary>

**Command**

```bash
cd /root/cks
```

**Result**

```text
No output.
```

**Command**

```bash
bom generate --image registry.k8s.io/kube-proxy:v1.37.1 --format json --output kube-proxy.spdx.json
```

**Result**

```text
level=info msg="bom v0.8.0: Generating SPDX Bill of Materials"
level=info msg="Package SPDXRef-Package-registry.k8s.io-kube-proxy-v1.37.1 has 4 relationships defined"
...
```

**Command**

```bash
trivy image --format cyclonedx --output kube-proxy.cdx.json registry.k8s.io/kube-proxy:v1.37.1
```

**Result**

```text
2026-11-15T15:05:20Z	INFO	"--format cyclonedx" disables security scanning. Specify "--scanners vuln" explicitly if you want to include vulnerabilities in the "cyclonedx" report.
2026-11-15T15:05:21Z	INFO	Detected OS	family="debian" version="12.15"
2026-11-15T15:05:21Z	INFO	Number of language-specific files	num=3
...
```

**Command**

```bash
grep -A3 '"name": "iptables"' kube-proxy.spdx.json | grep -m1 versionInfo
```

**Result**

```text
      "versionInfo": "1.8.9-2",
```

**Command**

```bash
echo 1.8.9-2 > iptables-version.txt
```

**Result**

```text
No output.
```

bom 0.8.0 writes JSON by default, and `--format tag-value` gives the older text format. Older bom versions defaulted to tag-value, so pass `--format json` anyway. In the test run, bom took 4 seconds and listed 266 packages, trivy listed 172 components, and `iptables` had version `1.8.9-2`. The two tools count differently, because bom also lists every Go module inside the Kubernetes binaries.

An SBOM is also something trivy scans later, without the image, with `trivy sbom kube-proxy.cdx.json`.

</details>

**Command**

```bash
./lab.sh task check 4.5.3
```

**Result**

```text
== check task 4.5.3
  PASS  /root/cks/kube-proxy.spdx.json is SPDX JSON for kube-proxy v1.37.1
  PASS  /root/cks/kube-proxy.cdx.json is a CycloneDX SBOM
  PASS  /root/cks/iptables-version.txt holds the iptables version from the SBOM
== task 4.5.3: 3 passed, 0 failed
```

## Task 4: Static analysis with kubesec

**Time budget:** 6 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.5.4
```

**Result**

```text
== setup task 4.5.4
score -39 critical ['Privileged', 'HostPID']
```

The setup prints kubesec's verdict on the manifest, which in the test run was `score -39 critical ['Privileged', 'HostPID']`.

> Fix `/root/cks/report.yaml` so that kubesec reports no critical issue and a score of 8 or more. Then create the pod. It must run.

<details>
<summary>Solution</summary>

**Command**

```bash
kubesec scan /root/cks/report.yaml | less
```

**Result**

```text
[
  {
    "object": "Pod/report.reports",
    "valid": true,
    "fileName": "/root/cks/report.yaml",
    "message": "Failed with a score of -39 points",
    "score": -39,
    "scoring": {
      "critical": [
        {
          "id": "Privileged",
          "selector": "containers[] .securityContext .privileged == true",
          "reason": "Privileged containers can allow almost completely unrestricted host access",
          "points": -30
        },
        {
          "id": "HostPID",
          "selector": ".spec .hostPID == true",
          "reason": "Sharing the host's PID namespace allows visibility of processes on the host, potentially leaking information such as environment variables and configuration",
          "points": -9
        }
      ],
      "advise": [
        {
          "id": "ApparmorAny",
...
```

The transcript ran the scan without `less`, which pages long output, and shows its first lines.

The `advise` list names the settings that give points. Remove `hostPID` and `privileged`, then add enough of the advice to reach a positive score:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report
  namespace: reports
spec:
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    seccompProfile: {type: RuntimeDefault}
  containers:
  - name: report
    image: busybox:1.36
    command: [sleep, 1d]
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: {drop: [ALL]}
    resources:
      requests: {cpu: 10m, memory: 16Mi}
      limits: {cpu: 100m, memory: 32Mi}
```

**Command**

```bash
kubesec scan /root/cks/report.yaml | grep -E '"score"|"message"'
```

**Result**

```text
    "message": "Passed with a score of 10 points",
    "score": 10,
```

**Command**

```bash
k apply -f /root/cks/report.yaml
```

**Result**

```text
pod/report unchanged
```

In the test run, the score went from -39 to 10. The `sleep` command writes nothing, so `readOnlyRootFilesystem` doesn't get in its way.

</details>

**Command**

```bash
./lab.sh task check 4.5.4
```

**Result**

```text
== check task 4.5.4
  PASS  kubesec finds no critical issue and scores 8 or more
  PASS  pod report runs in namespace reports
  PASS  the running pod has no hostPID and is not privileged
== task 4.5.4: 3 passed, 0 failed
```

## Task 5: Allow only approved registries

**Time budget:** 10 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.5.5
```

**Result**

```text
== setup task 4.5.5
active
registry.k8s.io/
docker.io/library/
quay.io/calico/
ca.crt
kubeconfig.yaml
```

> An image policy back end runs at `https://localhost:8443/review`. The kubeconfig to reach it is `/etc/kubernetes/policy-webhook/kubeconfig.yaml`.
>
> 1. Write an admission configuration at `/etc/kubernetes/admission/admission-config.yaml` for the ImagePolicyWebhook plugin, with that kubeconfig, TTLs of 50 seconds, a retry backoff of 500 ms, and pods refused when the back end doesn't answer.
> 2. Enable the plugin in the API server.
> 3. Prove that the API server refuses `nginx:latest`.

<details>
<summary>Solution</summary>

The admission configuration comes from the "Using admission controllers" page of the Kubernetes docs:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
- name: ImagePolicyWebhook
  configuration:
    imagePolicy:
      kubeConfigFile: /etc/kubernetes/policy-webhook/kubeconfig.yaml
      allowTTL: 50
      denyTTL: 50
      retryBackoff: 500
      defaultAllow: false
```

In the API server manifest, after a backup, turn the plugin on and point it at the file:

```yaml
    - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
    - --admission-control-config-file=/etc/kubernetes/admission/admission-config.yaml
```

The API server reads two folders it doesn't mount yet, `/etc/kubernetes/admission` and `/etc/kubernetes/policy-webhook`, so add a `volumeMount` and a `hostPath` volume for each, as in [module 4.2, task 3](02-hardening-access-to-the-api.md#task-3-restrict-anonymous-access-to-the-api). Forgetting one is the most common reason the API server doesn't come back. The test run left out the `policy-webhook` mount, and `crictl logs` on the exited container said `couldn't init admission plugin "ImagePolicyWebhook": stat /etc/kubernetes/policy-webhook/kubeconfig.yaml: no such file or directory`.

When the API server answers again, test one image the policy must refuse and one it must allow:

**Command**

```bash
k run t1 --image=nginx:latest --dry-run=server
```

**Result**

```text
Error from server (Forbidden): pods "t1" is forbidden: image policy webhook backend denied one or more images: image docker.io/library/nginx:latest has no tag or uses latest
```

**Command**

```bash
k run t2 --image=busybox:1.36 --dry-run=server -- sleep 1
```

**Result**

```text
pod/t2 created (server dry run)
```

**Command**

```bash
journalctl -u image-policy -n 5
```

**Result**

```text
Nov 15 15:04:40 practice-control-plane systemd[1]: image-policy.service: Deactivated successfully.
Nov 15 15:04:40 practice-control-plane systemd[1]: Stopped image-policy.service - ImagePolicyWebhook back end for the CKS practice cluster.
Nov 15 15:04:40 practice-control-plane systemd[1]: Started image-policy.service - ImagePolicyWebhook back end for the CKS practice cluster.
Nov 15 15:06:08 practice-control-plane python3[32970]: DENY  ['nginx:latest'] image docker.io/library/nginx:latest has no tag or uses latest
Nov 15 15:06:09 practice-control-plane python3[32970]: ALLOW ['busybox:1.36']
```

In the test run, the first command failed with `image policy webhook backend denied one or more images: image docker.io/library/nginx:latest has no tag or uses latest`, and the second printed `pod/t2 created (server dry run)`. The back end expands short names the way container runtimes do, so `busybox:1.36` counts as `docker.io/library/busybox:1.36`.

</details>

**Command**

```bash
./lab.sh task check 4.5.5
```

**Result**

```text
== check task 4.5.5
  PASS  the API server enables ImagePolicyWebhook
  PASS  the admission configuration sets defaultAllow: false
  PASS  a pod with busybox:1.36 is admitted
  PASS  a pod with nginx:latest is refused
  PASS  a pod from quay.io/evil is refused
== task 4.5.5: 5 passed, 0 failed
```

## Task 6: The webhook's files are wrong

**Time budget:** 8 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.5.6
```

**Result**

```text
== setup task 4.5.6
  the API server restarted with the changed files at 15:06:39
```

> Somebody changed the ImagePolicyWebhook configuration, and the API server doesn't come back. Repair it. The plugin stays enabled, pods stay refused when the back end doesn't answer, and the back end at `https://localhost:8443/review` decides again which images run. Its CA certificate is `/etc/kubernetes/policy-webhook/ca.crt`.

<details>
<summary>Solution</summary>

`kubectl` fails while the API server is down, so read the API server's last words on the node:

**Command**

```bash
crictl ps -a --name kube-apiserver
```

**Result**

```text
CONTAINER           IMAGE               CREATED             STATE               NAME                ATTEMPT             POD ID              POD                     NAMESPACE
7cf2701fac743       98d6e75e244ec       8 seconds ago       Exited              kube-apiserver      2                   deb178f6957eb       kube-apiserver-practice-control-plane   kube-system
```

**Command**

```bash
crictl logs <id of the newest exited container>
```

**Result**

```text
...
E1115 15:06:51.929151       1 run.go:72] "command failed" err="failed to apply admission: couldn't init admission plugin \"ImagePolicyWebhook\": stat /etc/kubernetes/webhook/kubeconfig.yaml: no such file or directory"
```

The transcript ran `crictl logs` with the ID of the newest exited container.

`ls /etc/kubernetes/policy-webhook/` shows the real name of the kubeconfig, so fix `kubeConfigFile` in `/etc/kubernetes/admission/admission-config.yaml`. The API server then starts, but every new pod fails with a second error:

```
Error from server (Forbidden): pods "x509" is forbidden: Post "https://localhost:8443/review?timeout=30s": tls: failed to verify certificate: x509: certificate signed by unknown authority
```

The kubeconfig's `certificate-authority` points to the cluster's CA, `/etc/kubernetes/pki/ca.crt`, which never signed the back end's certificate, so set it to `/etc/kubernetes/policy-webhook/ca.crt`. The API server reads the kubeconfig only at start, and the manifest didn't change, so restart it the way [module 4.4, task 5](04-hardening-workloads.md#task-5-rotate-the-encryption-key) does, by moving the manifest out of the folder and back. Then test:

**Command**

```bash
k run t --image=quay.io/evil/miner:1 --dry-run=server
```

**Result**

```text
Error from server (Forbidden): pods "t" is forbidden: image policy webhook backend denied one or more images: image quay.io/evil/miner:1 is not from an allowed registry
```

In the test run, that printed `image policy webhook backend denied one or more images: image quay.io/evil/miner:1 is not from an allowed registry`, which shows that the refusal now comes from the back end's policy and not from a broken connection.

</details>

**Command**

```bash
./lab.sh task check 4.5.6
```

**Result**

```text
== check task 4.5.6
  PASS  the API server answers
  PASS  ImagePolicyWebhook stays enabled, with defaultAllow: false
  PASS  a pod with busybox:1.36 is admitted
  PASS  a pod from quay.io/evil is refused by the back end
== task 4.5.6: 4 passed, 0 failed
```

## Task 7: The back end is down and nobody noticed

**Time budget:** 6 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.5.7
```

**Result**

```text
== setup task 4.5.7
  quay.io/evil/miner:1 today: pod/probe created (server dry run)
```

The setup shows the hole, which in the test run read `quay.io/evil/miner:1 today: pod/probe created (server dry run)`.

> The cluster admits images from any registry again. Make the API server refuse new pods whenever the image policy back end doesn't answer. Then bring the back end back, so that it starts at boot too, and approved images run again.

<details>
<summary>Solution</summary>

Two things are wrong, and both have to change, because fixing either one alone leaves the cluster broken in a different way:

**Command**

```bash
grep defaultAllow /etc/kubernetes/admission/admission-config.yaml     # defaultAllow: true
```

**Result**

```text
      defaultAllow: true
```

**Command**

```bash
systemctl status image-policy                                         # inactive, disabled
```

**Result**

```text
○ image-policy.service - ImagePolicyWebhook back end for the CKS practice cluster
     Loaded: loaded (/etc/systemd/system/image-policy.service; disabled; preset: enabled)
    Drop-In: /run/systemd/system/service.d
             └─zzz-lxc-service.conf
     Active: inactive (dead)
...
```

**Command**

```bash
journalctl -u image-policy -n 2
```

**Result**

```text
Nov 15 15:08:45 practice-control-plane systemd[1]: image-policy.service: Deactivated successfully.
Nov 15 15:08:45 practice-control-plane systemd[1]: Stopped image-policy.service - ImagePolicyWebhook back end for the CKS practice cluster.
```

**Command**

```bash
sed -i 's/defaultAllow: true/defaultAllow: false/' /etc/kubernetes/admission/admission-config.yaml
```

**Result**

```text
No output.
```

**Command**

```bash
systemctl enable --now image-policy
```

**Result**

```text
Created symlink /etc/systemd/system/multi-user.target.wants/image-policy.service → /etc/systemd/system/image-policy.service.
```

Restart the API server by moving its manifest out and back, as in task 6, and test both sides:

**Command**

```bash
k run ok --image=busybox:1.36 --dry-run=server -- sleep 1         # created
```

**Result**

```text
pod/ok created (server dry run)
```

**Command**

```bash
k run bad --image=quay.io/evil/miner:1 --dry-run=server           # denied
```

**Result**

```text
Error from server (Forbidden): pods "bad" is forbidden: image policy webhook backend denied one or more images: image quay.io/evil/miner:1 is not from an allowed registry
```

`enable --now` does both halves, because `--now` starts the service and `enable` makes it start at boot. Fix only `defaultAllow`, and the cluster refuses every new pod, approved or not, until somebody starts the back end. In the test run, the fix took 36 seconds, most of it the API server restart.

</details>

**Command**

```bash
./lab.sh task check 4.5.7
```

**Result**

```text
== check task 4.5.7
  PASS  the admission configuration sets defaultAllow: false
  PASS  the image-policy service runs and starts at boot
  PASS  a pod with busybox:1.36 is admitted
  PASS  a pod from quay.io/evil is refused
== task 4.5.7: 4 passed, 0 failed
```

## Task 8: Pin an image by digest

**Time budget:** 4 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.5.8
```

**Result**

```text
== setup task 4.5.8
deployment.apps/web created
Waiting for deployment "web" rollout to finish: 0 of 1 updated replicas are available...
deployment "web" successfully rolled out
```

> Deployment `web` in namespace `pinned` runs `nginx:1.27-alpine`. Change it to name the exact image it runs now by its digest, so that a moved tag never changes what runs.

<details>
<summary>Solution</summary>

Read the digest from the running pod, then set it on the Deployment:

**Command**

```bash
k -n pinned get pod -l app=web -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'; echo
```

**Result**

```text
docker.io/library/nginx@sha256:65645c7bb6a0661892a8b03b89d0743208a18dd2f3f17a54ef4b76fb8e2f2a10
```

**Command**

```bash
k -n pinned set image deploy/web nginx=nginx@sha256:<the digest>
```

**Result**

```text
deployment.apps/web image updated
```

**Command**

```bash
k -n pinned rollout status deploy web
```

**Result**

```text
Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination...
deployment "web" successfully rolled out
```

The transcript ran the second command with the digest that the first command printed.

In the test run, the imageID was `docker.io/library/nginx@sha256:65645c7bb6a0661892a8b03b89d0743208a18dd2f3f17a54ef4b76fb8e2f2a10`. `nginx` in `set image` is the container's name, which `kubectl create deployment` took from the image. Both `nginx@sha256:...` and `nginx:1.27-alpine@sha256:...` work, because with both a tag and a digest the runtime ignores the tag.

</details>

**Command**

```bash
./lab.sh task check 4.5.8
```

**Result**

```text
== check task 4.5.8
  PASS  Deployment web names its image by a sha256 digest
  PASS  the digest is the one nginx:1.27-alpine had on the node
  PASS  the Deployment has a ready pod
== task 4.5.8: 3 passed, 0 failed
```

## Task 9: Scan what the cluster runs

**Time budget:** 7 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.5.9
```

**Result**

```text
== setup task 4.5.9
deployment.apps/web created
deployment.apps/tools created
deployment.apps/cache created
deployment.apps/pause created
```

> Namespaces `prod-a` and `prod-b` run four Deployments. Find every image among them that has at least one CRITICAL vulnerability, and write those image names, one per line, to `/root/cks/critical-images.txt`. Scale the Deployments that use them to 0 replicas. Leave the others alone.

<details>
<summary>Solution</summary>

List the images per Deployment, then scan each distinct image once:

**Command**

```bash
k get deploy -n prod-a -o custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image
```

**Result**

```text
NAME    IMAGE
tools   busybox:1.36
web     nginx:1.19.0
```

**Command**

```bash
k get deploy -n prod-b -o custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image
```

**Result**

```text
NAME    IMAGE
cache   redis:6.0.5
pause   registry.k8s.io/pause:3.10
```

**Command**

```bash
for img in nginx:1.19.0 busybox:1.36 redis:6.0.5 registry.k8s.io/pause:3.10; do
```

**Result**

```text
  echo "$img $(trivy image --quiet --severity CRITICAL $img | grep -m1 Total)"
done
nginx:1.19.0 Total: 44 (CRITICAL: 44)
busybox:1.36 
redis:6.0.5 Total: 17 (CRITICAL: 17)
registry.k8s.io/pause:3.10 
```

**Command**

```bash
printf 'nginx:1.19.0\nredis:6.0.5\n' > /root/cks/critical-images.txt
```

**Result**

```text
No output.
```

**Command**

```bash
k -n prod-a scale deploy web --replicas=0
```

**Result**

```text
deployment.apps/web scaled
```

**Command**

```bash
k -n prod-b scale deploy cache --replicas=0
```

**Result**

```text
deployment.apps/cache scaled
```

In the test run, trivy found 44 CRITICAL findings in `nginx:1.19.0`, 22 in `redis:6.0.5`, and none in `busybox:1.36` or `pause:3.10`. The check runs trivy itself, so it still agrees with you when the database grows. `trivy image` prints nothing for a target without findings, which is why the `Total` line stays empty for the clean images.

</details>

**Command**

```bash
./lab.sh task check 4.5.9
```

**Result**

```text
== check task 4.5.9
  PASS  /root/cks/critical-images.txt lists exactly the images with CRITICAL findings
  PASS  the Deployments running those images are scaled to 0
  PASS  the Deployments with clean images keep their replica
== task 4.5.9: 3 passed, 0 failed
```

## Task 10: Which SBOM carries the risk?

**Time budget:** 4 minutes. **Host:** `practice-control-plane`.

**Command**

```bash
./lab.sh task setup 4.5.10
```

**Result**

```text
== setup task 4.5.10
app-1.cdx.json
app-2.cdx.json
app-3.cdx.json
```

> `/root/cks/sboms/` holds three CycloneDX SBOMs from the build system. Without pulling any image, find the SBOMs that list a package with at least one CRITICAL vulnerability. Write their file names, one per line, to `/root/cks/risky-sboms.txt`.

<details>
<summary>Solution</summary>

`trivy sbom` reads the package list from the file and checks it against the database, with no image to pull:

**Command**

```bash
cd /root/cks/sboms
```

**Result**

```text
No output.
```

**Command**

```bash
for f in app-*.cdx.json; do echo "$f: $(trivy sbom --quiet --severity CRITICAL $f | grep -m1 Total)"; done
```

**Result**

```text
app-1.cdx.json: 
app-2.cdx.json: Total: 44 (CRITICAL: 44)
app-3.cdx.json: 
```

**Command**

```bash
echo app-2.cdx.json > /root/cks/risky-sboms.txt
```

**Result**

```text
No output.
```

In the test run, `app-2.cdx.json` showed `Total: 44 (CRITICAL: 44)`, and the other two printed nothing. That is the point of an SBOM, because the scan took under a second per file and needed no registry. `--exit-code 1` makes trivy fail when it finds something, which suits a loop or a CI step.

</details>

**Command**

```bash
./lab.sh task check 4.5.10
```

**Result**

```text
== check task 4.5.10
  PASS  /root/cks/risky-sboms.txt names exactly the SBOMs with CRITICAL findings
== task 4.5.10: 1 passed, 0 failed
```

## Clean up

Tasks 5 to 7 leave the webhook on, so every later pod passes through it. Tasks 6 and 7 start from task 5's result and apply its solution when the webhook is off. Run `./lab.sh practice reset` before the next domain.
