# Module 0.3: Docker Compose

> New to a term here, like service, project or healthcheck? The [glossary](../glossary.md#docker-and-compose) explains every term in this course.

**Before this module:** [module 0.2](02-building-images.md), which builds the `hits` app this module runs. No cluster needed.

**You need:** the toolbox shell, in the repo folder. Docker downloads `redis:8.2.2-alpine` (about 30 MB) the first time.

The `hits` app needs Redis to share its counter, and nginx will send requests to the app. Running each container by hand means remembering its options and starting services in the right order. Compose keeps this setup in `compose.yaml` and manages it as one project. In this module you will start the app, Redis and nginx, then check how Compose handles readiness, variables, optional services and scaling.

Time: about 45 minutes. Adds four containers, about 30 MiB together.

**Command**

```bash
./lab.sh reset docker
```

**Result**

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

## Concept: a project is a set of services on its own network

Each entry under `services:` tells Compose what container to run. The file names this project `course-compose`, and Compose creates the network `course-compose_default` for its services. Docker's DNS server resolves service names on that network: the proxy can reach `api`, and the app can reach `redis`, without fixed IP addresses. Containers outside the project network cannot use those names.

Only the proxy publishes port `8884` on the Docker host. The API and Redis have no published ports, so outside clients enter through the proxy. The project also owns the named volume `data` for Redis; it survives container replacement, as module 0.4 explains.

![A Compose project: three services on the project network, one published port, a named volume](../../docs/diagrams/chapters/0.3-compose-project.svg)

Follow one request:

1. `curl` calls port 8884 on the Docker host, and Docker forwards the request to port 80 in the proxy container.
2. nginx asks Docker's DNS server at `127.0.0.11` for `api` and gets the address of an API container.
3. The API asks the same DNS server for `redis` and sends it `INCR hits`.
4. Redis writes the counter to its append-only file in the `data` volume.

## Concept: start order needs healthchecks

`depends_on` sets the order in which Compose starts services, but a running container may not be ready to accept requests. Redis may still be loading data when the app connects. Setting `condition: service_healthy` makes Compose wait for a passing healthcheck. In this project Redis checks with `redis-cli ping`; the API uses the image's `/hits healthcheck`.

![Start order: each service waits until the one it depends on reports healthy](../../docs/diagrams/chapters/0.3-start-order.svg)

1. Compose creates the network, volume and containers.
2. It starts Redis and checks every two seconds until `redis-cli ping` returns `PONG`.
3. Compose starts the API after Redis is healthy. The API's check calls `/healthz`, which also checks Redis.
4. Compose starts the proxy after the API is healthy, so the first request can reach a ready service.

Healthchecks continue after startup. In step 4, stopping Redis makes the API's `/healthz` fail; after three failed checks Docker marks the API `unhealthy`, which appears in `docker compose ps`.

## The bigger picture: Compose and Kubernetes

Compose runs a group of containers on one machine, such as a laptop or a CI worker. On a cluster, Kubernetes provides similar pieces: a Deployment runs the app, a Service gives it a stable DNS name, a readiness probe checks when it can receive traffic, and a PersistentVolumeClaim requests storage. Kubernetes has no `depends_on`, so apps must retry connections while their dependencies start. That retry behavior is useful in Compose as well.

## Why this way

**Why let the image define the API's healthcheck?** The image can provide a check wherever it runs, whether under Compose or `docker run`. Add `healthcheck:` in `compose.yaml` only when that project needs a different check.

**Why does nginx need `resolver 127.0.0.11` and a variable?** nginx normally resolves the name in `proxy_pass` when it starts. With the variable and resolver, it asks Docker's DNS server again every five seconds. This lets nginx discover API containers added by scaling; without it, nginx may keep using the first address it found.

**Why keep values in `.env`?** The same Compose file can use different ports and app versions without being edited. A shell variable takes priority over `.env`, so CI can set a value for one run.

**Why a profile for the debug container?** It keeps an occasional tool documented with the project but out of the default `docker compose up`. Start it only when you activate its profile.

## Do it

### 1. Look at the project

The work folder contains a copy of the app and the Compose project; its build context points to that copy. Setting `COMPOSE_FILE` lets the commands run from the repository folder without repeating the file path.

**Command**

```bash
mkdir -p platform-engineering/0-docker/work && cp -r platform-engineering/0-docker/lab/app platform-engineering/0-docker/lab/compose platform-engineering/0-docker/work/
```

**Result**

```text
No terminal output.
```

**Command**

```bash
export COMPOSE_FILE=platform-engineering/0-docker/work/compose/compose.yaml
```

**Result**

```text
No terminal output.
```

**Command**

```bash
cat $COMPOSE_FILE
```

**Result**

```text
# The hits app behind a proxy, with Redis for the shared counter (module 0.3).
name: course-compose

services:
  proxy:
    image: nginx:1.28.0-alpine
    ports:
      - "${PROXY_PORT:-8884}:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      api:
        condition: service_healthy

  api:
    build:
      context: ../app
      args:
        VERSION: ${APP_VERSION:-dev}
    image: course/hits:${APP_VERSION:-dev}
    environment:
      REDIS_ADDR: redis:6379
    # No healthcheck here: the image's HEALTHCHECK (/hits healthcheck) applies.
    depends_on:
      redis:
        condition: service_healthy

  redis:
    image: redis:8.2.2-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 2s
      timeout: 2s
      retries: 5

  # Started only with --profile debug: a small shell on the same network.
  debug:
    image: alpine:3.22.2
    profiles: [debug]
    command: ["sleep", "infinity"]

volumes:
  data:
```

**Command**

```bash
cat platform-engineering/0-docker/work/compose/.env
```

**Result**

```text
# Compose reads this file from the project folder and fills ${...} in compose.yaml with it.
# A variable set in your shell wins over the value here.
APP_VERSION=2.0.0
PROXY_PORT=8884
```

**Command**

```bash
docker compose config --services
```

**Result**

```text
redis
api
proxy
```

**Command**

```bash
docker compose config | grep -E 'image: course|VERSION|published'
```

**Result**

```text
    image: course/hits:2.0.0
        VERSION: 2.0.0
        published: "8884"
```

**What you should see.** The file defines four services, but `config --services` lists three because the `debug` profile is inactive. `docker compose config` shows the resolved values from `.env`: image `course/hits:2.0.0`, build argument `VERSION=2.0.0`, and published port `8884`.

### 2. Start it and watch the order

**Command**

```bash
docker compose up -d --build 2>&1 | grep -E 'Built|Started|Healthy|Waiting' | uniq
```

**Result**

```text
 Image course/hits:2.0.0 Built 
 Container course-compose-redis-1 Started 
 Container course-compose-redis-1 Waiting 
 Container course-compose-redis-1 Healthy 
 Container course-compose-api-1 Started 
 Container course-compose-api-1 Waiting 
 Container course-compose-api-1 Healthy 
 Container course-compose-proxy-1 Started 
```

**Command**

```bash
docker compose ps --format 'table {{.Service}}\t{{.Status}}\t{{.Ports}}'
```

**Result**

```text
SERVICE   STATUS                   PORTS
api       Up 2 seconds (healthy)   8000/tcp
proxy     Up Less than a second    0.0.0.0:8884->80/tcp, [::]:8884->80/tcp
redis     Up 4 seconds (healthy)   6379/tcp
```

**Command**

```bash
for i in 1 2 3; do curl -s --retry 5 --retry-all-errors --retry-delay 1 http://host.docker.internal:8884/; done
```

**Result**

```text
hello from 672ea65f82a2, visit 1, version 2.0.0
hello from 672ea65f82a2, visit 2, version 2.0.0
hello from 672ea65f82a2, visit 3, version 2.0.0
```

**What you should see.** Compose builds the API, starts Redis and waits for it to become healthy before starting the API. It then waits for the API before starting the proxy. The proxy has no healthcheck, so `ps` shows only `Up`. All three requests reach the same API in this run, while Redis keeps the counter shared.

### 3. Names on the project network

**Command**

```bash
docker network ls --filter name=course-compose --format '{{.Name}} {{.Driver}}'
```

**Result**

```text
course-compose_default bridge
```

**Command**

```bash
docker compose exec proxy nslookup api. 127.0.0.11 2>/dev/null | grep -A1 'Name:'
```

**Result**

```text
Name:	api
Address: 192.168.148.3
```

**Command**

```bash
docker compose exec proxy cat /etc/resolv.conf | grep nameserver
```

**Result**

```text
nameserver 127.0.0.11
```

**Command**

```bash
docker run --rm alpine:3.22.2 sh -c 'nslookup api >/dev/null 2>&1 && echo found || echo "api: no such name"'
```

**Result**

```text
api: no such name
```

**What you should see.** Compose created the bridge network `course-compose_default`. From the proxy, `api.` resolves to an address on that network. The final dot requests the exact name rather than letting a DNS search domain add a suffix. Docker puts `127.0.0.11` in the container's resolver settings. A container on the default network cannot resolve `api`, because Compose service names are available only on the project network. Module 0.5 traces this DNS path.

### 4. Break Redis and watch the healthchecks

**Command**

```bash
docker compose stop redis
```

**Result**

```text
 Container course-compose-redis-1 Stopping 
 Container course-compose-redis-1 Stopped 
```

**Command**

```bash
sleep 20; docker compose ps -a --format 'table {{.Service}}\t{{.Status}}'
```

**Result**

```text
SERVICE   STATUS
api       Up 23 seconds (unhealthy)
proxy     Up 20 seconds
redis     Exited (0) 20 seconds ago
```

**Command**

```bash
curl -s -w ' %{http_code}\n' http://host.docker.internal:8884/
```

**Result**

```text
redis unavailable: dial tcp: lookup redis on 127.0.0.11:53: no such host
 503
```

**Command**

```bash
docker inspect -f '{{range .State.Health.Log}}{{.ExitCode}} {{.Output}}{{end}}' course-compose-api-1 | tail -2
```

**Result**

```text
1 unhealthy
```

**Command**

```bash
docker compose start redis && sleep 6 && curl -s http://host.docker.internal:8884/
```

**Result**

```text
 Container course-compose-redis-1 Starting 
 Container course-compose-redis-1 Started 
hello from 672ea65f82a2, visit 4, version 2.0.0
```

**What you should see.** With Redis stopped, the API's checks fail and Docker marks it `unhealthy` after about 15 to 20 seconds. The proxy still sends requests, and the API returns `503` because Docker DNS no longer has a running `redis` container to resolve. The health log records the failed check. Starting Redis makes the API healthy again, and the counter continues at 4 because Redis stored it in the `data` volume. Compose reports unhealthy status but does not restart a container for that reason alone.

### 5. Variables: .env and the shell

**Command**

```bash
APP_VERSION=2.1.0 docker compose config | grep -E 'image: course|VERSION'
```

**Result**

```text
    image: course/hits:2.1.0
        VERSION: 2.1.0
```

**Command**

```bash
APP_VERSION=2.1.0 docker compose up -d --build api 2>&1 | grep -E 'Built|Recreated|Started' | uniq
```

**Result**

```text
 Image course/hits:2.1.0 Built 
 Container course-compose-api-1 Recreated 
 Container course-compose-api-1 Started 
```

**Command**

```bash
curl -s --retry 5 --retry-all-errors --retry-delay 1 http://host.docker.internal:8884/
```

**Result**

```text
hello from 519cb8f88a8d, visit 5, version 2.1.0
```

**What you should see.** The shell value `APP_VERSION=2.1.0` overrides `.env`. Compose builds `course/hits:2.1.0` and replaces the API container; Redis and the proxy keep running. The shared counter continues, and the proxy still reaches the API by its service name.

### 6. Scale the API

**Command**

```bash
APP_VERSION=2.1.0 docker compose up -d --scale api=3 2>&1 | grep -E 'api-[0-9]+ +Started' | uniq
```

**Result**

```text
 Container course-compose-api-2 Started 
 Container course-compose-api-3 Started 
```

**Command**

```bash
docker compose exec proxy nslookup api. 127.0.0.11 2>/dev/null | grep -c '^Address: '
```

**Result**

```text
3
```

**Command**

```bash
sleep 6; for i in $(seq 1 9); do curl -s http://host.docker.internal:8884/; done | awk '{print $3}' | sort | uniq -c
```

**Result**

```text
      2 519cb8f88a8d,
      3 751cb7d8bdcf,
      4 b37797376a5d,
```

**What you should see.** Compose adds `api-2` and `api-3`, and Docker DNS returns three addresses for `api`. After its five-second cache expires, nginx refreshes the addresses and sends requests to the API copies. The counts may not split evenly because some early requests can still use the first address. Redis keeps one shared counter for all copies.

### 7. A profile for the tools you need sometimes

**Command**

```bash
docker compose --profile debug up -d debug 2>&1 | grep -E 'debug-1 +Started' | uniq
```

**Result**

```text
 Container course-compose-debug-1 Started 
```

**Command**

```bash
docker compose exec debug wget -qO- http://api:8000/healthz
```

**Result**

```text
ok
```

**Command**

```bash
docker compose exec debug wget -qO- http://proxy/ | cut -d, -f2,3
```

**Result**

```text
 visit 15, version 2.1.0
```

**What you should see.** The `debug` container joins the project network and can call the API directly. Comparing that result with a request through nginx helps tell whether a fault is in the proxy or the app. The profile keeps this container out of the default start.

### 8. Stop, start again, and remove

**Command**

```bash
docker compose --profile debug down 2>&1 | grep -E 'Removed' | uniq | sort
```

**Result**

```text
 Container course-compose-api-1 Removed 
 Container course-compose-api-2 Removed 
 Container course-compose-api-3 Removed 
 Container course-compose-debug-1 Removed 
 Container course-compose-proxy-1 Removed 
 Container course-compose-redis-1 Removed 
 Network course-compose_default Removed 
```

**Command**

```bash
docker volume ls --filter name=course-compose --format '{{.Name}}'
```

**Result**

```text
course-compose_data
```

**Command**

```bash
APP_VERSION=2.1.0 docker compose up -d 2>&1 | grep -c Started; curl -s --retry 5 --retry-all-errors --retry-delay 1 http://host.docker.internal:8884/
```

**Result**

```text
3
hello from 100ebe04b3bc, visit 16, version 2.1.0
```

**Command**

```bash
docker compose down -v 2>&1 | grep -E 'Volume|Network' | uniq
```

**Result**

```text
 Volume course-compose_data Removing 
 Network course-compose_default Removing 
 Volume course-compose_data Removed 
 Network course-compose_default Removed 
```

**What you should see.** `down` removes the containers and network but leaves `course-compose_data`, so the counter is still there after `up`. `down -v` also deletes the volume and its data. Use that option only when you intend to remove the stored data.

## Tasks

### Task 0.3.1: wait for a healthy database

**Command**

```bash
./lab.sh task setup 0.3.1
```

**Result**

```text
== setup task 0.3.1
Edit platform-engineering/0-docker/work/task-0.3.1/compose.yaml, then start it with docker compose -f platform-engineering/0-docker/work/task-0.3.1/compose.yaml up -d
```

> The folder `platform-engineering/0-docker/work/task-0.3.1` holds a `compose.yaml` for the project `course-task-compose` with the `hits` app and Redis. The app starts before Redis is ready. Give Redis a healthcheck with `redis-cli ping`, make the app wait until Redis is healthy, publish the app's port 8000 on port 8893 of the Docker host, and start the project.

<details>
<summary>Solution</summary>

A `healthcheck` on `redis`, `depends_on` with `condition: service_healthy` on `app`, and a `ports` entry.

**Command**

```bash
cp platform-engineering/0-docker/work/task-0.3.1/solution.yaml platform-engineering/0-docker/work/task-0.3.1/compose.yaml
```

**Result**

```text
No terminal output.
```

**Command**

```bash
cat platform-engineering/0-docker/work/task-0.3.1/compose.yaml
```

**Result**

```text
name: course-task-compose

services:
  app:
    image: course/hits:task
    environment:
      REDIS_ADDR: redis:6379
    ports:
      - "8893:8000"
    depends_on:
      redis:
        condition: service_healthy

  redis:
    image: redis:8.2.2-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 2s
      timeout: 2s
      retries: 5
```

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/task-0.3.1/compose.yaml up -d --wait 2>&1 | tail -3
```

**Result**

```text
 Container course-task-compose-app-1 Waiting 
 Container course-task-compose-redis-1 Healthy 
 Container course-task-compose-app-1 Healthy 
```

`setup` leaves a `solution.yaml` next to the task file only so that `task solve` has something to copy; try it yourself first.

</details>

**Command**

```bash
./lab.sh task check 0.3.1
```

**Result**

```text
== check task 0.3.1
  PASS  redis of course-task-compose runs and is healthy
  PASS  its healthcheck runs redis-cli ping
  PASS  app waits for redis to be healthy
  PASS  port 8893 answers with the shared counter
== task 0.3.1: 4 passed, 0 failed
```

### Task 0.3.2: three copies behind the proxy

**Command**

```bash
./lab.sh task setup 0.3.2
```

**Result**

```text
== setup task 0.3.2
course-compose-api-1 Up 2 seconds (healthy)
course-compose-proxy-1 Up Less than a second
course-compose-redis-1 Up 5 seconds (healthy)
```

> The project `course-compose` from this module runs again from `platform-engineering/0-docker/work/compose`, with one API container. Run three copies of the API, without changing `compose.yaml`, so that the proxy on port 8884 spreads requests over all three.

<details>
<summary>Solution</summary>

`--scale` sets the number of containers for a service, and the proxy finds them through Docker's DNS server.

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/compose/compose.yaml up -d --scale api=3 --wait 2>&1 | tail -1
```

**Result**

```text
 Container course-compose-api-1 Healthy 
```

**Command**

```bash
sleep 6; for i in $(seq 1 9); do curl -s http://host.docker.internal:8884/; done | awk '{print $3}' | sort | uniq -c
```

**Result**

```text
      4 c7a1c3ecd32e,
      4 d1c5f3e631da,
      1 e7cf1e1e3528,
```

</details>

**Command**

```bash
./lab.sh task check 0.3.2
```

**Result**

```text
== check task 0.3.2
  PASS  three api containers of course-compose run
  PASS  compose.yaml still names one api service with no replicas setting
  PASS  requests through the proxy reach all three (3 different hostnames)
== task 0.3.2: 3 passed, 0 failed
```

### Task 0.3.3: keep a tool out of the default start

**Command**

```bash
./lab.sh task setup 0.3.3
```

**Result**

```text
== setup task 0.3.3
Edit platform-engineering/0-docker/work/task-0.3.3/compose.yaml and add platform-engineering/0-docker/work/task-0.3.3/.env, then start the project.
```

> The folder `platform-engineering/0-docker/work/task-0.3.3` holds a `compose.yaml` with a service `web` and a service `tools`. Change it so that `docker compose up` starts only `web`, and `tools` starts only with the profile `debug`. Also make the published port of `web` come from the variable `WEB_PORT`, with the value `8894` in the project's `.env` file, and start the project.

<details>
<summary>Solution</summary>

`profiles: [debug]` on `tools`, `${WEB_PORT}` in the port mapping, and an `.env` file next to `compose.yaml`.

**Command**

```bash
cp platform-engineering/0-docker/work/task-0.3.3/solution.yaml platform-engineering/0-docker/work/task-0.3.3/compose.yaml
```

**Result**

```text
No terminal output.
```

**Command**

```bash
echo WEB_PORT=8894 > platform-engineering/0-docker/work/task-0.3.3/.env
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/task-0.3.3/compose.yaml up -d --wait 2>&1 | tail -1
```

**Result**

```text
 Container course-task-profiles-web-1 Healthy 
```

**Command**

```bash
docker compose -f platform-engineering/0-docker/work/task-0.3.3/compose.yaml config --services
```

**Result**

```text
web
```

</details>

**Command**

```bash
./lab.sh task check 0.3.3
```

**Result**

```text
== check task 0.3.3
  PASS  without a profile, the project lists only web
  PASS  with --profile debug, it lists tools too
  PASS  .env sets WEB_PORT=8894
  PASS  compose.yaml reads the port from WEB_PORT
  PASS  web runs and answers on port 8894
  PASS  no tools container runs
== task 0.3.3: 6 passed, 0 failed
```

## Investigate

1. In step 4 the API turned `unhealthy`, yet the proxy kept sending it requests. Why, and what in Kubernetes behaves differently?
2. A teammate removes `condition: service_healthy` from the API's `depends_on` and keeps only `depends_on: [redis]`. What changes at start, and why does it often seem to work anyway?
3. Step 6 scaled the API to three. Why does scaling the proxy the same way fail?
4. After `docker compose down` in step 8 you ran `up` and the counter continued. Name the one object that made that possible and the command that would have lost the count.

<details>
<summary>Answers</summary>

1. Docker's health status is information only: Docker records it and Compose uses it at start, but nothing removes an unhealthy container from DNS or from nginx's rotation. In Kubernetes a failing readiness probe removes the pod from its Service's endpoints, so traffic stops reaching it, and a failing liveness probe restarts it.
2. Compose then waits only until the Redis container has started, not until Redis answers. Redis starts in milliseconds on an empty volume, so the API usually wins no race and it seems to work; with a large data file or a slow disk, the API's first requests fail with `redis unavailable`. The app's own retries are the robust fix, the health condition the convenient one.
3. All copies would try to publish the same host port, `8884`, and only one process may listen on a port, so Docker refuses the second container with `port is already allocated`. Services you scale shouldn't publish fixed ports; put one proxy or load balancer in front of them, as here.
4. The named volume `course-compose_data`, which `down` keeps. `docker compose down -v`, or `docker volume rm course-compose_data`, deletes it with the count.

</details>

## Clean up

**Command**

```bash
unset COMPOSE_FILE
```

**Result**

```text
No terminal output.
```

**Command**

```bash
./lab.sh reset docker
```

**Result**

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

This removes the projects, networks, volumes, `course/hits` images and work folder. The `redis:8.2.2-alpine` image remains for later modules.
