# Module 0.6: security

> New to a term here, like capability, seccomp or no-new-privileges? The [glossary](../glossary.md#docker-and-compose) explains every term in this course.

**Before this module:** [module 0.1](01-containers-and-images.md) for namespaces and the shared user namespace, [module 0.2](02-building-images.md) for the app image and the registry, and [module 0.3](03-docker-compose.md) for Compose. No cluster needed.

**You need:** the toolbox shell, in the repo folder. The first `trivy` scan downloads its vulnerability database, about 1.7 GB on disk in the test run, into the toolbox's home volume, where later scans reuse it. Docker downloads `python:3.13.9-alpine3.22` (about 20 MB) and `golang:1.27.3-alpine3.24` (about 80 MB).

Module 0.1 showed that root inside a container can have the same user ID as root on the Docker host. Namespaces, cgroups and kernel filters limit access, but a kernel bug, unsafe mount or vulnerable image can still put the host at risk. This module adds several safeguards: a non-root user, fewer capabilities, a read-only filesystem and resource limits. It also scans and signs an image, and moves a password out of the container's environment.

Time: about 60 minutes. Adds a few small containers and a registry, under 50 MiB.

**Command**

```bash
./lab.sh reset docker
```

**Result**

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

## Concept: the layers between a process and the kernel

A container process uses system calls such as `open`, `chown` and `mount` to ask the shared kernel to do work. The kernel checks each request. Docker adds separate controls along this path, and each blocks a different kind of access.

The user ID controls ordinary file permissions. Capabilities divide root's powers into smaller permissions; Docker grants 14 by default, including `CAP_CHOWN` and `CAP_NET_RAW`. Seccomp filters system calls, and Docker's default profile blocks calls containers rarely need, such as loading kernel modules. Linux hosts may also apply AppArmor or SELinux. `no-new-privileges` prevents setuid programs from granting extra rights, while a read-only root filesystem prevents writes outside explicitly writable mounts.

![The checks between a container process and the kernel: user, capabilities, seccomp, LSM, no-new-privileges, cgroup limits](../../docs/diagrams/chapters/0.6-security-layers.svg)

Follow one `chown` from a container started with `--cap-drop ALL`:

1. The root process in the container calls `chown`.
2. Seccomp allows this system call, so the kernel checks its permissions.
3. `CAP_CHOWN` is missing, so the kernel returns `Operation not permitted`.
4. The cgroup still limits the container's memory and process count.

## Concept: trust in an image comes from a scan and a signature

Runtime controls do not make an image safe if it contains vulnerable software or came from an untrusted source. Before starting it, Trivy checks package and library versions against a vulnerability database. cosign signs the image digest with a key you control. A deploy step can verify that signature before running the image. Because the signature refers to the digest, changing the image changes what it identifies; this is why module 0.2 pins images by digest.

![Scan, sign, verify: the scanner reads the image, cosign signs its digest, a verify step checks the signature before running](../../docs/diagrams/chapters/0.6-supply-chain.svg)

1. Trivy reads the image's packages and Go libraries.
2. It compares their versions with its database and reports known vulnerabilities and their severity.
3. cosign signs the image digest with your private key and stores the signature in the registry.
4. Before deploy, `cosign verify` checks the signature with the public key and rejects an unsigned or changed image.

## The bigger picture: secure defaults are coming, slowly

Docker keeps compatibility with older images, so its defaults include root, several capabilities and a writable filesystem. More restrictive setups use non-root users, drop unused capabilities and prevent privilege escalation. Rootless engines and user namespaces can also reduce the host access of container processes. Image registries and admission controllers can require signatures and software inventories. Track [4](../4-security/04-hardening-workloads.md) applies these controls in Kubernetes.

## Why this way

**Why drop all capabilities and add back the few you need?** Most apps need none. Starting with `--cap-drop ALL` removes Docker's default set, and you can add back a capability only when the app needs it. This keeps the allowed permissions explicit as the kernel gains new capabilities.

**Why does a non-root container still ping and bind port 80?** Docker sets `net.ipv4.ping_group_range` so users can ping through an ICMP socket, and sets `net.ipv4.ip_unprivileged_port_start=0` so they can listen on ports below 1024. These settings remove two common reasons for granting `CAP_NET_RAW` or `CAP_NET_BIND_SERVICE`.

**Why not rootless Docker everywhere?** Rootless Docker can reduce risk on Linux, especially on shared hosts, but it changes networking, storage and port publishing. OrbStack and Docker Desktop run Docker inside a VM instead, which provides an outer boundary on a Mac.

**Why secrets as files and not environment variables?** Environment values can appear in `docker inspect`, process data and logs, and are inherited by child processes. A secret mounted as a file is not part of the container's environment configuration. Limit access to the file and keep its source out of the image and repository.

## Do it

### 1. Who you are in a container

**Command**

```bash
docker run --rm alpine:3.22.2 id
```

**Result**

```text
uid=0(root) gid=0(root) groups=0(root),0(root),1(bin),2(daemon),3(sys),4(adm),6(disk),10(wheel),11(floppy),20(dialout),26(tape),27(video)
```

**Command**

```bash
docker run --rm --user 1000:1000 alpine:3.22.2 id
```

**Result**

```text
uid=1000 gid=1000 groups=1000
```

**Command**

```bash
docker run -d --name course-root alpine:3.22.2 sleep 600
```

**Result**

```text
100d4e39ef7d4e6db6da6e498dd771db16c2397909c3cfa563c06b74db779703
```

**Command**

```bash
P=$(docker inspect -f '{{.State.Pid}}' course-root)
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker run --rm --privileged --pid=host alpine:3.22.2 sh -c "cat /proc/$P/uid_map; ps -o user,pid,args | grep -E '^root +$P '"
```

**Result**

```text
         0          0 4294967295
root     559180 sleep 600
```

**Command**

```bash
docker run --rm alpine:3.22.2 sh -c 'cat /proc/self/attr/current 2>/dev/null || echo "no LSM profile"'
```

**Result**

```text
no LSM profile
```

**What you should see.** By default, Alpine runs as `uid=0(root)`. With `--user 1000:1000`, it runs as ID 1000, which has no name in Alpine's `/etc/passwd`. The process's `uid_map` is `0 0 4294967295`, so the container and host use the same ID; the host process list shows `sleep` as root. The final command reports the active security profile: AppArmor hosts may show `docker-default (enforce)`, while the recorded OrbStack setup has no LSM profile.

### 2. Capabilities: drop all, add back one

<!-- fails-ok -->

**Command**

```bash
docker build -q -t course/nettools:1.0 platform-engineering/0-docker/lab/nettools
```

**Result**

```text
sha256:8938e4f17c07c3d60737f586a367e6aa8661dfcf3b058d742801ff7afe01b932
```

**Command**

```bash
docker run --rm alpine:3.22.2 grep CapEff /proc/self/status
```

**Result**

```text
CapEff:	00000000a80425fb
```

**Command**

```bash
docker run --rm course/nettools:1.0 capsh --decode=00000000a80425fb
```

**Result**

```text
0x00000000a80425fb=cap_chown,cap_dac_override,cap_fowner,cap_fsetid,cap_kill,cap_setgid,cap_setuid,cap_setpcap,cap_net_bind_service,cap_net_raw,cap_sys_chroot,cap_mknod,cap_audit_write,cap_setfcap
```

**Command**

```bash
docker run --rm --cap-drop ALL alpine:3.22.2 sh -c 'grep CapEff /proc/self/status; chown nobody /tmp'
```

**Result**

```text
CapEff:	0000000000000000
chown: /tmp: Operation not permitted
```

**Command**

```bash
docker run --rm --cap-drop ALL --cap-add CHOWN alpine:3.22.2 sh -c 'chown nobody /tmp && echo chown worked'
```

**Result**

```text
chown worked
```

**Command**

```bash
docker run --rm --cap-drop ALL --user 1000 alpine:3.22.2 sh -c 'cat /proc/sys/net/ipv4/ping_group_range /proc/sys/net/ipv4/ip_unprivileged_port_start; ping -c1 -W1 127.0.0.1 | tail -1'
```

**Result**

```text
0	2147483647
0
round-trip min/avg/max = 0.039/0.039/0.039 ms
```

**What you should see.** The default capability mask `00000000a80425fb` decodes to 14 capabilities. Dropping all of them makes `chown` fail; adding only `CHOWN` lets it work again. This demonstrates the approach: remove the defaults and grant only what an app needs. The last command still pings as user 1000 with no capabilities because the container's kernel settings allow it.

### 3. Seccomp: the system call filter

<!-- fails-ok -->

**Command**

```bash
docker info -f '{{.SecurityOptions}}'
```

**Result**

```text
[name=seccomp,profile=builtin name=cgroupns]
```

**Command**

```bash
docker run --rm --user 1000 alpine:3.22.2 unshare -U -r id
```

**Result**

```text
unshare: unshare(0x10000000): Operation not permitted
```

**Command**

```bash
docker run --rm --user 1000 --security-opt seccomp=unconfined alpine:3.22.2 unshare -U -r sh -c 'id; cat /proc/self/uid_map'
```

**Result**

```text
uid=0(root) gid=0(root) groups=0(root)
         0       1000          1
```

**Command**

```bash
cat platform-engineering/0-docker/lab/security/no-chmod.json
```

**Result**

```text
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "syscalls": [
    {
      "names": ["chmod", "fchmod", "fchmodat", "fchmodat2"],
      "action": "SCMP_ACT_ERRNO"
    }
  ]
}
```

**Command**

```bash
docker run --rm --security-opt seccomp=platform-engineering/0-docker/lab/security/no-chmod.json alpine:3.22.2 sh -c 'touch /tmp/f && chmod 600 /tmp/f'
```

**Result**

```text
chmod: /tmp/f: Operation not permitted
```

**What you should see.**

1. `docker info` lists Docker's built-in seccomp profile. Some Linux hosts also list AppArmor.
2. `unshare -U -r` requests a new user namespace. Docker's default profile blocks it here, so the command fails with `Operation not permitted`.
3. With `seccomp=unconfined`, the request succeeds. The process is root inside the new namespace, while `uid_map` maps it to user 1000 outside. Rootless containers and `userns-remap` use this kind of mapping.
4. `no-chmod.json` allows system calls except the listed `chmod` calls. `touch` succeeds, but `chmod` fails. Docker reads the profile from the toolbox and sends it to the engine.

### 4. A read-only root filesystem and no new privileges

<!-- fails-ok -->

**Command**

```bash
docker run --rm --read-only alpine:3.22.2 touch /x
```

**Result**

```text
touch: /x: Read-only file system
```

**Command**

```bash
docker run --rm --read-only --tmpfs /tmp alpine:3.22.2 sh -c 'touch /tmp/x && echo /tmp is writable'
```

**Result**

```text
/tmp is writable
```

**Command**

```bash
docker build -q -t course/setuid:1 -f platform-engineering/0-docker/lab/security/Dockerfile.setuid platform-engineering/0-docker/lab/security
```

**Result**

```text
sha256:06fee83a7b5aac4d4518df673a48efa5cac4b35c465bf0587b4cc17c23c358d6
```

**Command**

```bash
docker run --rm course/setuid:1 suid-python -c 'import os; print("uid", os.getuid(), "euid", os.geteuid())'
```

**Result**

```text
uid 1000 euid 0
```

**Command**

```bash
docker run --rm --security-opt no-new-privileges course/setuid:1 suid-python -c 'import os; print("uid", os.getuid(), "euid", os.geteuid())'
```

**Result**

```text
uid 1000 euid 1000
```

**What you should see.** A read-only root filesystem makes `touch /x` fail. Mounting tmpfs at `/tmp` gives the process a writable location. The `course/setuid:1` image contains Python with the setuid bit set: user 1000 gets effective ID 0 when it runs. With `no-new-privileges`, the setuid bit cannot raise its rights, so the effective ID remains 1000.

### 5. Resource limits stop a container from starving the host

<!-- fails-ok -->

**Command**

```bash
docker run --name course-oom --memory 32m alpine:3.22.2 sh -c 'head -c 100m /dev/zero | tail'
```

**Result**

```text
Killed
```

**Command**

```bash
docker inspect -f 'OOMKilled={{.State.OOMKilled}} exit={{.State.ExitCode}}' course-oom
```

**Result**

```text
OOMKilled=true exit=137
```

**Command**

```bash
docker run --rm --pids-limit 20 alpine:3.22.2 sh -c 'for i in $(seq 1 40); do sleep 5 & done 2>&1 | tail -1'
```

**Result**

```text
sh: can't fork: Resource temporarily unavailable
```

**What you should see.** The command tries to handle 100 MB under a 32 MiB memory limit. The kernel kills it, and Docker records `OOMKilled=true` with exit code `137`. With `--pids-limit 20`, the shell cannot create more processes and prints `can't fork`. These limits help prevent one container from exhausting host resources.

### 6. Scan images with Trivy

**Command**

```bash
trivy image --quiet --scanners vuln --format json nginx:1.28.0-alpine | jq -r '[.Results[].Vulnerabilities[]?.Severity] | group_by(.) | map("\(.[0]) \(length)") | .[]'
```

**Result**

```text
CRITICAL 3
HIGH 64
LOW 40
MEDIUM 91
```

**Command**

```bash
trivy image --quiet --scanners vuln --severity CRITICAL nginx:1.28.0-alpine 2>/dev/null | grep -E '^│ [a-z]' | cut -c1-80 | head -5
```

**Result**

```text
│ nginx:1.28.0-alpine (alpine 3.21.5) │ alpine │        3        │
│ brotli-libs │ CVE-2026-111497 │ CRITICAL │ fixed  │ 1.1.0-r2        
│ libcrypto3  │ CVE-2026-31789  │          │        │ 3.3.5-r0        
│ libssl3     │                 │          │        │                 
```

**Command**

```bash
docker build -q --build-arg VERSION=1.0.0 -t course/hits:1.0.0 platform-engineering/0-docker/lab/app
```

**Result**

```text
sha256:66fcc0e5ff380411fcbeaebba6e04e7216bfba35c22e21a6e98be562473db6c9
```

**Command**

```bash
trivy image --quiet --scanners vuln --format json course/hits:1.0.0 | jq -r '.Results[] | "\(.Target) \(.Type) \((.Vulnerabilities // []) | length) vulnerabilities"'
```

**Result**

```text
hits gobinary 50 vulnerabilities
```

**Command**

```bash
docker build -q --build-arg VERSION=1.0.1 --build-arg GO_IMAGE=golang:1.27.3-alpine3.24 -t course/hits:1.0.1 platform-engineering/0-docker/lab/app
```

**Result**

```text
sha256:955caa33bfc1d735aca9bfcff6c3239b5bd8a4914b6ae083654bafb3348f3047
```

**Command**

```bash
trivy image --quiet --scanners vuln --format json course/hits:1.0.1 | jq -r '.Results[] | "\(.Target) \(.Type) \((.Vulnerabilities // []) | length) vulnerabilities"'
```

**Result**

```text
hits gobinary 1 vulnerabilities
```

**Command**

```bash
trivy image --quiet --scanners vuln --severity CRITICAL --exit-code 1 course/hits:1.0.1 >/dev/null; echo "exit code $?"
```

**Result**

```text
exit code 0
```

**What you should see.** The recorded nginx scan finds vulnerabilities in Alpine packages, including critical ones. The `hits` image has no operating-system packages, but Trivy finds vulnerable Go libraries compiled into its binary. In this run, using Go 1.27.3 instead of 1.25.3 reduces the count from 50 to 1. With `--exit-code 1`, Trivy returns 1 when it finds a vulnerability at the selected severity and 0 otherwise. Counts can change as the database is updated.

### 7. Sign an image and verify it

The registry from module 0.2 holds the image, and cosign signs its digest with a key pair you create. `COSIGN_PASSWORD=` leaves the private key without a password, which is fine for a lab and wrong anywhere else. The two flags switch off the public transparency log, so the signature stays in your registry; cosign 3 prints a warning that these flags will change.

**Command**

```bash
docker run -d --name course-registry --network k8s-lab-toolbox_default -p 127.0.0.1:5555:5000 registry:3.1.2
```

**Result**

```text
eb4ad14fdf4bbc16c8bf0c0725c9c59e526bd1c519280a98681919baba0c39b9
```

**Command**

```bash
docker tag course/hits:1.0.1 localhost:5555/hits:1.0.1 && docker push -q localhost:5555/hits:1.0.1
```

**Result**

```text
localhost:5555/hits:1.0.1
```

**Command**

```bash
K=platform-engineering/0-docker/work/keys; mkdir -p $K
```

**Result**

```text
No terminal output.
```

**Command**

```bash
COSIGN_PASSWORD= cosign generate-key-pair --output-key-prefix $K/cosign 2>&1 | tail -2
```

**Result**

```text
Private key written to platform-engineering/0-docker/work/keys/cosign.key
Public key written to platform-engineering/0-docker/work/keys/cosign.pub
```

**Command**

```bash
D=$(curl -s -I -H 'Accept: application/vnd.oci.image.index.v1+json' http://localhost:5555/v2/hits/manifests/1.0.1 | tr -d '\r' | awk '/Docker-Content-Digest/ {print $2}'); echo $D
```

**Result**

```text
sha256:955caa33bfc1d735aca9bfcff6c3239b5bd8a4914b6ae083654bafb3348f3047
```

**Command**

```bash
COSIGN_PASSWORD= cosign sign --yes --key $K/cosign.key --use-signing-config=false --tlog-upload=false localhost:5555/hits@$D 2>&1 | grep -v deprecated
```

**Result**

```text
Pushing signature to: localhost:5555/hits
Signing artifact...
```

**Command**

```bash
cosign verify --key $K/cosign.pub --insecure-ignore-tlog localhost:5555/hits@$D 2>/dev/null | jq -r '.[0].critical.image."docker-manifest-digest"'
```

**Result**

```text
sha256:955caa33bfc1d735aca9bfcff6c3239b5bd8a4914b6ae083654bafb3348f3047
```

**Command**

```bash
docker build -q --build-arg VERSION=6.6.6 -t localhost:5555/hits:1.0.1 platform-engineering/0-docker/lab/app && docker push -q localhost:5555/hits:1.0.1
```

**Result**

```text
sha256:125d986d7322059f846c2d3609a5c60d27556cfb1f37752d18871b20a5330ed1
localhost:5555/hits:1.0.1
```

**Command**

```bash
cosign verify --key $K/cosign.pub --insecure-ignore-tlog localhost:5555/hits:1.0.1 2>&1 | tail -1
```

**Result**

```text
error during command execution: no signatures found
```

**What you should see.** cosign creates a private key, `cosign.key`, and a public key, `cosign.pub`. It stores the signature in the registry next to the image digest. Verification reports the signed digest, which matches `$D`. After the tag is moved to another image, verification of that tag fails because the new digest has no signature. A deploy that verifies the digest before starting will reject it.

### 8. Secrets in Compose

<!-- fails-ok -->

**Command**

```bash
cp -r platform-engineering/0-docker/lab/security platform-engineering/0-docker/work/secrets
```

**Result**

```text
No terminal output.
```

**Command**

```bash
echo 's3cret-from-file' > platform-engineering/0-docker/work/secrets/db_password.txt
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/secrets/compose.yaml up -d 2>&1 | grep -c Started
```

**Result**

```text
2
```

**Command**

```bash
docker inspect -f '{{range .Config.Env}}{{println .}}{{end}}' course-secrets-env-way-1 | grep PASSWORD
```

**Result**

```text
DB_PASSWORD=s3cret-from-env
```

**Command**

```bash
docker inspect -f '{{range .Config.Env}}{{println .}}{{end}}' course-secrets-secret-way-1 | grep -c PASSWORD
```

**Result**

```text
0
```

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/secrets/compose.yaml exec secret-way sh -c 'ls -l /run/secrets; cat /run/secrets/db_password'
```

**Result**

```text
total 4
-rw-rw-rw-    1 root     root            17 Nov 21 19:22 db_password
s3cret-from-file
```

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/secrets/compose.yaml down 2>&1 | grep -c Removed
```

**Result**

```text
3
```

**What you should see.** `docker inspect` displays the password set in the environment. The service using a Compose secret has no password in its container configuration; it reads `/run/secrets/db_password`, mounted from the file on the host. Keep that source file out of Git and the image. In production, a secret manager can provide it at deploy time.

## Tasks

### Task 0.6.1: harden a running container

**Command**

```bash
./lab.sh task setup 0.6.1
```

**Result**

```text
== setup task 0.6.1
Image course/hits:1.0.0 is ready. No container course-task-hard exists.
```

> Run `course-task-hard` from `course/hits:1.0.0`, built by setup, with: a read-only root filesystem, all capabilities dropped, `no-new-privileges`, a memory limit of 64 MiB, a limit of 50 processes, and its port 8000 published on port 8897. The app must still answer on `/healthz`.

<details>
<summary>Solution</summary>

The app writes nothing and needs no capability, so every flag applies without a tmpfs.

**Command**

```bash
docker run -d --name course-task-hard --read-only --cap-drop ALL --security-opt no-new-privileges --memory 64m --pids-limit 50 -p 8897:8000 course/hits:1.0.0
```

**Result**

```text
31cb01e8a17a32d5bdcb3380d4ed4bab7b9bb210f085c9c8da4a9af2e26dcc53
```

**Command**

```bash
curl -s --retry 5 --retry-all-errors --retry-delay 1 http://host.docker.internal:8897/healthz
```

**Result**

```text
ok
```

</details>

**Command**

```bash
./lab.sh task check 0.6.1
```

**Result**

```text
== check task 0.6.1
  PASS  course-task-hard runs course/hits:1.0.0
  PASS  its root filesystem is read-only
  PASS  it drops all capabilities
  PASS  it sets no-new-privileges
  PASS  its memory limit is 64 MiB
  PASS  its process limit is 50
  PASS  port 8897 answers ok on /healthz
== task 0.6.1: 7 passed, 0 failed
```

### Task 0.6.2: fail a build on critical vulnerabilities

**Command**

```bash
./lab.sh task setup 0.6.2
```

**Result**

```text
== setup task 0.6.2
Write platform-engineering/0-docker/work/task-0.6.2/gate.sh. Run this task in the toolbox, which has trivy.
```

> Write a script `platform-engineering/0-docker/work/task-0.6.2/gate.sh` that takes an image name as its only argument, scans it with Trivy, and exits with code 1 when the image has at least one CRITICAL vulnerability, and with 0 otherwise. Check it against `nginx:1.28.0-alpine` and `course/hits:1.0.1`.

<details>
<summary>Solution</summary>

Trivy's `--exit-code` and `--severity` do the work.

**Command**

```bash
printf '#!/bin/sh\nexec trivy image --quiet --scanners vuln --severity CRITICAL --exit-code 1 "$1"\n' > platform-engineering/0-docker/work/task-0.6.2/gate.sh
```

**Result**

```text
No terminal output.
```

**Command**

```bash
chmod +x platform-engineering/0-docker/work/task-0.6.2/gate.sh
```

**Result**

```text
No terminal output.
```

**Command**

```bash
platform-engineering/0-docker/work/task-0.6.2/gate.sh nginx:1.28.0-alpine >/dev/null; echo "exit code $?"
```

**Result**

```text
exit code 1
```

**Command**

```bash
platform-engineering/0-docker/work/task-0.6.2/gate.sh course/hits:1.0.1 >/dev/null; echo "exit code $?"
```

**Result**

```text
exit code 0
```

</details>

**Command**

```bash
./lab.sh task check 0.6.2
```

**Result**

```text
== check task 0.6.2
  PASS  gate.sh exists and is executable
  PASS  gate.sh nginx:1.28.0-alpine exits 1 (it has CRITICAL vulnerabilities)
  PASS  gate.sh course/hits:1.0.1 exits 0
  PASS  gate.sh calls trivy
== task 0.6.2: 4 passed, 0 failed
```

### Task 0.6.3: a password as a Compose secret

**Command**

```bash
./lab.sh task setup 0.6.3
```

**Result**

```text
== setup task 0.6.3
Project course-task-secret runs from platform-engineering/0-docker/work/task-0.6.3 with the token in its environment.
```

> The project in `platform-engineering/0-docker/work/task-0.6.3` passes `API_TOKEN` to its service `app` as an environment variable. Change it so the token reaches the container only as the file `/run/secrets/api_token`, read from `token.txt` next to `compose.yaml`, with nothing about the token in the container's configuration, and start the project.

<details>
<summary>Solution</summary>

A top-level `secrets:` entry with `file: ./token.txt`, and `secrets: [api_token]` on the service instead of the environment variable.

**Command**

```bash
cp platform-engineering/0-docker/work/task-0.6.3/solution.yaml platform-engineering/0-docker/work/task-0.6.3/compose.yaml
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/task-0.6.3/compose.yaml up -d 2>&1 | tail -1
```

**Result**

```text
 Container course-task-secret-app-1 Started 
```

</details>

**Command**

```bash
./lab.sh task check 0.6.3
```

**Result**

```text
== check task 0.6.3
  PASS  course-task-secret's app runs
  PASS  the container's configuration holds no API_TOKEN
  PASS  /run/secrets/api_token holds the token
== task 0.6.3: 3 passed, 0 failed
```

## Investigate

1. Step 2 showed that root without `CAP_CHOWN` fails to change a file's owner. Which capability does an app that binds port 443 need inside a Docker container, and why?
2. A teammate wants to run `docker run --privileged` "to make a monitoring agent work". Name three of the layers from this module that `--privileged` switches off.
3. Trivy reported vulnerabilities in a `scratch` image in step 6. Where did they come from, and what fixed most of them?
4. Why does step 7 verify `localhost:5555/hits@$D` successfully while `localhost:5555/hits:1.0.1` fails, although both named the same image when you signed it?

<details>
<summary>Answers</summary>

1. None. Docker sets `net.ipv4.ip_unprivileged_port_start=0` in every container, so any user may listen on any port, and `CAP_NET_BIND_SERVICE` only matters on a host or a runtime that keeps the old limit of 1024.
2. `--privileged` gives the container every capability, turns seccomp and the AppArmor or SELinux profile off, and gives it access to the host's devices. It's the flag the debug container in module 0.5 uses on purpose, and a regular workload almost never needs it; a monitoring agent usually needs one or two capabilities, such as `CAP_SYS_PTRACE`, and read-only mounts.
3. From Go's standard library, which the compiler links into the binary. Trivy reads the module and version information Go stores in every binary. Building with a newer Go toolchain, 1.27.3 instead of 1.25.3, fixed most of them, without one line of the app's code changing.
4. The signature covers a digest, not a tag. `@$D` still names the signed digest. The tag `1.0.1` moved to the new image when someone pushed under it, and the new digest has no signature. Deploy files that pin digests and verify them close that gap.

</details>

## Clean up

**Command**

```bash
./lab.sh reset docker
```

**Result**

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

This removes the containers, registry, course images, key pair and work folder, including the secrets project. Trivy's vulnerability database remains in the toolbox's home volume at `~/.cache/trivy`. Remove that directory from the toolbox if you need to free its roughly 1.7 GB.
