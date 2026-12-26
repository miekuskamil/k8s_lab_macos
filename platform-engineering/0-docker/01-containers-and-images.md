# Module 0.1: containers and images

> New to a term here, like namespace, cgroup or image layer? The [glossary](../glossary.md#docker-and-compose) explains every term in this course.

**Before this module:** the [quick start](../../README.md#quick-start) up to `./lab.sh shell`, which opens the toolbox. This track needs Docker and nothing else: no cluster, no Istio.

**You need:** Open the toolbox from the repository folder. It includes the `docker` command and connects it to your lab's Docker host, so run all commands in this module there. The first time, Docker downloads `alpine:3.22.2` (about 4 MB) and `nginx:1.28.0-alpine` (about 21 MB).

Every platform in this course runs applications in containers, from the local k3d lab to cloud clusters. When something goes wrong, the cause often sits at the container level: a process ignores its stop signal, a file disappears after a restart, or a memory limit stops the app.

This module shows what a container is by inspecting one on your own machine. You will start a container, find its process on the Docker host, inspect the kernel features that isolate it, and explore the image it uses. Those ideas will help with later modules on image builds, networking, and security.

Time: about 40 minutes. Adds two small containers, under 20 MiB together.

**Start clean.** Each module of this track starts with one command that removes whatever an earlier module or an earlier attempt left behind:

```bash
./lab.sh reset docker
```

Expected output:

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

## Concept: a container is an isolated process

A program on a shared server could see other processes, network interfaces, and files, and use memory without a limit. That creates risk when one machine runs several applications: a bug in one app might expose another app's files or consume the memory it needs. Virtual machines provide isolation by running a separate operating system for each app, but each VM needs its own kernel and memory.

A container uses features in the Linux kernel that is already running. **Namespaces** give a process a separate view of a resource. For example, a PID namespace gives the process its own process list, where it appears as process 1. A network namespace gives it its own network interfaces. **Control groups**, or cgroups, let the kernel enforce limits on resources such as memory and CPU.

So a container is an ordinary process running with selected namespaces and a cgroup. Think of several tenants sharing one building: they share its structure, but each has a separate front door and an electricity meter. In the lab, the namespaces separate what the process can see, while the cgroup limits what it can use.

Containers don't boot a separate operating system, so they usually start quickly and share the Docker host's Linux kernel. On a Mac, OrbStack runs a small Linux VM because macOS doesn't provide a Linux kernel. Docker runs inside that VM. On a Linux machine, Docker uses the machine's Linux kernel directly. In both setups, the toolbox sends Docker commands through the Docker socket, and the containers run on the Docker host.

![A container is a process on the Docker host, started by runc with its own namespaces and a cgroup](../../docs/diagrams/chapters/0.1-container-anatomy.svg)

The diagram follows one `docker run`:

1. The `docker` command in the toolbox sends the request as an API call through the Docker socket to `dockerd` on the Docker host.
2. dockerd hands the container to containerd, which manages the containers' lifecycles.
3. containerd starts runc, which asks the kernel for new namespaces and a cgroup, and prepares the image's files as the new root filesystem.
4. runc starts the image's command inside that fence and exits, so the app is now an ordinary process of the Docker host, child of a small containerd shim.

That is why step 3 finds nginx in the Docker host's process list. It has a normal host process ID, even though its view of processes inside the container is isolated.

## Concept: an image is built from read-only layers

A container needs files such as a shell, libraries, and the application. Docker stores image files in layers so it doesn't need a full copy for every container. Each layer records a set of file changes, such as unpacking Alpine Linux or installing nginx. Docker identifies each layer by a SHA-256 hash of its contents. An image combines an ordered set of layers with settings such as the command to run and the ports to use.

When Docker starts a container, an overlay filesystem combines the image's read-only layers and adds a writable layer for that container. If the container changes a file, Docker copies that file into the writable layer before changing it. This is called **copy-on-write**. The image stays unchanged, and containers from the same image can share its layers.

The writable layer belongs to that one container. Remove the container, and Docker removes the layer too. A new container gets an empty layer, so files written by the old container are gone. Module 0.4 shows how to keep data outside a container's writable layer.

![An image is read-only layers; each container adds a thin writable layer on top](../../docs/diagrams/chapters/0.1-image-layers.svg)

Read the diagram from the bottom up:

1. The Alpine base layer holds a minimal Linux userland, about 10 MB.
2. The next layers install nginx and its start scripts.
3. The image's settings record the command, `nginx -g daemon off;`, and the port, 80.
4. Each container adds a writable layer of its own, and `docker diff` lists exactly what changed there.

## The bigger picture: one standard under every platform

Docker helped make containers widely used. The Open Container Initiative (OCI) now defines standards for container images and runtimes. Kubernetes uses the same basic Linux isolation features you inspect here. On a Kubernetes node, the kubelet talks to containerd, and containerd uses a runtime such as runc to start containers with namespaces and cgroups.

A pod groups one or more containers that share a network namespace. Once you understand how a container gets its own view of processes and networking, a pod is easier to understand: it is a Kubernetes unit for running one or more related containers.

Container isolation continues to improve without changing the basic process model. Rootless containers run the engine without host root privileges. gVisor and Kata Containers add another isolation layer for workloads that need it. User namespaces map container users to different host user IDs, so container root can map to an unprivileged host user. Module 0.6 tests the options supported by your Docker host.

## Why this way

**Why do containers share the host's kernel instead of booting their own?** Sharing the kernel avoids starting a separate operating system for each app, which makes containers quick to start and uses less memory. The trade-off is that all containers rely on the same kernel, so module 0.6 looks at ways to reduce the privileges each container receives.

**Why does a removed container lose its files?** Its writable layer is removed with it. Containers are designed to be replaceable: build a corrected image or start a replacement container, and store important data in a volume rather than the writable layer.

**Why does the toolbox reach a published port as `host.docker.internal` instead of `localhost`?** The toolbox is a container with its own network namespace. Inside it, `localhost` refers to the toolbox itself. Your Mac's terminal reaches the same published port through `localhost:8880`.

## Do it

### 1. Run a container and compare it with the toolbox

```bash
docker run --rm alpine:3.22.2 sh -c 'head -1 /etc/os-release; uname -r; hostname; ps'
```

Expected output:

```text
NAME="Alpine Linux"
7.2.12-orbstack-00394-gbecdd6130068
cc8bb52b146d
PID   USER     TIME  COMMAND
    1 root      0:00 ps
```

```bash
head -1 /etc/os-release
```

Expected output:

```text
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
```

```bash
uname -r
```

Expected output:

```text
7.2.12-orbstack-00394-gbecdd6130068
```

**What you should see.** The container reports Alpine Linux; the toolbox reports Debian. Each has its own filesystem, but both show the same Linux kernel because they share the Docker host's kernel. On a Mac, that kernel belongs to OrbStack's Linux VM. On Linux, it belongs to the machine.

The container gets a random hostname, and its own PID namespace. That is why `ps` shows only one process: `ps` itself, with PID 1. The `--rm` flag removes the container after the command finishes.

### 2. A container that keeps running

```bash
docker run -d --name course-web -p 8880:80 nginx:1.28.0-alpine
```

Expected output:

```text
ec37e0be88620b4747ccff96e5d199af3a1b0adcb55751fe0625d09dc52d0090
```

```bash
docker ps --filter name=course- --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
```

Expected output:

```text
NAMES        IMAGE                 STATUS                  PORTS
course-web   nginx:1.28.0-alpine   Up Less than a second   0.0.0.0:8880->80/tcp, :::8880->80/tcp
```

```bash
curl -s --retry 5 --retry-all-errors --retry-delay 1 http://host.docker.internal:8880/ | grep -o '<title>.*</title>'
```

Expected output:

```text
<title>Welcome to nginx!</title>
```

```bash
docker logs course-web 2>&1 | tail -2
```

Expected output:

```text
2026/11/21 15:30:22 [notice] 1#1: start worker process 43
192.168.215.1 - - [21/Nov/2026:15:30:22 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.14.1" "-"
```

**What you should see.** The `-d` flag leaves the container running in the background and prints its ID. The `-p 8880:80` flag maps port 8880 on the Docker host to port 80 in the container. `docker ps` shows that mapping.

The page title confirms nginx answered. Its access log records the same request and shows the Docker network gateway as the source, because Docker forwarded the connection. `docker logs` reads the main process's standard output and error; this nginx image sends its logs there. Module 0.5 traces the network forwarding in more detail.

### 3. Find the container's process on the Docker host

The next command uses a temporary container to inspect processes on the Docker host. `--pid=host` gives it the host's process view, and `--privileged` grants the extra access needed to inspect those processes. Use these flags only for this inspection exercise. The command reaches the Docker host on both Mac and Linux.

First save nginx's host PID in `$PID`, then print it. Run both commands in the same toolbox shell because the next command uses that variable.

```bash
PID=$(docker inspect -f '{{.State.Pid}}' course-web)
```

```bash
echo $PID
```

Expected output:

```text
4080567
```

```bash
docker run --rm --privileged --pid=host alpine:3.22.2 sh -c "
    ps -o pid,user,args | grep -E '^ *$PID '
    echo 'namespaces of nginx, then of the host (process 1):'
    ls -l /proc/$PID/ns | awk '/ (net|pid|mnt|uts|user) /{print \$9, \$11}'
    ls -l /proc/1/ns | awk '/ (net|pid|mnt|uts|user) /{print \$9, \$11}'"
```

Expected output:

```text
4080567 root     nginx: master process nginx -g daemon off;
namespaces of nginx, then of the host (process 1):
mnt mnt:[4026533320]
net net:[4026533325]
pid pid:[4026533323]
user user:[4026531837]
uts uts:[4026533321]
mnt mnt:[4026532288]
net net:[4026532293]
pid pid:[4026532291]
user user:[4026531837]
uts uts:[4026532289]
```

**What you should see.**

1. `docker inspect` reports nginx's process ID from the Docker host's view. In this test run, that ID is `4080567`. Inside the container, the same process appears as PID 1.
2. The host's process list identifies that process as `nginx: master process`.
3. nginx has different `net`, `pid`, `mnt`, and `uts` namespace IDs from host process 1. It therefore has its own network interfaces, process list, files, and hostname.
4. The `user` namespace ID is the same for both. By default, Docker runs containers in the host's user namespace, so root inside the container is also root on the host. Module 0.6 explores the risk and ways to reduce it.

### 4. Put a container in a cgroup with limits

```bash
docker run -d --name course-limited --memory 64m --cpus 0.5 --pids-limit 50 alpine:3.22.2 sleep 600
```

Expected output:

```text
a50e39865371b5ffbd406d2a76c4371472e6f2fd366cce1a0c52335ee9210af2
```

```bash
docker exec course-limited sh -c 'cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/cpu.max /sys/fs/cgroup/pids.max'
```

Expected output:

```text
67108864
50000 100000
50
```

```bash
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.PIDs}}' course-limited course-web
```

Expected output:

```text
NAME             CPU %     MEM USAGE / LIMIT     PIDS
course-limited   0.00%     1.152MiB / 64MiB      1
course-web       0.00%     9.543MiB / 11.73GiB   16
```

**What you should see.** Docker writes the three limits into the container's cgroup. `67108864` is 64 MiB of memory. `50000 100000` gives the container 50 milliseconds of CPU time in each 100-millisecond period, which is half a CPU. The final value, `50`, limits the number of processes.

`docker stats` reads the same resource settings. It shows a 64 MiB limit for `course-limited`; `course-web` has no memory limit, so Docker displays the host's available memory. Module 0.6 shows what happens when a container reaches its memory limit.

### 5. The writable layer and the image's layers

```bash
docker exec course-web sh -c 'echo "hello from a container" > /usr/share/nginx/html/hello.txt'
```

```bash
docker diff course-web | grep -E 'html|nginx.pid'
```

Expected output:

```text
A /run/nginx.pid
C /usr/share/nginx/html
A /usr/share/nginx/html/hello.txt
```

```bash
docker image history nginx:1.28.0-alpine --format '{{.Size}}\t{{.CreatedBy}}' | cut -c1-70 | grep -v '^0B'
```

Expected output:

```text
40.5MB	RUN /bin/sh -c set -x     && apkArch="$(cat …
8.19kB	COPY 30-tune-worker-processes.sh /docker-ent…
4.1kB	COPY 20-envsubst-on-templates.sh /docker-ent…
4.1kB	COPY 15-local-resolvers.envsh /docker-entryp…
4.1kB	COPY 10-listen-on-ipv6-by-default.sh /docker…
4.1kB	COPY docker-entrypoint.sh / # buildkit
5.25MB	RUN /bin/sh -c set -x     && addgroup -g 101…
9.81MB	ADD alpine-minirootfs-3.21.5-aarch64.tar.gz …
```

```bash
docker rm -f course-web
```

Expected output:

```text
course-web
```

```bash
docker run -d --name course-web -p 8880:80 nginx:1.28.0-alpine
```

Expected output:

```text
138ae60e28332ac9abea38e10371584dffa284250e5816786c250a734cac2041
```

```bash
curl -s --retry 5 --retry-all-errors --retry-delay 1 -o /dev/null -w '%{http_code}\n' http://host.docker.internal:8880/hello.txt
```

Expected output:

```text
404
```

**What you should see.**

1. `docker diff` marks added files with `A` and changed directories with `C`. These changes, including nginx's PID file, live in the container's writable layer. On macOS, OrbStack may also add `orbstack-root.crt` files; the `grep` keeps them out of this output.
2. `docker image history` lists image layers from newest to oldest. Here it shows small nginx startup scripts, the larger nginx installation, and the Alpine base layer.
3. Removing and recreating `course-web` gives it a new writable layer. The image never contained `hello.txt`, so the new container returns `404` for that path.

### 6. Stopping: signals and PID 1

`docker stop` first sends SIGTERM to the container's main process. It waits 10 seconds, then sends SIGKILL if the process is still running. PID 1 in a Linux PID namespace has special signal handling: if the process has no handler for a signal, the kernel ignores that signal.

```bash
docker run -d --name course-sleeper alpine:3.22.2 sleep 300
```

Expected output:

```text
4797b346298d75967c8b4805143091827da0fd22508e20e2e5257fb1f05cb22c
```

```bash
time docker stop course-sleeper
```

Expected output:

```text
course-sleeper

real	0m10.154s
user	0m0.009s
sys	0m0.003s
```

```bash
docker inspect -f '{{.State.ExitCode}}' course-sleeper
```

Expected output:

```text
137
```

```bash
docker run -d --init --name course-sleeper2 alpine:3.22.2 sleep 300
```

Expected output:

```text
b8eb0d656215de280882039a9935b83c59f74ec28909c16d6326f201fa6350c5
```

```bash
docker exec course-sleeper2 ps
```

Expected output:

```text
PID   USER     TIME  COMMAND
    1 root      0:00 /sbin/docker-init -- sleep 300
    6 root      0:00 sleep 300
    7 root      0:00 ps
```

```bash
time docker stop course-sleeper2
```

Expected output:

```text
course-sleeper2

real	0m0.159s
user	0m0.006s
sys	0m0.002s
```

```bash
docker inspect -f '{{.State.ExitCode}}' course-sleeper2
```

Expected output:

```text
143
```

**What you should see.** In the first container, `sleep` runs as PID 1 and has no SIGTERM handler. The kernel ignores the signal, so Docker waits 10 seconds and then sends SIGKILL. In the test run, the stop took about 10.15 seconds and the exit code was `137` (128 plus signal 9, SIGKILL).

With `--init`, Docker starts `docker-init` as PID 1 and runs `sleep` as its child. The init process handles the stop signal, so Docker stops the container without waiting for the timeout. In the test run, that took 0.16 seconds and returned exit code `143` (128 plus signal 15, SIGTERM). Long stop delays add up during a rollout, so containers should use an init process or an application that handles SIGTERM, like the app in module 0.2.

### 7. Read anything about a container with inspect

`docker inspect` returns the container's full record as JSON. The `-f` flag selects fields with a Go template, so you can print only the details you need.

```bash
docker inspect -f 'state={{.State.Status}} restarts={{.RestartCount}} ip={{.NetworkSettings.IPAddress}} memory={{.HostConfig.Memory}} cmd={{json .Config.Cmd}}' course-limited
```

Expected output:

```text
state=running restarts=0 ip=192.168.215.3 memory=67108864 cmd=["sleep","600"]
```

```bash
docker inspect course-web | jq '.[0].NetworkSettings.Ports'
```

Expected output:

```json
{
  "80/tcp": [
    {
      "HostIp": "0.0.0.0",
      "HostPort": "8880"
    },
    {
      "HostIp": "::",
      "HostPort": "8880"
    }
  ]
}
```

**What you should see.** The first command shows the container's state, restart count, IP address, memory limit, and start command. The IP depends on the Docker host; this test run used `192.168.215.x` with OrbStack. A Linux Docker host often uses `172.17.0.x`.

The `jq` command shows the port mapping Docker stores for `course-web`. It is bound to all IPv4 and IPv6 addresses on the Docker host. Use `docker inspect` to check a container's actual configuration.

## Tasks

Each task gives you a goal to solve in the toolbox. Run `./lab.sh task setup` to prepare it, then use `./lab.sh task check` to see which requirements still need work. Open the solution below a task if you get stuck. `./lab.sh task solve` runs the solution for you.

### Task 0.1.1: a web server with a limit, a restart policy and a label

<!-- norun -->
```bash
./lab.sh task setup 0.1.1
```

Expected output:

```text
== setup task 0.1.1
No container course-task-web exists. Port 8890 is free for it.
```

> Run a container `course-task-web` from `nginx:1.28.0-alpine` that answers on port 8890 of the Docker host, may use at most 128 MiB of memory, starts again after a crash or a Docker restart unless you stopped it yourself, and carries the label `team=web`.

<details>
<summary>Solution</summary>

Set the port, memory limit, restart policy, and label with flags on `docker run`: `-p`, `--memory`, `--restart unless-stopped`, and `--label`.

<!-- norun -->
```bash
docker run -d --name course-task-web -p 8890:80 --memory 128m --restart unless-stopped --label team=web nginx:1.28.0-alpine
```

Expected output:

```text
a337c81bfe50035cc010c9259e7b4a2fb289e44385fb03798cbfbcf3da0a8f03
```

<!-- norun -->
```bash
docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.RestartPolicy.Name}} {{.Config.Labels.team}}' course-task-web
```

Expected output:

```text
134217728 unless-stopped web
```

</details>

<!-- norun -->
```bash
./lab.sh task check 0.1.1
```

Expected output:

```text
== check task 0.1.1
  PASS  course-task-web runs nginx:1.28.0-alpine
  PASS  port 8890 of the Docker host answers 200
  PASS  its memory limit is 128 MiB
  PASS  its restart policy is unless-stopped
  PASS  it carries the label team=web
== task 0.1.1: 5 passed, 0 failed
```

### Task 0.1.2: rescue a file from a running container

<!-- norun -->
```bash
./lab.sh task setup 0.1.2
```

Expected output:

```text
== setup task 0.1.2
Container course-task-mystery wrote one file somewhere after it started.
Copy that file to platform-engineering/0-docker/work/task-0.1.2/result.txt.
```

> Find the one file `course-task-mystery` wrote after it started and copy it to `platform-engineering/0-docker/work/task-0.1.2/result.txt`, without stopping the container.

<details>
<summary>Solution</summary>

`docker diff` lists changes in the container's writable layer. Look for an added file, marked `A`. Use `docker cp` to copy it out while the container is still running.

<!-- norun -->
```bash
docker diff course-task-mystery | grep '^A /var'
```

Expected output:

```text
A /var/lib/report
A /var/lib/report/1795275312
A /var/lib/report/1795275312/result.txt
```

<!-- norun -->
```bash
docker cp course-task-mystery:/var/lib/report/1795275312/result.txt platform-engineering/0-docker/work/task-0.1.2/result.txt
```

<!-- norun -->
```bash
cat platform-engineering/0-docker/work/task-0.1.2/result.txt
```

Expected output:

```text
6c1lxtmtcebdenmr
```

The generated folder name and file content are different each time you run setup. Use `docker diff` to find the path from your run.

</details>

### Task 0.1.3: make a container stop quickly

<!-- norun -->
```bash
./lab.sh task setup 0.1.3
```

Expected output:

```text
== setup task 0.1.3
course-task-slow runs: sh -c 'while true; do sleep 1; done'. docker stop takes 10 seconds.
```

> Replace `course-task-slow` with a container of the same name, image and command that stops within 3 seconds, through SIGTERM and not SIGKILL.

<details>
<summary>Solution</summary>

Here, `sh` is PID 1 and has no SIGTERM handler, so the kernel ignores the signal, just as it did for `sleep` in step 6. With `--init`, Docker starts `docker-init` as PID 1. It forwards SIGTERM to `sh`, which then exits.

<!-- norun -->
```bash
docker rm -f course-task-slow
```

Expected output:

```text
course-task-slow
```

<!-- norun -->
```bash
docker run -d --init --name course-task-slow alpine:3.22.2 sh -c 'while true; do sleep 1; done'
```

Expected output:

```text
079ea63b79aa86a9f08214cc2c627670643417816bdf3871272a68a7df327fb0
```

<!-- norun -->
```bash
docker exec course-task-slow ps
```

Expected output:

```text
PID   USER     TIME  COMMAND
    1 root      0:00 /sbin/docker-init -- sh -c while true; do sleep 1; done
    6 root      0:00 sh -c while true; do sleep 1; done
    7 root      0:00 sleep 1
    8 root      0:00 ps
```

</details>

<!-- norun -->
```bash
./lab.sh task check 0.1.3
```

Expected output:

```text
== check task 0.1.3
  PASS  course-task-slow runs
  PASS  it runs the same command as before
  PASS  docker stop takes under 3 seconds (it took 0)
  PASS  it stopped through SIGTERM, not SIGKILL
== task 0.1.3: 4 passed, 0 failed
```

## Investigate

1. `docker stats` showed `course-web` with 16 processes in the test run, while `course-limited` had 1. Where do the other 15 come from, and why does the number depend on the Docker host?
2. A colleague runs `docker exec course-web sh -c 'apt-get install vim'` in a running container to fix a config file. Name two reasons why this fix disappears or causes trouble later.
3. Step 3 showed that the nginx process sits in the host's user namespace. What does that mean for a process that breaks out of the container's other namespaces?
4. In step 6, what exit code would `docker stop` produce for a program that handles SIGTERM, cleans up and exits with status 0?

<details>
<summary>Answers</summary>

1. The nginx image sets `worker_processes auto`, so nginx starts one worker for each CPU it sees, as well as a master process. The container sees all CPUs on the Docker host. In the test run, that meant 15 workers. `--cpus` limits CPU time; it does not hide CPUs from the container. Run `docker exec course-web ps` to list the processes. With four CPUs, nginx would have four workers and one master.
2. The change is in the container's writable layer, so removing or redeploying the container loses it. Also, the running container no longer matches its image, making it harder for someone else to understand or reproduce. Finally, this is an Alpine image, so `apt-get` is not available; Alpine uses `apk`. Put the fix in the image (module 0.2) or mount a config file (module 0.4).
3. By default, root inside the container is also root on the Docker host (UID 0). If a process escapes another namespace, it may have root privileges on the host. A user namespace can map container root to an unprivileged host user. Module 0.6 looks at this protection.
4. The exit code is `0`. The program handles SIGTERM, cleans up, and exits before Docker needs to send SIGKILL. The stop takes as long as the cleanup, usually less than a second.

</details>

## Clean up

```bash
./lab.sh reset docker
```

Expected output:

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

This removes `course-web`, `course-limited`, both sleeper containers, and the task containers. It keeps the `alpine:3.22.2` and `nginx:1.28.0-alpine` images because later modules use them. After you finish the track, remove those images with `docker image rm alpine:3.22.2 nginx:1.28.0-alpine`.
