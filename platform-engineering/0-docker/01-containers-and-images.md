# Module 0.1: containers and images

> New to a term here, like namespace, cgroup or image layer? The [glossary](../glossary.md#docker-and-compose) explains every term in this course.

**Before this module:** the [quick start](../../README.md#quick-start) up to `./lab.sh shell`, which opens the toolbox. This track needs Docker and nothing else: no cluster, no Istio.

**You need:** Open the toolbox from the repository folder. It includes the `docker` command and connects it to your lab's Docker host, so run all commands in this module there. The first time, Docker downloads `alpine:3.22.2` (about 4 MB) and `nginx:1.28.0-alpine` (about 21 MB).

Containers run applications throughout this course, from the local k3d lab to cloud clusters. When an app behaves unexpectedly, it helps to know what the container boundary does and does not isolate.

In this module, you will start a container, find its process on the Docker host, inspect its isolation and resource limits, and see how its image stores files. These are the same building blocks used in later modules on image builds, networking, and security.

Time: about 40 minutes. Adds two small containers, under 20 MiB together.

**Start clean.** Each module of this track starts with one command that removes whatever an earlier module or an earlier attempt left behind:

**Command**

```bash
./lab.sh reset docker
```

**Result**

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

## Concept: a container is an isolated process

A container is not a small virtual machine. It is a regular Linux process that runs with a restricted view of the system and limits on some of the resources it can use. Linux provides two different tools for this:

- **Namespaces** change what the process can see. A PID namespace gives it a separate process list, where it can appear as PID 1. A network namespace gives it separate network interfaces. A mount namespace gives it a separate filesystem view, and a UTS namespace gives it its own hostname.
- **Control groups**, or **cgroups**, limit what the process can use, such as memory, CPU time, or the number of processes. Step 4 reads the limits from the cgroup files.

These do different jobs: namespaces shape the process's view; cgroups set its resource budget. The lab will let you observe both. Docker can see nginx's process on the host, while nginx sees itself as PID 1. A memory limit, by contrast, does not hide memory from the process; it lets the kernel enforce a ceiling on what it uses.

Containers do not boot a separate operating system. They share the Docker host's Linux kernel, which is why they start quickly and use less memory than a virtual machine. It also means containers on the same host rely on the same kernel. On a Mac, OrbStack supplies that Linux kernel in a small VM because macOS does not have a Linux kernel. On a Linux machine, Docker uses the machine's kernel directly. In both cases, the toolbox sends commands through the Docker socket to Docker on the host.

![A container is a process on the Docker host, started by runc with its own namespaces and a cgroup](../../docs/diagrams/chapters/0.1-container-anatomy.svg)

The diagram follows one `docker run` from the toolbox to the process that runs:

1. The `docker` command in the toolbox sends the request as an API call through the Docker socket to `dockerd` on the Docker host.
2. `dockerd` asks `containerd` to manage the container's lifecycle.
3. `containerd` starts `runc`. The runtime asks the kernel to create the namespaces and cgroup, then prepares the image's files as the process's root filesystem.
4. `runc` starts the image's command with those namespaces and limits. It then exits; the application keeps running as a host process watched by a small `containerd` shim.

That is why step 3 can find nginx in the Docker host's process list. It is a real host process, but the PID namespace gives it a different process ID inside the container.

## Concept: an image is built from read-only layers

An **image** is the packaged filesystem and settings Docker uses to start a container. Its filesystem is stored in read-only **layers**. A layer records changes, such as adding Alpine's base files or installing nginx. Images can share unchanged layers instead of storing another full copy.

When Docker starts a container, it combines the image's read-only layers with a writable layer belonging to that container. New files go into the writable layer. When a process changes a file from an image layer, the filesystem copies that file into the writable layer first; this is called **copy-on-write**. The image itself stays unchanged.

In step 5, you create `hello.txt` inside nginx's container and see it in the writable layer. Removing that container removes its writable layer too. A replacement container starts with a fresh one, so `hello.txt` is gone. That is why container files are not a place to keep data you need to survive replacement. Module 0.4 covers volumes for persistent data.

![An image is read-only layers; each container adds a thin writable layer on top](../../docs/diagrams/chapters/0.1-image-layers.svg)

Read the diagram from the bottom up:

1. The Alpine base layer holds a minimal Linux userland, about 10 MB.
2. The next layers install nginx and its start scripts.
3. The image's settings record the command, `nginx -g daemon off;`, and the port, 80.
4. Each container adds a writable layer of its own, and `docker diff` lists exactly what changed there.

## The bigger picture: the same building blocks in Kubernetes

Kubernetes uses the same Linux building blocks you inspected here. On a node, the kubelet asks a runtime such as `containerd` to start containers; the runtime still uses namespaces and cgroups to set up each process. The Open Container Initiative (OCI) defines common formats for images and runtimes, so tools from different projects can work together.

A **pod** groups one or more containers that share a network namespace. That means containers in the same pod share network interfaces and an IP address. The container concepts in this module apply inside a pod too.

This shared-kernel model has trade-offs. Module 0.6 looks at ways to limit what a container process can do on its host. Those controls add protection, but they do not give each container its own kernel.

## Why this way

**Why share the host's kernel instead of booting a separate one?** A shared kernel avoids starting an operating system for every app, so containers start quickly and use less memory than VMs. The trade-off is that containers on the same host rely on the same kernel. Module 0.6 looks at ways to limit the access each container gets.

**Why does a removed container lose its files?** Its writable layer belongs to that container, so Docker removes the layer with it. Build a new image for application changes; put data that must survive replacement in a volume.

**Why does the toolbox reach a published port as `host.docker.internal` instead of `localhost`?** The toolbox is a container with its own network namespace. Inside it, `localhost` refers to the toolbox itself. Your Mac's terminal reaches the same published port through `localhost:8880`.

## Do it

Each command has its own copyable block, followed by its result. Some values, such as container IDs and stop times, can differ on your machine.

### 1. Run a container and compare it with the toolbox

Run the first command to inspect an Alpine container. Then run the next two commands in the toolbox, one at a time, to compare its operating system and kernel.

**Command**

```bash
docker run --rm alpine:3.22.2 sh -c 'head -1 /etc/os-release; uname -r; hostname; ps'
```

**Result**

```text
NAME="Alpine Linux"
7.2.12-orbstack-00394-gbecdd6130068
cc8bb52b146d
PID   USER     TIME  COMMAND
    1 root      0:00 ps
```

**Command**

```bash
head -1 /etc/os-release
```

**Result**

```text
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
```

**Command**

```bash
uname -r
```

**Result**

```text
7.2.12-orbstack-00394-gbecdd6130068
```

**What this shows.** The `/etc/os-release` file comes from each environment's filesystem, so it reports Alpine in the container and Debian in the toolbox. Both `uname` commands report the same kernel version because the environments share the Docker host's Linux kernel. In the container, `hostname` prints a container-specific name and `ps` sees only `ps` itself as PID 1. Those are signs of its own hostname and PID namespace. The `--rm` flag removes the container when the command finishes.

### 2. A container that keeps running

Start nginx, check its port mapping, request its page, then read the container's logs. Run each command separately.

**Command**

```bash
docker run -d --name course-web -p 8880:80 nginx:1.28.0-alpine
```

**Result**

```text
ec37e0be88620b4747ccff96e5d199af3a1b0adcb55751fe0625d09dc52d0090
```

**Command**

```bash
docker ps --filter name=course- --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
```

**Result**

```text
NAMES        IMAGE                 STATUS                  PORTS
course-web   nginx:1.28.0-alpine   Up Less than a second   0.0.0.0:8880->80/tcp, :::8880->80/tcp
```

**Command**

```bash
curl -s --retry 5 --retry-all-errors --retry-delay 1 http://host.docker.internal:8880/ | grep -o '<title>.*</title>'
```

**Result**

```text
<title>Welcome to nginx!</title>
```

**Command**

```bash
docker logs course-web 2>&1 | tail -2
```

**Result**

```text
2026/11/21 15:30:22 [notice] 1#1: start worker process 43
192.168.215.1 - - [21/Nov/2026:15:30:22 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.14.1" "-"
```

**What this shows.** `-d` leaves nginx running in the background. The mapping `8880:80` sends traffic from port 8880 on the Docker host to port 80 in the container. The page title confirms nginx answered. Its access log shows the Docker network gateway as the request's source because Docker forwarded the connection. The nginx image sends its logs to standard output and error, which `docker logs` displays. Module 0.5 traces that forwarding in more detail.

### 3. Find the container's process on the Docker host

The inspection command uses a temporary container to look at processes on the Docker host. `--pid=host` gives it the host's process view; `--privileged` grants the extra access needed for this inspection. These flags give a container broad host access, so use them only for this local exercise.

First save nginx's host process ID in `$PID`, then print it. Run both commands in the same toolbox shell because the inspection command uses that variable.

**Command**

```bash
PID=$(docker inspect -f '{{.State.Pid}}' course-web)
```

**Result**

```text
No terminal output.
```

This saves the host PID in `$PID`.

**Command**

```bash
echo $PID
```

**Result**

```text
4080567
```

**Command**

```bash
docker run --rm --privileged --pid=host alpine:3.22.2 sh -c "
    ps -o pid,user,args | grep -E '^ *$PID '
    echo 'namespaces of nginx, then of the host (process 1):'
    ls -l /proc/$PID/ns | awk '/ (net|pid|mnt|uts|user) /{print \$9, \$11}'
    ls -l /proc/1/ns | awk '/ (net|pid|mnt|uts|user) /{print \$9, \$11}'"
```

**Result**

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

**What this shows.** `docker inspect` reports nginx's PID from the host's view. The inspection container finds that same process by the host PID, while nginx sees itself as PID 1. It is one process with different IDs in different PID namespaces, not two copies of nginx.

The different `net`, `pid`, `mnt`, and `uts` IDs show that nginx has its own network interfaces, process list, files, and hostname. The matching `user` ID shows that this Docker setup has not mapped container users to different host users: root inside the container is also root on the host. That is one reason to avoid giving a container more privileges than it needs. Module 0.6 explores ways to limit those privileges.

### 4. Put a container in a cgroup with limits

Start a container with limits, read the values Docker wrote to its cgroup, then compare the limits with Docker's usage report.

**Command**

```bash
docker run -d --name course-limited --memory 64m --cpus 0.5 --pids-limit 50 alpine:3.22.2 sleep 600
```

**Result**

```text
a50e39865371b5ffbd406d2a76c4371472e6f2fd366cce1a0c52335ee9210af2
```

**Command**

```bash
docker exec course-limited sh -c 'cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/cpu.max /sys/fs/cgroup/pids.max'
```

**Result**

```text
67108864
50000 100000
50
```

**Command**

```bash
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.PIDs}}' course-limited course-web
```

**Result**

```text
NAME             CPU %     MEM USAGE / LIMIT     PIDS
course-limited   0.00%     1.152MiB / 64MiB      1
course-web       0.00%     9.543MiB / 11.73GiB   16
```

**What this shows.** Docker writes the limits into three cgroup files. `67108864` bytes is 64 MiB. `50000 100000` gives the container 50 milliseconds of CPU time in each 100-millisecond period, or half a CPU. `50` caps its process count.

`docker stats` reports the same 64 MiB memory limit. `course-web` has no configured memory limit, so its displayed limit is the Docker host's memory. The `--cpus` setting limits CPU time; it does not hide CPUs from the container. Module 0.6 looks at what happens when a container reaches its memory ceiling.

### 5. See which files belong to the container

Write a file into nginx, inspect the container's changes, look at the image layers, then replace the container and request the file again.

**Command**

```bash
docker exec course-web sh -c 'echo "hello from a container" > /usr/share/nginx/html/hello.txt'
```

**Result**

```text
No terminal output.
```

The command writes `hello.txt` into the container.

**Command**

```bash
docker diff course-web | grep -E 'html|nginx.pid'
```

**Result**

```text
A /run/nginx.pid
C /usr/share/nginx/html
A /usr/share/nginx/html/hello.txt
```

**Command**

```bash
docker image history nginx:1.28.0-alpine --format '{{.Size}}\t{{.CreatedBy}}' | cut -c1-70 | grep -v '^0B'
```

**Result**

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

**Command**

```bash
docker rm -f course-web
```

**Result**

```text
course-web
```

**Command**

```bash
docker run -d --name course-web -p 8880:80 nginx:1.28.0-alpine
```

**Result**

```text
138ae60e28332ac9abea38e10371584dffa284250e5816786c250a734cac2041
```

**Command**

```bash
curl -s --retry 5 --retry-all-errors --retry-delay 1 -o /dev/null -w '%{http_code}\n' http://host.docker.internal:8880/hello.txt
```

**Result**

```text
404
```

**What this shows.** `docker diff` marks added files with `A` and changed directories with `C`. These changes, including nginx's PID file, live in the container's writable layer. On macOS, OrbStack may add `orbstack-root.crt` files too; the `grep` filters them out.

`docker image history` lists the image's layers from newest to oldest. The new container returns `404` for `hello.txt`: the file was in the old container's writable layer, not in the image. Removing that container removed the only copy.

### 6. Stopping: signals and PID 1

When you run `docker stop`, Docker sends SIGTERM to the container's main process and waits 10 seconds. If the process is still running, Docker sends SIGKILL. Linux treats PID 1 in a PID namespace specially: signals that have no handler are ignored instead of using their usual default action. This can make a container take the full 10 seconds to stop.

The first container runs `sleep` as PID 1. The second uses Docker's small `--init` process as PID 1, with `sleep` as its child. Compare how long each takes to stop.

**Command**

```bash
docker run -d --name course-sleeper alpine:3.22.2 sleep 300
```

**Result**

```text
4797b346298d75967c8b4805143091827da0fd22508e20e2e5257fb1f05cb22c
```

**Command**

```bash
time docker stop course-sleeper
```

**Result**

```text
course-sleeper

real	0m10.154s
user	0m0.009s
sys	0m0.003s
```

**Command**

```bash
docker inspect -f '{{.State.ExitCode}}' course-sleeper
```

**Result**

```text
137
```

**Command**

```bash
docker run -d --init --name course-sleeper2 alpine:3.22.2 sleep 300
```

**Result**

```text
b8eb0d656215de280882039a9935b83c59f74ec28909c16d6326f201fa6350c5
```

**Command**

```bash
docker exec course-sleeper2 ps
```

**Result**

```text
PID   USER     TIME  COMMAND
    1 root      0:00 /sbin/docker-init -- sleep 300
    6 root      0:00 sleep 300
    7 root      0:00 ps
```

**Command**

```bash
time docker stop course-sleeper2
```

**Result**

```text
course-sleeper2

real	0m0.159s
user	0m0.006s
sys	0m0.002s
```

**Command**

```bash
docker inspect -f '{{.State.ExitCode}}' course-sleeper2
```

**Result**

```text
143
```

**What this shows.** Without `--init`, `sleep` is PID 1 and has no SIGTERM handler. The kernel ignores SIGTERM, so Docker waits, sends SIGKILL, and reports exit code `137` (128 plus signal 9). In this run, stopping took about 10 seconds.

With `--init`, `docker-init` is PID 1 and `sleep` is its child. The init process forwards the stop signal, so `sleep` exits on SIGTERM. The exit code is `143` (128 plus signal 15), and this run stopped in about 0.16 seconds. An init process or an application that handles SIGTERM avoids the full timeout during a rollout.

### 7. Inspect a container's configuration

`docker inspect` returns the container's full record as JSON. The `-f` flag selects fields with a Go template, so you can print only the details you need.

**Command**

```bash
docker inspect -f 'state={{.State.Status}} restarts={{.RestartCount}} ip={{.NetworkSettings.IPAddress}} memory={{.HostConfig.Memory}} cmd={{json .Config.Cmd}}' course-limited
```

**Result**

```text
state=running restarts=0 ip=192.168.215.3 memory=67108864 cmd=["sleep","600"]
```

**Command**

```bash
docker inspect course-web | jq '.[0].NetworkSettings.Ports'
```

**Result**

```text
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

**What this shows.** `docker inspect` reveals the configuration Docker is using, including the container's command, memory limit, and address. The address depends on the Docker host; this run used `192.168.215.x` with OrbStack. `jq` shows that Docker published port 80 on port 8880 for all IPv4 and IPv6 addresses on the host. Use `docker inspect` when you need to check a container's actual configuration rather than rely on what you intended to configure.

## Tasks

Each task gives you a goal to solve in the toolbox. Run the setup command to prepare it, then try the task and check your work. Open the solution if you get stuck. Each command and result is labeled; `./lab.sh task solve` runs the solution for you.

### Task 0.1.1: a web server with a limit, a restart policy and a label

**Command**

<!-- norun -->
```bash
./lab.sh task setup 0.1.1
```

**Result**

```text
== setup task 0.1.1
No container course-task-web exists. Port 8890 is free for it.
```

> Run a container `course-task-web` from `nginx:1.28.0-alpine` that answers on port 8890 of the Docker host, may use at most 128 MiB of memory, starts again after a crash or a Docker restart unless you stopped it yourself, and carries the label `team=web`.

<details>
<summary>Solution</summary>

Set the port, memory limit, restart policy, and label with flags on `docker run`: `-p`, `--memory`, `--restart unless-stopped`, and `--label`.

**Command**

<!-- norun -->
```bash
docker run -d --name course-task-web -p 8890:80 --memory 128m --restart unless-stopped --label team=web nginx:1.28.0-alpine
```

**Result**

```text
a337c81bfe50035cc010c9259e7b4a2fb289e44385fb03798cbfbcf3da0a8f03
```

**Command**

<!-- norun -->
```bash
docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.RestartPolicy.Name}} {{.Config.Labels.team}}' course-task-web
```

**Result**

```text
134217728 unless-stopped web
```

</details>

**Command**

<!-- norun -->
```bash
./lab.sh task check 0.1.1
```

**Result**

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

**Command**

<!-- norun -->
```bash
./lab.sh task setup 0.1.2
```

**Result**

```text
== setup task 0.1.2
Container course-task-mystery wrote one file somewhere after it started.
Copy that file to platform-engineering/0-docker/work/task-0.1.2/result.txt.
```

> Find the one file `course-task-mystery` wrote after it started and copy it to `platform-engineering/0-docker/work/task-0.1.2/result.txt`, without stopping the container.

<details>
<summary>Solution</summary>

`docker diff` lists changes in the container's writable layer. Look for an added file, marked `A`. Use `docker cp` to copy it out while the container is still running.

**Command**

<!-- norun -->
```bash
docker diff course-task-mystery | grep '^A /var'
```

**Result**

```text
A /var/lib/report
A /var/lib/report/1795275312
A /var/lib/report/1795275312/result.txt
```

**Command**

<!-- norun -->
```bash
docker cp course-task-mystery:/var/lib/report/1795275312/result.txt platform-engineering/0-docker/work/task-0.1.2/result.txt
```

**Result**

```text
No terminal output.
```

The file is copied to the requested path.

**Command**

<!-- norun -->
```bash
cat platform-engineering/0-docker/work/task-0.1.2/result.txt
```

**Result**

```text
6c1lxtmtcebdenmr
```

The generated folder name and file content are different each time you run setup. Use `docker diff` to find the path from your run.

</details>

### Task 0.1.3: make a container stop quickly

**Command**

<!-- norun -->
```bash
./lab.sh task setup 0.1.3
```

**Result**

```text
== setup task 0.1.3
course-task-slow runs: sh -c 'while true; do sleep 1; done'. docker stop takes 10 seconds.
```

> Replace `course-task-slow` with a container of the same name, image and command that stops within 3 seconds, through SIGTERM and not SIGKILL.

<details>
<summary>Solution</summary>

Here, `sh` is PID 1 and has no SIGTERM handler, so the kernel ignores the signal, just as it did for `sleep` in step 6. With `--init`, Docker starts `docker-init` as PID 1. It forwards SIGTERM to `sh`, which then exits.

**Command**

<!-- norun -->
```bash
docker rm -f course-task-slow
```

**Result**

```text
course-task-slow
```

**Command**

<!-- norun -->
```bash
docker run -d --init --name course-task-slow alpine:3.22.2 sh -c 'while true; do sleep 1; done'
```

**Result**

```text
079ea63b79aa86a9f08214cc2c627670643417816bdf3871272a68a7df327fb0
```

**Command**

<!-- norun -->
```bash
docker exec course-task-slow ps
```

**Result**

```text
PID   USER     TIME  COMMAND
    1 root      0:00 /sbin/docker-init -- sh -c while true; do sleep 1; done
    6 root      0:00 sh -c while true; do sleep 1; done
    7 root      0:00 sleep 1
    8 root      0:00 ps
```

</details>

**Command**

<!-- norun -->
```bash
./lab.sh task check 0.1.3
```

**Result**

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

**Command**

```bash
./lab.sh reset docker
```

**Result**

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

This removes `course-web`, `course-limited`, both sleeper containers, and the task containers. It keeps the `alpine:3.22.2` and `nginx:1.28.0-alpine` images because later modules use them. After you finish the track, remove those images with `docker image rm alpine:3.22.2 nginx:1.28.0-alpine`.
