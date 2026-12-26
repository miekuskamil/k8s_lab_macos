# Module 0.8: capstone, a hardened app in Compose

> New to a term here, like internal network, YAML anchor or digest pinning? The [glossary](../glossary.md#docker-and-compose) explains every term in this course.

**Before this module:** modules [0.2](02-building-images.md) to [0.7](07-debugging.md) of this track. No cluster needed.

**You need:** the toolbox shell, in the repo folder. Docker downloads `nginxinc/nginx-unprivileged:1.31.7-alpine3.24` and `redis:8.10.2-alpine3.23`, about 30 MB together, and the Go image from module 0.6 if it's missing.

Earlier modules handled image size, startup order, storage, networking and permissions separately. A real service needs these controls together. This capstone runs the `hits` app, nginx and Redis as one Compose project. You will scan and sign the images, deploy them by digest, isolate Redis on an internal network, and set each container to run as a non-root user with a read-only filesystem, no capabilities and resource limits. The final steps check these settings from Docker's view.

Time: about 45 minutes. Adds three containers, under 30 MiB, and a registry.

**Command**

```bash
./lab.sh reset docker
```

**Result**

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

## Concept: two networks, one way in

Start by identifying which services need to communicate. The client needs the proxy, the proxy needs the API, and the API needs Redis. Redis is placed on its own `internal` network named `back`, which provides no route to outside networks. The API joins `front` and `back`; the proxy joins only `front`; only the proxy publishes a port. As a result, the proxy cannot resolve Redis or reach its network.

![The capstone: proxy and API on front, API and Redis on the internal back network, one published port](../../docs/diagrams/chapters/0.8-capstone.svg)

1. The client calls host port 8889. Docker forwards the request to port 8080 on the proxy in `front`.
2. The proxy runs as user 101, resolves `api` through Docker DNS and forwards the request.
3. The API runs as user 65532 and connects to Redis on `back`.
4. Redis runs as user 999 and writes to its volume. It has no published port or route to an external network.

## Concept: a deploy pins what the pipeline checked

Each image is built, scanned for critical vulnerabilities, pushed to the registry and signed by digest. The deploy file uses that digest instead of a movable tag. Before Compose starts, the verify step checks the signature. This connects the image that passed the scan to the image that runs. The digests are in `.env`, so releases can use different image versions without changing `compose.yaml`.

![From build to run: scan, push, sign, pin the digest in .env, verify, then compose up](../../docs/diagrams/chapters/0.8-pipeline.svg)

1. Build the API with the current Go toolchain and update the proxy's packages.
2. Scan the images and check that they pass the CRITICAL gate.
3. Push them to the registry and sign their digests with cosign.
4. Put the digests in `.env`, verify the signatures and start the project.

## The bigger picture: the same checklist in Kubernetes

Kubernetes has equivalents for these controls. A NetworkPolicy can limit which pods communicate. A pod's `securityContext` can require a non-root user, a read-only filesystem, dropped capabilities and no privilege escalation. Resource limits constrain CPU and memory. An admission policy, such as Kyverno's image verification (module [2.7](../2-observability/07-kyverno-policy-as-code.md)), can reject unsigned images. Track [4](../4-security/04-hardening-workloads.md) applies these controls to a cluster.

## Why this way

**Why a YAML anchor for the hardening?** `x-hardened: &hardened` defines shared settings once, and `<<: *hardened` adds them to each service. This reduces repeated configuration and makes it easier to apply the same settings to another service.

**Why upgrade packages in the proxy's Dockerfile?** A recent base image can still include packages with known fixes, as module 0.6 showed. `apk upgrade` applies available updates during the build. The trade-off is that builds on different days can produce different images, so scan and sign the resulting image.

**Why does Redis run as `999:1000` explicitly?** The official image normally starts as root and then switches to the `redis` user, which needs `CAP_SETUID` and `CAP_SETGID`. With all capabilities dropped, setting the user directly avoids that switch.

**Why `restart: unless-stopped` everywhere?** Docker restarts a container after an unexpected exit, but leaves it stopped when you stopped it intentionally, including after a Docker restart.

## Do it

### 1. Build, scan and gate

**Command**

```bash
C=platform-engineering/0-docker/work/capstone
```

**Result**

```text
No terminal output.
```

**Command**

```bash
mkdir -p platform-engineering/0-docker/work && cp -r platform-engineering/0-docker/lab/capstone $C
```

**Result**

```text
No terminal output.
```

**Command**

```bash
cat $C/compose.yaml | sed -n '/^x-hardened/,/^services/p'
```

**Result**

```text
x-hardened: &hardened
  read_only: true
  cap_drop: [ALL]
  security_opt: [no-new-privileges:true]
  restart: unless-stopped

services:
```

**Command**

```bash
docker build -q --build-arg VERSION=2.0.0 --build-arg GO_IMAGE=golang:1.27.3-alpine3.24 -t localhost:5555/hits:2.0.0 platform-engineering/0-docker/lab/app
```

**Result**

```text
sha256:20ca420258a76f51f1b0a76210fa4859aaa0df40eb63f8d28df6f91468d1bf1b
```

**Command**

```bash
docker build -q -t localhost:5555/proxy:1.0.0 $C/proxy
```

**Result**

```text
sha256:a23fa5d71731f904cd736d03c9c415f79ac8a4279a6413c8bc0f90de834568e1
```

**Command**

```bash
trivy image --quiet --scanners vuln --severity CRITICAL --exit-code 1 nginxinc/nginx-unprivileged:1.31.7-alpine3.24 >/dev/null; echo "base proxy image: exit code $?"
```

**Result**

```text
base proxy image: exit code 1
```

**Command**

```bash
for i in localhost:5555/hits:2.0.0 localhost:5555/proxy:1.0.0 redis:8.10.2-alpine3.23; do trivy image --quiet --scanners vuln --severity CRITICAL --exit-code 1 $i >/dev/null; echo "$i: exit code $?"; done
```

**Result**

```text
localhost:5555/hits:2.0.0: exit code 0
localhost:5555/proxy:1.0.0: exit code 0
redis:8.10.2-alpine3.23: exit code 0
```

**What you should see.** The base nginx image returns exit code `1` because the recorded scan finds a critical vulnerability with a fix available. The proxy built with `apk upgrade`, the API built with Go 1.27.3 and Redis pass the gate in this run. Scan results can change; if your scan fails, use its report to find the affected package and rebuild with an available fix.

### 2. Push, sign and pin the digests

**Command**

```bash
docker run -d --name course-registry --network k8s-lab-toolbox_default -p 127.0.0.1:5555:5000 registry:3.1.2
```

**Result**

```text
21c2cc21c98f4bb4f658aafbbfeabbea25e593ecc14a5bb20bdc8e0d6e3fc39f
```

**Command**

```bash
sleep 2; docker push -q localhost:5555/hits:2.0.0 && docker push -q localhost:5555/proxy:1.0.0
```

**Result**

```text
localhost:5555/hits:2.0.0
localhost:5555/proxy:1.0.0
```

**Command**

```bash
digest() { curl -s -I -H 'Accept: application/vnd.oci.image.index.v1+json' http://localhost:5555/v2/$1/manifests/$2 | tr -d '\r' | awk '/Docker-Content-Digest/ {print $2}'; }
```

**Result**

```text
No terminal output.
```

**Command**

```bash
printf 'API_IMAGE=localhost:5555/hits@%s\nPROXY_IMAGE=localhost:5555/proxy@%s\n' $(digest hits 2.0.0) $(digest proxy 1.0.0) > $C/.env; cat $C/.env
```

**Result**

```text
API_IMAGE=localhost:5555/hits@sha256:20ca420258a76f51f1b0a76210fa4859aaa0df40eb63f8d28df6f91468d1bf1b
PROXY_IMAGE=localhost:5555/proxy@sha256:a23fa5d71731f904cd736d03c9c415f79ac8a4279a6413c8bc0f90de834568e1
```

**Command**

```bash
COSIGN_PASSWORD= cosign generate-key-pair --output-key-prefix $C/cosign 2>&1 | tail -1
```

**Result**

```text
Public key written to platform-engineering/0-docker/work/capstone/cosign.pub
```

**Command**

```bash
for i in $(cut -d= -f2 $C/.env); do COSIGN_PASSWORD= cosign sign --yes --key $C/cosign.key --use-signing-config=false --tlog-upload=false $i 2>&1 | grep -c Pushing; done
```

**Result**

```text
1
1
```

**What you should see.** Both images are in the registry. `.env` uses a digest for each, and cosign stores one signature per digest. The deploy no longer depends on the `2.0.0` and `1.0.0` tags.

### 3. Verify, then start

**Command**

```bash
verify() { for i in $(cut -d= -f2 $C/.env); do cosign verify --key $C/cosign.pub --insecure-ignore-tlog $i >/dev/null 2>&1 || { echo "NOT SIGNED: $i"; return 1; }; done; echo "all images signed"; }
```

**Result**

```text
No terminal output.
```

**Command**

```bash
verify && docker compose -f $C/compose.yaml up -d --wait 2>&1 | grep Healthy
```

**Result**

```text
all images signed
 Container course-capstone-redis-1 Healthy 
 Container course-capstone-api-1 Healthy 
 Container course-capstone-api-1 Healthy 
 Container course-capstone-redis-1 Healthy 
 Container course-capstone-proxy-1 Healthy 
```

**Command**

```bash
docker compose -f $C/compose.yaml ps --format 'table {{.Service}}\t{{.Image}}\t{{.Status}}' | cut -c1-110
```

**Result**

```text
SERVICE   IMAGE                                                                                          STATU
api       localhost:5555/hits@sha256:20ca420258a76f51f1b0a76210fa4859aaa0df40eb63f8d28df6f91468d1bf1b    Up 7 
proxy     localhost:5555/proxy@sha256:a23fa5d71731f904cd736d03c9c415f79ac8a4279a6413c8bc0f90de834568e1   Up 5 
redis     redis:8.10.2-alpine3.23                                                                        Up 10
```

**Command**

```bash
for i in 1 2 3; do curl -s http://host.docker.internal:8889/; done
```

**Result**

```text
hello from b92adf0cf660, visit 1, version 2.0.0
hello from b92adf0cf660, visit 2, version 2.0.0
hello from b92adf0cf660, visit 3, version 2.0.0
```

**What you should see.** `verify` checks every digest in `.env`; Compose starts only if all images have valid signatures. Compose waits for Redis, then the API, before starting the proxy. The command returns after all three are healthy. The image column shows digests, and requests through nginx share the Redis counter.

### 4. Prove the hardening from the outside

<!-- fails-ok -->

**Command**

```bash
for c in proxy api redis; do docker inspect -f "$c user={{.Config.User}} read_only={{.HostConfig.ReadonlyRootfs}} cap_drop={{.HostConfig.CapDrop}} {{.HostConfig.SecurityOpt}} memory={{.HostConfig.Memory}} pids={{.HostConfig.PidsLimit}}" course-capstone-$c-1; done
```

**Result**

```text
proxy user=101 read_only=true cap_drop=[ALL] [no-new-privileges:true] memory=67108864 pids=100
api user=65532:65532 read_only=true cap_drop=[ALL] [no-new-privileges:true] memory=67108864 pids=50
redis user=999:1000 read_only=true cap_drop=[ALL] [no-new-privileges:true] memory=134217728 pids=50
```

**Command**

```bash
docker compose -f $C/compose.yaml exec api /hits healthcheck
```

**Result**

```text
healthy
```

**Command**

```bash
docker compose -f $C/compose.yaml exec proxy sh -c 'id; touch /etc/x'
```

**Result**

```text
uid=101(nginx) gid=101(nginx) groups=101(nginx)
touch: /etc/x: Read-only file system
```

**What you should see.** Docker reports non-root users `101`, `65532` and `999:1000`, read-only root filesystems, no capabilities, `no-new-privileges:true` and memory and process limits. The proxy shell confirms user `nginx`; writing to `/etc` fails. nginx can still use its temporary filesystem at `/tmp`.

### 5. Prove the network design

<!-- fails-ok -->

**Command**

```bash
docker network inspect course-capstone_back -f 'internal={{.Internal}}'
```

**Result**

```text
internal=true
```

**Command**

```bash
docker compose -f $C/compose.yaml exec redis sh -c 'wget -q -T 3 -O /dev/null http://example.com; echo "exit code $?"'
```

**Result**

```text
wget: bad address 'example.com'
exit code 1
```

**Command**

```bash
docker compose -f $C/compose.yaml exec proxy sh -c 'getent hosts redis || echo "redis: no such name"'
```

**Result**

```text
redis: no such name
```

**Command**

```bash
docker compose -f $C/compose.yaml exec api /hits healthcheck
```

**Result**

```text
healthy
```

**Command**

```bash
docker compose -f $C/compose.yaml ps --format '{{.Service}} {{.Ports}}'
```

**Result**

```text
api 8000/tcp
proxy 0.0.0.0:8889->8080/tcp, [::]:8889->8080/tcp
redis 6379/tcp
```

**What you should see.** The `back` network is internal. Redis cannot resolve `example.com` because Docker DNS does not forward outside names for this network, and there is no route out. The proxy cannot resolve `redis` because it is not attached to `back`. The API is on both networks and can reach Redis. Only the proxy publishes a port.

### 6. Survive a crash and keep the data

**Command**

```bash
docker compose -f $C/compose.yaml kill api 2>&1 | grep -c Killed
```

**Result**

```text
1
```

**Command**

```bash
sleep 1; docker compose -f $C/compose.yaml ps -a --format '{{.Service}} {{.Status}}' | grep api
```

**Result**

```text
api Exited (137) 1 second ago
```

**Command**

```bash
docker compose -f $C/compose.yaml up -d --wait 2>&1 | grep -c Healthy; curl -s http://host.docker.internal:8889/
```

**Result**

```text
5
hello from b92adf0cf660, visit 4, version 2.0.0
```

**Command**

```bash
docker compose -f $C/compose.yaml down 2>&1 | grep -c Removed
```

**Result**

```text
5
```

**What you should see.** `kill` sends SIGKILL. Docker treats this as an intentional stop, so `unless-stopped` leaves the API at `Exited (137)`. The proxy remains up but cannot serve the app. Running `up --wait` starts the API again, and the counter continues because Redis stored it in its volume. A process that exits without a Docker stop is restarted by the policy.

## Tasks

### Task 0.8.1: add a hardened worker

**Command**

```bash
./lab.sh task setup 0.8.1
```

**Result**

```text
== setup task 0.8.1
api Up 7 seconds (healthy)
proxy Up 5 seconds (healthy)
redis Up 10 seconds (healthy)
```

> The capstone runs from `platform-engineering/0-docker/work/capstone`. Add a service `worker` from `alpine:3.22.2` with the command `sleep 3600`, on the `back` network only, running as user `1000:1000`, with every hardening setting the other services share and a memory limit of 32 MiB, and start it.

<details>
<summary>Solution</summary>

The anchor brings the shared settings, so the service needs only its own lines.

**Command**

```bash
cat platform-engineering/0-docker/work/capstone/worker.yaml
```

**Result**

```text
services:
  worker:
    image: alpine:3.22.2
    user: "1000:1000"
    command: ["sleep", "3600"]
    read_only: true
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
    restart: unless-stopped
    networks: [back]
    mem_limit: 32m
```

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/capstone/compose.yaml -f platform-engineering/0-docker/work/capstone/worker.yaml up -d worker 2>&1 | tail -1
```

**Result**

```text
 Container course-capstone-worker-1 Started 
```

Setup leaves the service in `worker.yaml`, an override file that Compose merges into `compose.yaml`, so that `task solve` has something to apply. An anchor from `compose.yaml` doesn't reach into another file, so the override spells the hardening out; written into `compose.yaml` itself, `<<: *hardened` covers it.

</details>

**Command**

```bash
./lab.sh task check 0.8.1
```

**Result**

```text
== check task 0.8.1
  PASS  the worker runs alpine:3.22.2 sleep 3600
  PASS  it runs as 1000:1000
  PASS  it is hardened like the others
  PASS  it sits on the back network only
  PASS  its memory limit is 32 MiB
== task 0.8.1: 5 passed, 0 failed
```

### Task 0.8.2: find the gap

**Command**

```bash
./lab.sh task setup 0.8.2
```

**Result**

```text
== setup task 0.8.2
api Up 2 seconds (healthy)
proxy Up 11 seconds (healthy)
redis Up 5 seconds (healthy)
```

> Someone changed the capstone in `platform-engineering/0-docker/work/capstone` "to fix a bug", and now it runs with less protection than before. Find what weakened, restore the hardening on every service, and start the project again so that it still answers on port 8889.

<details>
<summary>Solution</summary>

`docker inspect` of each container shows the API without `read_only`, with `NET_RAW` added back and running as root, and Redis on `front` as well as `back`. The copy of the original file restores everything.

**Command**

```bash
for c in proxy api redis; do docker inspect -f "$c user={{.Config.User}} ro={{.HostConfig.ReadonlyRootfs}} add={{.HostConfig.CapAdd}} nets={{len .NetworkSettings.Networks}}" course-capstone-$c-1; done
```

**Result**

```text
proxy user=101 ro=true add=[] nets=1
api user=0 ro=false add=[CAP_NET_RAW] nets=2
redis user=999:1000 ro=true add=[] nets=2
```

**Command**

```bash
cp platform-engineering/0-docker/lab/capstone/compose.yaml platform-engineering/0-docker/work/capstone/compose.yaml
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/capstone/compose.yaml up -d --wait 2>&1 | tail -1
```

**Result**

```text
 Container course-capstone-api-1 Healthy 
```

</details>

**Command**

```bash
./lab.sh task check 0.8.2
```

**Result**

```text
== check task 0.8.2
  PASS  proxy is hardened
  PASS  api is hardened
  PASS  redis is hardened
  PASS  redis sits on the back network only
  PASS  port 8889 answers with a visit counter
== task 0.8.2: 5 passed, 0 failed
```

### Task 0.8.3: release a new API version the safe way

**Command**

```bash
./lab.sh task setup 0.8.3
```

**Result**

```text
== setup task 0.8.3
The capstone runs version 2.0.0. Its key pair is /Users/test/Documents/Claude Projects/k8s_lab_macos/.claude/worktrees/agent-ac684da5c5550b56f/platform-engineering/0-docker/work/capstone/cosign.key and cosign.pub.
```

> Release API version `2.0.1`: build it from `platform-engineering/0-docker/lab/app` with Go 1.27.3, pass the CRITICAL scan, push it as `localhost:5555/hits:2.0.1`, sign its digest with the capstone's key `platform-engineering/0-docker/work/capstone/cosign.key`, pin that digest in the capstone's `.env`, and redeploy, so the running API reports version 2.0.1.

<details>
<summary>Solution</summary>

The same four steps as the module, for one image.

**Command**

```bash
C=platform-engineering/0-docker/work/capstone
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker build -q --build-arg VERSION=2.0.1 --build-arg GO_IMAGE=golang:1.27.3-alpine3.24 -t localhost:5555/hits:2.0.1 platform-engineering/0-docker/lab/app
```

**Result**

```text
sha256:7de261b3810001355a72ff47a91080e6771449df341917388df4b923e6e02813
```

**Command**

```bash
trivy image --quiet --scanners vuln --severity CRITICAL --exit-code 1 localhost:5555/hits:2.0.1 >/dev/null && docker push -q localhost:5555/hits:2.0.1
```

**Result**

```text
localhost:5555/hits:2.0.1
```

**Command**

```bash
D=$(curl -s -I -H 'Accept: application/vnd.oci.image.index.v1+json' http://localhost:5555/v2/hits/manifests/2.0.1 | tr -d '\r' | awk '/Docker-Content-Digest/ {print $2}')
```

**Result**

```text
No terminal output.
```

**Command**

```bash
COSIGN_PASSWORD= cosign sign --yes --key $C/cosign.key --use-signing-config=false --tlog-upload=false localhost:5555/hits@$D 2>&1 | grep Pushing
```

**Result**

```text
Pushing signature to: localhost:5555/hits
```

**Command**

```bash
perl -pi -e "s#^API_IMAGE=.*#API_IMAGE=localhost:5555/hits\@$D#" $C/.env
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker compose -f $C/compose.yaml up -d --wait 2>&1 | tail -1
```

**Result**

```text
 Container course-capstone-redis-1 Healthy 
```

**Command**

```bash
curl -s http://host.docker.internal:8889/
```

**Result**

```text
hello from 566cc32565b6, visit 1, version 2.0.1
```

</details>

**Command**

```bash
./lab.sh task check 0.8.3
```

**Result**

```text
== check task 0.8.3
  PASS  the registry holds hits:2.0.1
  PASS  .env pins hits@ that digest
  PASS  the digest carries a signature from the capstone's key
  PASS  the running api uses that digest
  PASS  the proxy answers with version 2.0.1
== task 0.8.3: 5 passed, 0 failed
```

## Investigate

1. A teammate wants Redis reachable from their laptop for debugging and adds `ports: ["6379:6379"]` to it. What does that do on an internal network, and what's the safer way to look at the data?
2. Why does the proxy's health check call nginx's own `/healthz` instead of the API's?
3. The registry loses the signature of the API's digest. What happens at the next deploy, and what does the running project do meanwhile?
4. Which single setting of this capstone would you drop first if an app broke under it, and how would you find out which one broke it?

<details>
<summary>Answers</summary>

1. Docker publishes no ports for a container that sits only on an internal network, so the line has no effect there, and attaching Redis to `front` to make it work would undo the design. Use `docker compose exec redis redis-cli` instead, which runs inside the container and needs no port at all.
2. The proxy's check should say whether nginx itself works. If it called the API, a slow API would mark the proxy unhealthy too, and anything that restarts unhealthy containers would restart the healthy part. Each service checks only itself, and `depends_on` with `service_healthy` handles the order.
3. `verify` fails with `NOT SIGNED` and stops before `docker compose up`, so nothing changes; the running containers keep running, because Docker checks no signatures at run time. The fix is to sign the digest again from the build that produced it, not to skip the check.
4. None blindly: read the app's error first, as in module 0.7. `Read-only file system` points at `read_only` and calls for a tmpfs or a volume at that path, `Operation not permitted` on a privileged action points at a capability to add back by name, and an OOM kill points at the memory limit. Change one setting at a time and keep the rest.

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

This removes the project, its volume and networks, the registry and signed images, the key pair and images built here. Base images remain; remove them by name with `docker image rm` when you finish the track.
