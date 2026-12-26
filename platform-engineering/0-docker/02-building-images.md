# Module 0.2: building images

> New to a term here, like build context, build cache or digest? The [glossary](../glossary.md#docker-and-compose) explains every term in this course.

**Before this module:** [module 0.1](01-containers-and-images.md), for images and layers. No cluster needed.

**You need:** the toolbox shell, in the repo folder. Docker downloads `golang:1.25.3-alpine3.22` (about 80 MB, 320 MB unpacked) and `registry:3.1.2` (about 20 MB) the first time.

Module 0.1 showed how to run an image. Here you will build one for the course's `hits` app. A Dockerfile controls how much work a rebuild repeats, how much data each node downloads, and whether a later deploy uses the image you tested. First, build the app in one stage and observe a 435 MB image. Then separate building from running: the final image is about 8 MB and has no shell. Last, push it to a registry and use its digest to identify the exact image.

Time: about 45 minutes. Adds a registry and two small containers, under 30 MiB together.

**Command**

```bash
./lab.sh reset docker
```

**Result**

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

## Concept: the build cache reuses every step up to the first change

A Dockerfile gives the builder a sequence of steps. BuildKit saves the result of each step in a cache, so it can reuse work on the next build. Before running a step, it checks the instruction, the layer below it and, for `COPY`, the checksums of the copied files. If these inputs match an earlier build, BuildKit prints `CACHED`. If one step changes, that step and every later step run again because each later layer depends on the one before it.

This is why the order of steps matters. Put work that changes rarely, such as installing packages or downloading dependencies, before the code that changes often. The app's Dockerfile copies `go.mod` and downloads dependencies before copying its source. In the lab, changing `main.go` reruns the copy and compile steps but leaves the dependency download cached.

![The build cache: steps above the first change come from the cache, the changed step and everything below it run again](../../docs/diagrams/chapters/0.2-build-cache.svg)

Follow one code change through the app's build:

1. The `docker` command sends the build context, the folder you name, to BuildKit, which skips what `.dockerignore` lists.
2. `FROM`, `WORKDIR`, `COPY go.mod` and `RUN go mod download` match their cache keys, so BuildKit reuses their layers.
3. `COPY *.go` sees a new checksum for `main.go`, so its key changes and the step runs.
4. `go build` runs again because the layer below it changed, and so does every step after it.

## Concept: multi-stage builds ship only what runs

Building the app needs the Go compiler, its standard library and the source code, about 430 MB. Running it needs only a static binary of about 8 MB. A one-stage Dockerfile puts both sets of files in the image. Nodes then download files the app does not need, and scanners report problems in tools that are not used at run time.

A multi-stage Dockerfile uses more than one `FROM`. The `build` stage uses the Go image to compile the program. The final stage starts from `scratch`, an empty image, and `COPY --from=build` brings in only the binary. The compiler and source stay in the builder; they are not included in the image that runs.

![A multi-stage build: the build stage compiles, the final stage receives only the binary](../../docs/diagrams/chapters/0.2-multi-stage.svg)

1. The build stage uses the Go image and copies in the module file and source.
2. `CGO_ENABLED=0` builds a static binary that does not need a C library at run time.
3. The final stage starts from `scratch` and receives only `/out/hits`.
4. The final image sets a numeric non-root user, a health check and the entrypoint. In the lab it is about 8 MB.

An image with no shell has one more effect: `docker exec ... sh` has nothing to run, which closes the most common door an attacker uses after breaking into an app. Module 0.7 shows how to debug such a container anyway.

## Concept: a tag is a name, a digest is the content

A tag such as `hits:1.0.0` is a name that can be moved to another image by a later push. A machine that pulls the tag later may therefore get different bytes. A digest is a hash of the image manifest, which lists the image's layers. A change to the image changes its digest. In the lab, the tag moves to version `1.0.1`, while the saved digest still starts version `1.0.0`. Use tags as readable labels; use digests when a deploy must select exact bytes.

## The bigger picture: images as a supply chain

An image depends on its base image and the software added during the build. Smaller final images contain less software to update, while repeatable builds, scans and signatures help teams check what they deploy. Module 0.6 scans and signs an image; the digest makes the signature refer to exact bytes. Kubernetes uses the same image, so keeping it small also reduces the data nodes download when starting pods.

## Why this way

**Why copy `go.mod` before the code?** The dependency list usually changes less often than the source. Copying it first lets BuildKit reuse the download step after a source edit. This app uses only Go's standard library, so the step is quick here; projects with external dependencies can save much more time.

**Why `scratch` and not Alpine for the final stage?** This static binary needs no operating-system files. Leaving them out reduces what needs patching and what an attacker could use, but also means there is no shell for debugging. An app that needs certificates or time-zone data must copy them in or use a base image that provides them.

**Why a numeric user like `65532`?** `scratch` has no `/etc/passwd` file to map a name to an ID. A numeric ID works without that file, and Kubernetes can check that it is not root.

**Why run a registry in the lab?** The registry lets you push an image and read the digest that identifies it there. It runs next to the toolbox, so both can reach it at `localhost:5555`.

## Do it

### 1. Copy the app and build it the naive way

The source app is in `platform-engineering/0-docker/lab/app`. These steps copy it into the work folder so you can edit it without changing the course files. The `steps` function shortens BuildKit's output to one line per build step, showing whether it was cached or how long it ran.

**Command**

```bash
mkdir -p platform-engineering/0-docker/work && cp -r platform-engineering/0-docker/lab/app platform-engineering/0-docker/work/app
```

**Result**

```text
No terminal output.
```

**Command**

```bash
APP=platform-engineering/0-docker/work/app; ls -A $APP
```

**Result**

```text
.dockerignore
Dockerfile
Dockerfile.single
go.mod
main.go
```

**Command**

```bash
steps() { awk '/^#[0-9]+ \[/ && !/internal\]/ {id=$1; sub(/^#[0-9]+ /,""); if (!(id in name)) {name[id]=$0; order[++n]=id}} /^#[0-9]+ CACHED/ {st[$1]="CACHED"} /^#[0-9]+ DONE/ {if (!st[$1]) st[$1]="ran " $3} END {for (i=1;i<=n;i++) printf "%-10s %s\n", st[order[i]], substr(name[order[i]],1,72)}'; }
```

**Result**

```text
No terminal output.
```

**Command**

```bash
cat $APP/Dockerfile.single
```

**Result**

```text
# One stage: the Go toolchain and the source code ship with the app.
FROM golang:1.25.3-alpine3.22
LABEL lab.course="docker"
WORKDIR /src
COPY . .
RUN go build -o /usr/local/bin/hits .
EXPOSE 8000
CMD ["hits"]
```

**Command**

```bash
docker build --no-cache --progress=plain -f $APP/Dockerfile.single -t course/hits:single $APP 2>&1 | steps
```

**Result**

```text
ran 0.0s   [1/4] FROM docker.io/library/golang:1.25.3-alpine3.22@sha256:aee43c3ccbf
CACHED     [2/4] WORKDIR /src
ran 0.1s   [3/4] COPY . .
ran 4.0s   [4/4] RUN go build -o /usr/local/bin/hits .
```

**Command**

```bash
docker image ls course/hits
```

**Result**

```text
REPOSITORY    TAG       IMAGE ID       CREATED         SIZE
course/hits   single    6f410ebb95d5   3 seconds ago   435MB
```

**What you should see.** `--no-cache` makes BuildKit run the copy and compile steps instead of reusing them. In the recorded run, compilation takes about four seconds. The image is about 435 MB because it includes the Go toolchain, Alpine files and source code as well as the app. The final `$APP` names the build context, the folder BuildKit receives for `COPY`.

### 2. Watch the cache

**Command**

```bash
docker build --progress=plain -f $APP/Dockerfile.single -t course/hits:single $APP 2>&1 | steps
```

**Result**

```text
ran 0.0s   [1/4] FROM docker.io/library/golang:1.25.3-alpine3.22@sha256:aee43c3ccbf
CACHED     [2/4] WORKDIR /src
CACHED     [3/4] COPY . .
CACHED     [4/4] RUN go build -o /usr/local/bin/hits .
```

**Command**

```bash
echo "// changed at $(date)" >> $APP/main.go
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker build --progress=plain -f $APP/Dockerfile.single -t course/hits:single $APP 2>&1 | steps
```

**Result**

```text
ran 0.0s   [1/4] FROM docker.io/library/golang:1.25.3-alpine3.22@sha256:aee43c3ccbf
CACHED     [2/4] WORKDIR /src
ran 0.2s   [3/4] COPY . .
ran 4.1s   [4/4] RUN go build -o /usr/local/bin/hits .
```

**What you should see.** On the first repeat, all steps are `CACHED` and the build finishes in under a second. After `main.go` changes, `WORKDIR` stays cached, while `COPY . .` and `go build` run again. BuildKit checks file contents, not edit time. The appended comment includes the current time, so repeating the command normally creates a new checksum; if the same content was already built, BuildKit can reuse it.

### 3. The multi-stage build

**Command**

```bash
cat $APP/Dockerfile
```

**Result**

```text
# Two stages: the first compiles, the second holds only the program.
# GO_IMAGE picks the Go toolchain; module 0.6 builds with a newer one.
ARG GO_IMAGE=golang:1.25.3-alpine3.22
FROM ${GO_IMAGE} AS build
WORKDIR /src
# The module file first, so a change to the code reuses this layer.
COPY go.mod ./
RUN go mod download
COPY *.go ./
ARG VERSION=dev
# CGO_ENABLED=0 makes a static binary that needs no C library at run time.
RUN CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X main.version=${VERSION}" -o /out/hits .

FROM scratch
LABEL org.opencontainers.image.title="hits" lab.course="docker"
COPY --from=build /out/hits /hits
# A numeric user, because scratch has no /etc/passwd to look a name up in.
USER 65532:65532
EXPOSE 8000
HEALTHCHECK --interval=5s --timeout=3s --start-period=2s --retries=3 CMD ["/hits", "healthcheck"]
ENTRYPOINT ["/hits"]
```

**Command**

```bash
docker build --progress=plain --build-arg VERSION=1.0.0 -t course/hits:1.0.0 $APP 2>&1 | steps
```

**Result**

```text
ran 0.0s   [build 1/6] FROM docker.io/library/golang:1.25.3-alpine3.22@sha256:aee43
CACHED     [build 3/6] COPY go.mod ./
CACHED     [build 2/6] WORKDIR /src
CACHED     [build 4/6] RUN go mod download
ran 0.2s   [build 5/6] COPY *.go ./
ran 4.0s   [build 6/6] RUN CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X main
ran 0.0s   [stage-1 1/1] COPY --from=build /out/hits /hits
```

**Command**

```bash
echo "// changed again at $(date)" >> $APP/main.go
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker build --progress=plain --build-arg VERSION=1.0.0 -t course/hits:1.0.0 $APP 2>&1 | steps
```

**Result**

```text
ran 0.0s   [build 1/6] FROM docker.io/library/golang:1.25.3-alpine3.22@sha256:aee43
CACHED     [build 2/6] WORKDIR /src
CACHED     [build 3/6] COPY go.mod ./
CACHED     [build 4/6] RUN go mod download
ran 0.1s   [build 5/6] COPY *.go ./
ran 3.9s   [build 6/6] RUN CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X main
ran 0.0s   [stage-1 1/1] COPY --from=build /out/hits /hits
```

**Command**

```bash
docker image ls course/hits
```

**Result**

```text
REPOSITORY    TAG       IMAGE ID       CREATED          SIZE
course/hits   1.0.0     03b67dc1b71f   1 second ago     8.2MB
course/hits   single    5a379fa7c608   13 seconds ago   435MB
```

**What you should see.** BuildKit reports six steps in the `build` stage and one in the unnamed final stage, `stage-1`. After the source changes, the dependency copy and download stay cached; BuildKit copies and compiles the source again, then copies the new binary into the final image. That image is about 8 MB, around 50 times smaller than the single-stage image, and contains only the app binary.

### 4. Run the small image

<!-- fails-ok -->

**Command**

```bash
docker run -d --name course-hits -p 8881:8000 course/hits:1.0.0
```

**Result**

```text
039ad1e3a114d53cf1a0de31c2e2644e21f8818791703eb35fdf8ffb64b72b01
```

**Command**

```bash
curl -s --retry 5 --retry-all-errors --retry-delay 1 http://host.docker.internal:8881/; curl -s http://host.docker.internal:8881/
```

**Result**

```text
hello from 039ad1e3a114, visit 1, version 1.0.0
hello from 039ad1e3a114, visit 2, version 1.0.0
```

**Command**

```bash
docker exec course-hits sh -c 'echo hi'
```

**Result**

```text
OCI runtime exec failed: exec failed: unable to start container process: exec: "sh": executable file not found in $PATH
```

**Command**

```bash
sleep 6; docker inspect -f 'user={{.Config.User}} health={{.State.Health.Status}}' course-hits
```

**Result**

```text
user=65532:65532 health=healthy
```

**Command**

```bash
docker logs course-hits
```

**Result**

```text
2026/11/21 20:01:57 hits 1.0.0 listening on :8000, redis="", uid=65532
2026/11/21 20:01:57 GET / from 192.168.215.1:63022 in 13µs
2026/11/21 20:01:57 GET / from 192.168.215.1:41170 in 18µs
2026/11/21 20:01:59 GET /healthz from 127.0.0.1:42018 in 9µs
```

**What you should see.** The app reports its hostname, a per-container visit count, and version `1.0.0`, which the build argument set. The attempt to run `sh` fails because the image has no shell. Docker reports user `65532:65532`, and after a few seconds the health status is `healthy`: the image's `HEALTHCHECK` runs `/hits healthcheck` using the app binary itself. The logs show the app's user ID and the requests it received.

### 5. Keep the build context small with .dockerignore

Everything in the build context travels to the builder before the first step runs. A forgotten folder of logs or test data slows down every build and, with `COPY . .`, lands in the image.

**Command**

```bash
mkdir -p $APP/notes && dd if=/dev/zero of=$APP/notes/big.log bs=1M count=100 2>/dev/null; du -sh $APP
```

**Result**

```text
101M	platform-engineering/0-docker/work/app
```

**Command**

```bash
docker build --progress=plain -f $APP/Dockerfile.single -t course/hits:single $APP 2>&1 | grep 'transferring context'
```

**Result**

```text
#3 transferring context: 257B done
#5 transferring context: 54B done
```

**Command**

```bash
mv $APP/.dockerignore $APP/.dockerignore.off
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker build --progress=plain -f $APP/Dockerfile.single -t course/hits:fat $APP 2>&1 | grep 'transferring context'
```

**Result**

```text
#3 transferring context: 2B done
#4 transferring context: 104.88MB 0.3s done
```

**Command**

```bash
docker run --rm course/hits:fat ls -la /src/notes
```

**Result**

```text
total 102400
drwxrwxrwx    1 root     root            14 Nov 21 20:02 .
drwxr-xr-x    1 root     root           124 Nov 21 20:02 ..
-rw-rw-rw-    1 root     root     104857600 Nov 21 20:02 big.log
```

**Command**

```bash
mv $APP/.dockerignore.off $APP/.dockerignore
```

**Result**

```text
No terminal output.
```

**What you should see.** With `.dockerignore`, BuildKit sends a 54-byte context in the recorded run and leaves out `notes`. Without the ignore file, it sends about 100 MB, and `COPY . .` puts `big.log` in the image. Real build contexts can also contain `.git`, `node_modules` or files with secrets, so an ignore file reduces both transfer time and the risk of copying unwanted files.

### 6. Push to a registry and read the digest

The registry joins the toolbox's network, so the toolbox reaches it as `localhost:5555` through a small forwarder, and it publishes port 5555 on the Docker host's loopback address, so the Docker engine reaches it under the same name.

**Command**

```bash
docker run -d --name course-registry --network k8s-lab-toolbox_default -p 127.0.0.1:5555:5000 registry:3.1.2
```

**Result**

```text
5c9ea6e5e69d16a2089d19e050c0e70421c777f60429cd08c3fb15007854ac61
```

**Command**

```bash
docker tag course/hits:1.0.0 localhost:5555/hits:1.0.0
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker push -q localhost:5555/hits:1.0.0
```

**Result**

```text
localhost:5555/hits:1.0.0
```

**Command**

```bash
curl -s --retry 5 --retry-all-errors --retry-delay 1 http://localhost:5555/v2/hits/tags/list
```

**Result**

```text
{"name":"hits","tags":["1.0.0"]}
```

**Command**

```bash
docker image inspect -f '{{range .RepoDigests}}{{println .}}{{end}}' localhost:5555/hits:1.0.0
```

**Result**

```text
course/hits@sha256:03b67dc1b71f4f848d8f4ccc65c1fec7ad9ab78106314a5fc4009952991f5ce5
localhost:5555/hits@sha256:03b67dc1b71f4f848d8f4ccc65c1fec7ad9ab78106314a5fc4009952991f5ce5
```

**Command**

```bash
D=$(curl -s -I -H 'Accept: application/vnd.oci.image.index.v1+json' http://localhost:5555/v2/hits/manifests/1.0.0 | tr -d '\r' | awk '/Docker-Content-Digest/ {print $2}')
```

**Result**

```text
No terminal output.
```

**Command**

```bash
DIGEST=localhost:5555/hits@$D; echo $DIGEST
```

**Result**

```text
localhost:5555/hits@sha256:03b67dc1b71f4f848d8f4ccc65c1fec7ad9ab78106314a5fc4009952991f5ce5
```

**What you should see.** The registry lists tag `1.0.0`. Docker shows the same digest under both image names, and the registry returns that digest in the `Docker-Content-Digest` header. The `DIGEST` variable saves the registry address and digest for the next step. With Docker 29's containerd image store, the manifest is an index that also includes build provenance, so its digest covers that index.

### 7. Move a tag, and see the digest stay put

**Command**

```bash
docker build -q --build-arg VERSION=1.0.1 -t localhost:5555/hits:1.0.0 $APP
```

**Result**

```text
sha256:f206d68a1122f65eb0aae6e0464e9d305b1ad3b9dae490d88205e446599d889c
```

**Command**

```bash
docker push -q localhost:5555/hits:1.0.0
```

**Result**

```text
localhost:5555/hits:1.0.0
```

**Command**

```bash
docker run --rm -d --name course-by-tag -p 8882:8000 localhost:5555/hits:1.0.0
```

**Result**

```text
8ab0d4261cb980aaeec55a8c408826368d1c0a2e5568ca6d02647ca2cc366084
```

**Command**

```bash
docker run --rm -d --name course-by-digest -p 8883:8000 $DIGEST
```

**Result**

```text
Unable to find image 'localhost:5555/hits@sha256:03b67dc1b71f4f848d8f4ccc65c1fec7ad9ab78106314a5fc4009952991f5ce5' locally
localhost:5555/hits@sha256:03b67dc1b71f4f848d8f4ccc65c1fec7ad9ab78106314a5fc4009952991f5ce5: Pulling from hits
Digest: sha256:03b67dc1b71f4f848d8f4ccc65c1fec7ad9ab78106314a5fc4009952991f5ce5
Status: Downloaded newer image for localhost:5555/hits@sha256:03b67dc1b71f4f848d8f4ccc65c1fec7ad9ab78106314a5fc4009952991f5ce5
e4c2342e841ddd482b060aabf0bfe9ef61dc0a727012eeb570604e6ed3fe7086
```

**Command**

```bash
curl -s --retry 5 --retry-all-errors --retry-delay 1 http://host.docker.internal:8882/; curl -s --retry 5 --retry-all-errors --retry-delay 1 http://host.docker.internal:8883/
```

**Result**

```text
hello from 8ab0d4261cb9, visit 1, version 1.0.1
hello from e4c2342e841d, visit 1, version 1.0.0
```

**What you should see.** The registry now maps tag `1.0.0` to the image built as version `1.0.1`. The container started by tag reports `1.0.1`; the container started by the saved digest reports `1.0.0`. Docker pulls the old image by digest because the registry still stores its manifest. This is why deploy files pin digests when they must run the image that was tested.

## Tasks

### Task 0.2.1: order a Dockerfile for the cache

**Command**

```bash
./lab.sh task setup 0.2.1
```

**Result**

```text
== setup task 0.2.1
total 8
-rw-rw-rw- 1 lab dialout 112 Nov 21 20:02 Dockerfile
-rw-rw-rw- 1 lab dialout  82 Nov 21 20:02 report.sh
```

> The folder `platform-engineering/0-docker/work/task-0.2.1` holds a Dockerfile and a script. Every change to `report.sh` reinstalls `curl`, which takes seconds and needs the internet. Change the Dockerfile so that a change to `report.sh` leaves the `apk add` step cached, keep what the image does, and build it as `course/task-cache:1`.

<details>
<summary>Solution</summary>

`COPY . /app` comes before `RUN apk add`, so every change to any file in the folder changes the `COPY` layer and reruns the install below it. Move the install above the copy, so its cache key depends only on the base image.

**Command**

```bash
cat platform-engineering/0-docker/work/task-0.2.1/Dockerfile
```

**Result**

```text
FROM alpine:3.22.2
LABEL lab.course=docker
COPY . /app
RUN apk add --no-cache curl
CMD ["sh", "/app/report.sh"]
```

**Command**

```bash
printf 'FROM alpine:3.22.2\nLABEL lab.course=docker\nRUN apk add --no-cache curl\nCOPY . /app\nCMD ["sh", "/app/report.sh"]\n' > platform-engineering/0-docker/work/task-0.2.1/Dockerfile
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker build -q -t course/task-cache:1 platform-engineering/0-docker/work/task-0.2.1
```

**Result**

```text
sha256:756d1a86e0dea2b04318c534453f18daf00da67cf00c99ae7d731d2b1011ad66
```

</details>

**Command**

```bash
./lab.sh task check 0.2.1
```

**Result**

```text
== check task 0.2.1
  PASS  image course/task-cache:1 exists
  PASS  it runs report.sh with curl installed
  PASS  after a change to report.sh, the apk add step comes from the cache
== task 0.2.1: 3 passed, 0 failed
```

### Task 0.2.2: make an image small and non-root

**Command**

```bash
./lab.sh task setup 0.2.2
```

**Result**

```text
== setup task 0.2.2
total 16
-rw-r--r-- 1 lab dialout  215 Nov 21 20:02 .dockerignore
-rw-r--r-- 1 lab dialout  210 Nov 21 20:02 Dockerfile
-rw-r--r-- 1 lab dialout   21 Nov 21 20:02 go.mod
-rw-r--r-- 1 lab dialout 3710 Nov 21 20:02 main.go
```

> The folder `platform-engineering/0-docker/work/task-0.2.2` holds the `hits` app with a one-stage Dockerfile that builds a 435 MB image running as root. Change the Dockerfile so the image `course/task-small:1` is under 20 MB, runs as a non-root user, and still serves the app: a container from it must answer `ok` on `/healthz`.

<details>
<summary>Solution</summary>

Compile in a build stage and copy the static binary into `scratch`, with a numeric user, the same shape as the app's own `Dockerfile`.

**Command**

```bash
cp platform-engineering/0-docker/lab/app/Dockerfile platform-engineering/0-docker/work/task-0.2.2/Dockerfile
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker build -q -t course/task-small:1 platform-engineering/0-docker/work/task-0.2.2
```

**Result**

```text
sha256:51fc97a392bc4f94c81196253ddbc71f802468667b92fa565ccf5f0f84efebfd
```

**Command**

```bash
docker image ls course/task-small
```

**Result**

```text
REPOSITORY          TAG       IMAGE ID       CREATED       SIZE
course/task-small   1         51fc97a392bc   4 hours ago   8.2MB
```

</details>

**Command**

```bash
./lab.sh task check 0.2.2
```

**Result**

```text
== check task 0.2.2
  PASS  image course/task-small:1 exists
  PASS  it is under 20 MB (8 MB)
  PASS  it runs as a non-root user (User is '65532:65532')
  PASS  a container from it answers ok on /healthz
== task 0.2.2: 4 passed, 0 failed
```

### Task 0.2.3: pin an image by digest

**Command**

```bash
./lab.sh task setup 0.2.3
```

**Result**

```text
== setup task 0.2.3
The registry localhost:5555 holds task-app:stable. Write to platform-engineering/0-docker/work/task-0.2.3/digest.txt.
```

> The registry holds `localhost:5555/task-app:stable`. Write its digest, the `sha256:...` value alone, to `platform-engineering/0-docker/work/task-0.2.3/digest.txt`, and run a container `course-task-pinned` from the image by that digest, so a later push to `stable` never changes what it runs.

<details>
<summary>Solution</summary>

Pull the tag, read the repo digest, and start the container with `name@sha256:...`. The registry reports the same value in its `Docker-Content-Digest` header.

**Command**

```bash
docker pull -q localhost:5555/task-app:stable
```

**Result**

```text
localhost:5555/task-app:stable
```

**Command**

```bash
D=$(docker image inspect -f '{{index .RepoDigests 0}}' localhost:5555/task-app:stable); echo $D
```

**Result**

```text
localhost:5555/task-app@sha256:0cbcac6c2340bb5fc28952827d56fd798d75ea58cbb38b73ba73514e59074ee1
```

**Command**

```bash
echo ${D#*@} > platform-engineering/0-docker/work/task-0.2.3/digest.txt
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker run -d --name course-task-pinned $D
```

**Result**

```text
47bf012a2c8faf43a8d706cab7224b89e369885e5d50c8d2cfb165814bc5f3ba
```

</details>

**Command**

```bash
./lab.sh task check 0.2.3
```

**Result**

```text
== check task 0.2.3
  PASS  digest.txt holds the digest of task-app:stable
  PASS  course-task-pinned runs
  PASS  course-task-pinned names its image by that digest (localhost:5555/task-app@sha256:0cbcac6c2340bb5fc28952827d56fd798d75ea58cbb38b73ba73514e59074ee1)
== task 0.2.3: 3 passed, 0 failed
```

## Investigate

1. In step 2, `WORKDIR /src` stayed cached after the code changed, but in a Dockerfile that runs `RUN date > /built-at` as its second step, that step also stays cached forever. Why, and how do you force it to run?
2. The final stage of the app's Dockerfile has no `/etc/ssl/certs`. What breaks if the app starts calling an HTTPS API, and what do you add?
3. A teammate argues that `localhost:5555/hits:1.0.0` and `$DIGEST` pointed at the same image before step 7. Show it with one command, and say when that stops being true.
4. Your CI builds every commit with `docker build .` and the build takes four minutes even for a README change. Name two things to look at first.

<details>
<summary>Answers</summary>

1. BuildKit's cache key for a `RUN` step is the instruction text and the layer below, not the result of running it. The text `date > /built-at` never changes, so the key matches and BuildKit reuses the old layer with the old date. `docker build --no-cache` reruns everything, and `--no-cache-filter <stage>` reruns one stage; a build argument that changes, such as `--build-arg BUILD_TIME=...` used in that `RUN`, also changes the key.
2. Go's TLS client looks for the system's certificate authorities, finds none, and every HTTPS call fails with `x509: certificate signed by unknown authority`. Copy the bundle from the build stage, `COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/`, or start the final stage from a distroless base that includes it.
3. `docker image inspect -f '{{.RepoDigests}}' localhost:5555/hits:1.0.0` printed the same `sha256` as `$DIGEST` right after the push in step 6, and the registry's `Docker-Content-Digest` header for the tag matched too. It stops being true the moment someone pushes another image under the tag, as step 7 did, while the digest keeps pointing at the old bytes.
4. First, the order of the Dockerfile: a `COPY . .` near the top makes any file change, a README included, rerun every later step, so copy the dependency files first and the code last. Second, the build context and `.dockerignore`: a large context, `.git` or `node_modules` for example, slows every build and changes the checksums of `COPY . .`. A CI runner without a persistent BuildKit cache also rebuilds everything, which `--cache-from` and `--cache-to` fix.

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

This removes the app containers, the registry with the images in it, every `course/` and `localhost:5555/` image, and the work folder. The `golang` and `registry` images stay for the later modules. BuildKit's cache stays as well, and the next build reuses it; `docker buildx du` shows its size.
