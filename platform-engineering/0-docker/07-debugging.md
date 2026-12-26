# Module 0.7: debugging containers

> New to a term here, like exit code, health log or docker events? The [glossary](../glossary.md#docker-and-compose) explains every term in this course.

**Before this module:** [module 0.3](03-docker-compose.md) for Compose and healthchecks, and [module 0.5](05-networking-in-depth.md) for the debug image and namespaces. No cluster needed.

**You need:** the toolbox shell, in the repo folder.

Containers can exit, restart repeatedly, return `502`, or have no shell for inspection. Guessing and changing several settings at once can hide the cause. This module uses a step-by-step check: look at state, logs, events and configuration, then inspect the container from inside if needed. You will use that sequence to find three faults in a Compose project.

Time: about 45 minutes. Adds a few small containers, under 40 MiB.

**Command**

```bash
./lab.sh reset docker
```

**Result**

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

## Concept: a ladder from cheap to deep

Start with `docker ps -a` to see whether the container is running and, if it stopped, its exit code. Code `0` usually means it finished; `137` means it was killed; `143` means it received SIGTERM. Then check `docker logs` for the app's output and `docker events` for lifecycle changes such as starts, exits and health updates. `docker inspect` shows the command, environment, mounts, networks and limits Docker configured. If those checks do not explain the problem, inspect the process from inside with `docker exec`, or use a debug container when the image has no shell.

![The debugging ladder: state, logs, events, configuration, then inside the namespaces](../../docs/diagrams/chapters/0.7-ladder.svg)

1. `docker ps -a` shows state, exit code and health.
2. `docker logs` shows the main process's output.
3. `docker events` records starts, exits, kills and health changes.
4. `docker inspect` shows the configuration Docker uses.
5. `docker exec` or a debug container gives access to the container's view.

## Concept: a debug container borrows the target's namespaces

The image from module 0.2 has no shell, so `docker exec` cannot start one. Its namespaces still exist. A debug container started with `--network container:<name>` shares the target's network namespace and can see its interfaces and ports. Adding `--pid container:<name>` shares its process namespace as well; `/proc/1/root` then exposes the target process's filesystem. The debug image supplies tools without changing the target, and the temporary container can be removed afterward. Kubernetes provides a similar method with `kubectl debug` and ephemeral containers.

![A debug container joins the network and process namespaces of a container that has no shell](../../docs/diagrams/chapters/0.7-debug-container.svg)

1. `course-hits` runs its app in separate namespaces and has no shell.
2. The debug container uses `course/nettools:1.0` and shares the target's network and process namespaces.
3. Its `ss` and `ps` commands show the target's listening port and process.
4. `/proc/1/root` opens the filesystem seen by the target process.

## The bigger picture: from one host to many

On one host, Docker provides the commands for this workflow. Across many hosts, teams collect logs centrally with tools such as Loki (module [2.3](../2-observability/03-logs-with-loki.md)) and track health and events as metrics and alerts with Prometheus (module [2.1](../2-observability/01-prometheus-and-alerting.md)). In Kubernetes, `kubectl describe`, `kubectl logs --previous` and `kubectl debug` answer similar questions. Minimal images are smaller and contain fewer tools, so debugging with a temporary container is increasingly useful.

## Why this way

**Why logs before inspect?** Logs often state the failure directly. `inspect` answers a different question: what configuration Docker gave the app. Use it when the log points to a host, file or environment value.

**Why does `docker logs` show nothing for some apps?** Docker captures the main process's standard output and error. An app that writes to a file keeps its logs in that file unless it redirects them; nginx images commonly link their log files to `/dev/stdout`.

**Why not just add a shell to every image?** A shell adds software that must be patched and could help an attacker. A temporary debug container provides tools when needed without changing the application image.

## Do it

### 1. A container that exits at once

**Command**

```bash
docker run -d --name course-crash alpine:3.22.2 sh -c 'echo "reading /etc/app.conf"; cat /etc/app.conf; echo "config missing, giving up" >&2; exit 3'
```

**Result**

```text
918c9b1ed755127112d4250fc4b91be44da819a22e8eb0d0f0c6445123e9d98b
```

**Command**

```bash
sleep 1; docker ps -a --filter name=course-crash --format 'table {{.Names}}\t{{.Status}}'
```

**Result**

```text
NAMES          STATUS
course-crash   Exited (3) 1 second ago
```

**Command**

```bash
docker logs course-crash
```

**Result**

```text
reading /etc/app.conf
cat: can't open '/etc/app.conf': No such file or directory
config missing, giving up
```

**Command**

```bash
docker inspect -f 'exit={{.State.ExitCode}} oom={{.State.OOMKilled}} started={{.State.StartedAt}} finished={{.State.FinishedAt}}' course-crash
```

**Result**

```text
exit=3 oom=false started=2026-11-21T19:47:14.468463088Z finished=2026-11-21T19:47:14.526693988Z
```

**What you should see.** Without `-a`, `docker ps` hides stopped containers. With it, this container shows `Exited (3)`. The logs show the missing file, and `inspect` confirms exit code 3 and `OOMKilled=false`. The timestamps show that the process exited almost immediately.

### 2. A restart loop and Docker's events

**Command**

```bash
docker run -d --name course-loop --restart on-failure:3 alpine:3.22.2 sh -c 'echo "attempt at $(date +%T)"; exit 1'
```

**Result**

```text
4cdc12b0c29feeadd3b6f8d8dee13aecf2d78f18b8acda6ad3b2f7e21e4e88a2
```

**Command**

```bash
sleep 8; docker inspect -f 'status={{.State.Status}} restarts={{.RestartCount}} exit={{.State.ExitCode}}' course-loop
```

**Result**

```text
status=exited restarts=3 exit=1
```

**Command**

```bash
docker logs course-loop
```

**Result**

```text
attempt at 19:47:15
attempt at 19:47:15
attempt at 19:47:16
attempt at 19:47:16
```

**Command**

```bash
docker events --since "$(docker inspect -f '{{.Created}}' course-loop)" --until 0s --filter container=course-loop --format '{{.Action}}' | sort | uniq -c
```

**Result**

```text
      1 create
      4 die
      4 start
```

**What you should see.** `on-failure:3` restarts the container three times after the first failed run, then stops. Its final state is `exited` with `restarts=3`. Logs contain output from all four runs because they use the same container. `docker events` shows four starts, four exits and one create event. Filtering from the creation time excludes earlier containers with the same name.

### 3. A container that runs but is unhealthy

**Command**

```bash
docker build -q -t course/hits:1.0.0 platform-engineering/0-docker/lab/app
```

**Result**

```text
sha256:196c27bae262f84c95da17276568e9e28f83fcbac58338db29894325d3ec7889
```

**Command**

```bash
docker run -d --name course-sick -e REDIS_ADDR=nowhere:6379 course/hits:1.0.0
```

**Result**

```text
9c1bdb170247c2f08255388995117bb537c8306f8f93fed90d7a79decf41f6be
```

**Command**

```bash
sleep 20; docker ps --filter name=course-sick --format '{{.Names}} {{.Status}}'
```

**Result**

```text
course-sick Up 20 seconds (unhealthy)
```

**Command**

```bash
docker inspect -f '{{range .State.Health.Log}}{{.ExitCode}} {{.Output}}{{end}}' course-sick | tail -2
```

**Result**

```text
1 unhealthy
```

**Command**

```bash
docker inspect -f '{{range .Config.Env}}{{println .}}{{end}}' course-sick | grep REDIS
```

**Result**

```text
REDIS_ADDR=nowhere:6379
```

**What you should see.** The process is running, but Docker marks the container `unhealthy` because its healthcheck cannot reach Redis. The health log shows exit code `1`. `inspect` reveals the configured address, `REDIS_ADDR=nowhere:6379`.

### 4. Inside a container that has no shell

**Command**

```bash
docker run -d --name course-hits -e PORT=8123 course/hits:1.0.0
```

**Result**

```text
a00df53468653b6278e4f357b5a80cddb018d4a474ea5206d0607274c24db694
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
docker build -q -t course/nettools:1.0 platform-engineering/0-docker/lab/nettools
```

**Result**

```text
sha256:e8f1ce09ba19792be02de1f932cc09e65d77f675343b4475a262204f9eec1e4e
```

**Command**

```bash
docker run --rm --network container:course-hits --pid container:course-hits --cap-add SYS_PTRACE course/nettools:1.0 sh -c 'ps -o pid,user,args; ss -ltnp; ls -l /proc/1/root/'
```

**Result**

```text
PID   USER     COMMAND
    1 65532    /hits
   17 root     sh -c ps -o pid,user,args; ss -ltnp; ls -l /proc/1/root/
   22 root     ps -o pid,user,args
State  Recv-Q Send-Q Local Address:Port Peer Address:PortProcess                     
LISTEN 0      4096               *:8123            *:*    users:(("hits",pid=1,fd=4))
total 5636
drwxr-xr-x    5 root     root           320 Nov 21 19:47 dev
drwxr-xr-x    1 root     root            56 Nov 21 19:47 etc
-rwxr-xr-x    1 root     root       5767352 Nov 21 15:39 hits
dr-xr-xr-x  524 root     root             0 Nov 21 19:47 proc
dr-xr-xr-x   11 root     root             0 Nov 21 19:47 sys
```

**Command**

```bash
docker top course-hits
```

**Result**

```text
PID                 USER                TIME                COMMAND
636621              65532               0:00                /hits
```

**Command**

```bash
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.PIDs}}' course-hits
```

**Result**

```text
NAME          CPU %     MEM USAGE / LIMIT     PIDS
course-hits   1.32%     2.344MiB / 11.73GiB   7
```

**What you should see.** `docker exec` fails because the image has no `sh`. The debug container shares the target's namespaces: it sees `/hits` as PID 1, the listening port `8123`, and the target's files through `/proc/1/root`. Reading another user's process requires `SYS_PTRACE`, which Docker does not grant by default. `docker top` and `docker stats` do not need a process inside the container; Docker reads process and cgroup information from the host.

### 5. A Compose project with three faults

The project in `platform-engineering/0-docker/lab/broken` contains three faults. Start it, then use the debugging steps to identify each cause before changing the configuration.

<!-- fails-ok -->

**Command**

```bash
mkdir -p platform-engineering/0-docker/work && cp -r platform-engineering/0-docker/lab/app platform-engineering/0-docker/lab/broken platform-engineering/0-docker/work/
```

**Result**

```text
No terminal output.
```

**Command**

```bash
export COMPOSE_FILE=platform-engineering/0-docker/work/broken/compose.yaml
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker compose up -d --build 2>&1 | grep -c Started
```

**Result**

```text
3
```

**Command**

```bash
sleep 15; docker compose ps -a --format 'table {{.Service}}\t{{.Status}}'
```

**Result**

```text
SERVICE   STATUS
api       Up 15 seconds (unhealthy)
proxy     Up 15 seconds
redis     Up 15 seconds
```

**Command**

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://host.docker.internal:8887/
```

**Result**

```text
502
```

**Command**

```bash
docker compose logs proxy 2>&1 | grep -o 'connect() failed.*upstream: "[^"]*"'
```

**Result**

```text
connect() failed (111: Connection refused) while connecting to upstream, client: 192.168.148.1, server: , request: "GET / HTTP/1.1", upstream: "http://192.168.148.2:8080/"
```

**What you should see.** All services start, but the API is `unhealthy` and the proxy returns `502 Bad Gateway`. The proxy log says its upstream at port 8080 refused the connection. The app listens on port 8000, so the proxy's `nginx.conf` has the wrong port. Fix the file and restart nginx:

<!-- fails-ok -->

**Command**

```bash
sed -i 's/api:8080/api:8000/' platform-engineering/0-docker/work/broken/nginx.conf
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker compose restart proxy 2>&1 | grep -c Started
```

**Result**

```text
1
```

**Command**

```bash
sleep 3; curl -s -w ' %{http_code}\n' http://host.docker.internal:8887/
```

**Result**

```text
redis unavailable: dial tcp: lookup redsi on 127.0.0.11:53: no such host
 503
```

**Command**

```bash
docker compose logs api 2>&1 | grep redsi | tail -1 | cut -d' ' -f3-
```

**Result**

```text
| 2026/11/21 19:48:06 redis redsi:6379: dial tcp: lookup redsi on 127.0.0.11:53: no such host
```

**Command**

```bash
docker inspect -f '{{range .Config.Env}}{{println .}}{{end}}' course-broken-api-1 | grep REDIS
```

**Result**

```text
REDIS_ADDR=redsi:6379
```

**What you should see.** The proxy now reaches the API, which returns `503` because it cannot resolve `redsi`. `inspect` confirms the misspelled value in `REDIS_ADDR`. Correct it and recreate the API container so it receives the updated environment:

<!-- fails-ok -->

**Command**

```bash
sed -i 's/redsi:6379/redis:6379/' $COMPOSE_FILE
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker compose up -d api 2>&1 | grep -E 'Recreated' | uniq
```

**Result**

```text
 Container course-broken-api-1 Recreated 
```

**Command**

```bash
sleep 3; curl -s -w ' %{http_code}\n' http://host.docker.internal:8887/
```

**Result**

```text
redis unavailable: unexpected reply "-NOAUTH Authentication required."
 503
```

**Command**

```bash
docker compose exec redis redis-cli INCR hits
```

**Result**

```text
NOAUTH Authentication required.
```

**Command**

```bash
docker inspect -f '{{json .Config.Cmd}}' course-broken-redis-1
```

**Result**

```text
["redis-server","--requirepass","change-me"]
```

**What you should see.** The API returns `503` because Redis requires authentication. `redis-cli` also gets `NOAUTH`, and `inspect` shows Redis started with `--requirepass change-me`. The app has no password configured, so remove that option and recreate Redis:

**Command**

```bash
sed -i 's/    command: \["redis-server", "--requirepass", "change-me"\]//' $COMPOSE_FILE
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker compose up -d redis 2>&1 | grep -E 'Recreated' | uniq
```

**Result**

```text
 Container course-broken-redis-1 Recreated 
```

**Command**

```bash
sleep 3; curl -s --retry 5 --retry-all-errors --retry-delay 1 -w ' %{http_code}\n' http://host.docker.internal:8887/
```

**Result**

```text
hello from f60c769a1256, visit 1, version 3.0.0
 200
```

**Command**

```bash
docker compose down 2>&1 | grep -c Removed; unset COMPOSE_FILE
```

**Result**

```text
4
```

**What you should see.** The request now returns `200` and visit 1. The proxy log exposed the wrong port, the API log and configuration exposed the Redis name typo, and Redis's configuration exposed the password requirement. Each fix changed one cause, making it easier to verify the result and continue to the next fault.

## Tasks

### Task 0.7.1: repair a project that never comes up

**Command**

```bash
./lab.sh task setup 0.7.1
```

**Result**

```text
== setup task 0.7.1
Project course-task-broken started from platform-engineering/0-docker/work/task-0.7.1. Port 8898 doesn't answer.
```

> The project `course-task-broken` in `platform-engineering/0-docker/work/task-0.7.1` should serve the `hits` app through nginx on port 8898, with Redis behind it. It never works. Find and fix its faults, edit only that folder's files, and start the project so port 8898 answers with a visit counter.

<details>
<summary>Solution</summary>

`docker compose ps -a` shows Redis `unhealthy` and the API never started, because it waits for a healthy Redis. Redis's health log says `ERR unknown command 'pong'`: the check runs `redis-cli pong` instead of `ping`. The proxy restarts in a loop, and its log says nginx found a directory where it expected a file, because the mount names `./site.conf`, which doesn't exist, so Docker created an empty directory for it; the file is `nginx.conf`.

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/task-0.7.1/compose.yaml ps -a --format '{{.Service}} {{.Status}}'
```

**Result**

```text
api Up 2 seconds (healthy)
proxy Created
redis Up 4 seconds (healthy)
```

**Command**

```bash
perl -pi -e 's/"redis-cli", "pong"/"redis-cli", "ping"/; s#\./site\.conf:#./nginx.conf:#' platform-engineering/0-docker/work/task-0.7.1/compose.yaml
```

**Result**

```text
No terminal output.
```

**Command**

```bash
rm -rf platform-engineering/0-docker/work/task-0.7.1/site.conf
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/task-0.7.1/compose.yaml up -d --wait 2>&1 | tail -1
```

**Result**

```text
 Container course-task-broken-proxy-1 Healthy 
```

</details>

**Command**

```bash
./lab.sh task check 0.7.1
```

**Result**

```text
== check task 0.7.1
  PASS  redis of course-task-broken is healthy
  PASS  the api runs and is healthy
  PASS  the proxy runs without restarts since its last start
  PASS  port 8898 answers with a visit counter
== task 0.7.1: 4 passed, 0 failed
```

### Task 0.7.2: find why a container keeps dying

**Command**

```bash
./lab.sh task setup 0.7.2
```

**Result**

```text
== setup task 0.7.2
course-task-crashy started with --restart on-failure:5.
```

> `course-task-crashy` restarts and dies. Write its exit code to `platform-engineering/0-docker/work/task-0.7.2/exitcode.txt`, then run it again under the same name, image and command so that it stays up.

<details>
<summary>Solution</summary>

The log names the missing variable, and inspect shows the command to keep.

**Command**

```bash
docker inspect -f '{{.State.ExitCode}}' course-task-crashy > platform-engineering/0-docker/work/task-0.7.2/exitcode.txt
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker logs course-task-crashy 2>&1 | tail -1
```

**Result**

```text
CONFIG_URL is not set
```

**Command**

```bash
docker rm -f course-task-crashy
```

**Result**

```text
course-task-crashy
```

**Command**

```bash
docker run -d --name course-task-crashy -e CONFIG_URL=http://config.local/app course/task-crashy:1
```

**Result**

```text
a42cda14030204133a14ff0678f51a7a5224e06ce98778ea9c01a37781d3e83c
```

</details>

**Command**

```bash
./lab.sh task check 0.7.2
```

**Result**

```text
== check task 0.7.2
  PASS  exitcode.txt holds the exit code (4)
  PASS  course-task-crashy runs course/task-crashy:1
  PASS  it stays up
== task 0.7.2: 3 passed, 0 failed
```

### Task 0.7.3: look inside a container without a shell

**Command**

```bash
./lab.sh task setup 0.7.3
```

**Result**

```text
== setup task 0.7.3
course-task-quiet runs. Write its port to platform-engineering/0-docker/work/task-0.7.3/port.txt.
```

> `course-task-quiet` runs the `hits` image, which has no shell, and listens on a port nobody wrote down. Without restarting it, write the TCP port it listens on to `platform-engineering/0-docker/work/task-0.7.3/port.txt`.

<details>
<summary>Solution</summary>

A debug container in the target's network namespace sees its listening sockets.

**Command**

```bash
docker run --rm --network container:course-task-quiet course/nettools:1.0 ss -ltn
```

**Result**

```text
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 0      4096               *:9466            *:*   
```

**Command**

```bash
docker run --rm --network container:course-task-quiet course/nettools:1.0 ss -ltnH | awk '{print $4}' | sed 's/.*://' > platform-engineering/0-docker/work/task-0.7.3/port.txt
```

**Result**

```text
No terminal output.
```

</details>

**Command**

```bash
./lab.sh task check 0.7.3
```

**Result**

```text
== check task 0.7.3
  PASS  course-task-quiet still runs its first start
  PASS  port.txt holds the port it listens on
== task 0.7.3: 2 passed, 0 failed
```

## Investigate

1. A container shows `Exited (137)` and `OOMKilled=false`. What killed it, if not the memory limit?
2. Why did fixing the environment in step 5 need `docker compose up -d api`, while fixing `nginx.conf` needed only `restart`?
3. In step 2 the log of `course-loop` showed four lines. What would `docker logs` show after `docker rm course-loop` and a new `docker run` with the same name?
4. The debug container in step 4 saw the app's files through `/proc/1/root`. Why didn't it use `--volumes-from` or a mount instead?

<details>
<summary>Answers</summary>

1. Exit code 137 means SIGKILL, and something other than the out-of-memory killer sent it: `docker kill`, `docker stop` after its 10-second timeout, as in module 0.1, or a host-level OOM kill of a process without a container limit. `docker events` shows a `kill` action with the signal when Docker sent it.
2. Environment variables, the command and mounts belong to a container's configuration, which Docker fixes when it creates the container, so a change needs a new container, which `up` creates because the definition changed. `nginx.conf` is a file in a bind mount, so the running container already saw the new content, and nginx only had to read it again, which a restart does.
3. Only the new container's output. Logs belong to a container, and `docker rm` deleted them with it, which is why central logging matters: once a container is gone, so is its local log.
4. The image has no volumes to borrow, and the files sit in the container's image layers and writable layer, not in a mount. `/proc/1/root` opens the root filesystem as the target process sees it, whatever its source, which works for any container whose process namespace you share.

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

This removes the containers, broken projects, images built in this module and the work folder.
