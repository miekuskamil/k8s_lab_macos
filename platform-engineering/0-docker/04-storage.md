# Module 0.4: storage

> New to a term here, like volume, bind mount or tmpfs? The [glossary](../glossary.md#docker-and-compose) explains every term in this course.

**Before this module:** [module 0.1](01-containers-and-images.md) for the writable layer, and [module 0.3](03-docker-compose.md), whose Redis kept its counter in a volume. No cluster needed.

**You need:** the toolbox shell, in the repo folder.

Module 0.1 showed that a container's writable layer disappears when the container is removed. That works for temporary files, but not for database files or uploads that must remain. Docker can mount a named volume, a folder from the Docker host, or a tmpfs in memory into a container. Each has different rules for persistence, ownership and access. This module compares the three kinds of mount and then backs up and restores a volume.

Time: about 35 minutes. Adds a few small containers and volumes, under 10 MiB.

**Command**

```bash
./lab.sh reset docker
```

**Result**

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

## Concept: three places a container's folder comes from

A mount makes a folder from outside the image available at a path inside the container. The container reads and writes there, but the data is stored separately from its image and writable layer. The mount type determines where that data lives and how long it remains.

A named volume is managed by Docker and stored on the Docker host's disk, under `/var/lib/docker/volumes/<name>/_data`. It remains after its containers are removed, which makes it useful for database files. A bind mount exposes a Docker-host path inside the container, so changes are visible from both places; it is useful for source code and configuration. A tmpfs uses memory and disappears when the container stops, making it suitable for temporary files or secrets that should not be written to disk.

![Three kinds of mounts: a volume under Docker's data folder, a bind mount of a host path, and tmpfs in memory](../../docs/diagrams/chapters/0.4-mount-types.svg)

Follow the three mounts of one container from the steps below:

1. `/data` is backed by the named volume `course-data`, which Docker stores under `/var/lib/docker/volumes`.
2. `/usr/share/nginx/html` is backed by a repository folder. On a Mac, OrbStack shares that folder with its VM; on Linux, it is a host folder.
3. `/scratch` uses tmpfs in the Docker host's memory and has a size limit.
4. Paths without a mount, such as `/etc`, come from the image and the container's writable layer.

## Concept: what survives what

The table answers the question teams ask after an outage. A tick means the data is still there after the event.

| Event | Writable layer | Named volume | Bind mount | tmpfs |
|---|---|---|---|---|
| `docker restart`, or a crash with a restart policy | ✓ | ✓ | ✓ | ✗ |
| `docker rm` and a new container from the same image | ✗ | ✓ | ✓ | ✗ |
| `docker compose down` | ✗ | ✓ | ✓ | ✗ |
| `docker compose down -v` | ✗ | ✗ | ✓ | ✗ |
| `docker volume rm` | ✗ | ✗ | ✓ | ✗ |
| Docker host reboot | ✓ (if the container stays) | ✓ | ✓ | ✗ |

When an empty volume is mounted over a folder that already has files in the image, Docker copies those files and their owners into the volume. A bind mount does not copy anything; it hides the image's folder behind the host folder, even when that folder is empty. Step 3 compares the two cases, and step 5 shows how copied ownership affects a non-root app.

## The bigger picture: storage in Kubernetes

Kubernetes uses similar storage choices. A PersistentVolumeClaim requests storage that can outlive a pod. `hostPath` exposes a node folder, like a bind mount, and is restricted for ordinary apps because it gives them access to the node's filesystem. An `emptyDir` with `medium: Memory` uses memory like tmpfs. In each case, check who owns the files, what removes them and how to back them up.

## Why this way

**Why does a volume live under `/var/lib/docker` and not in your project folder?** Docker manages the volume separately from the project directory, so it remains when that directory moves or is deleted. The trade-off is that you usually access its files through a container, as step 7 does for the backup.

**Why does a bind mount path refer to the Docker host and not to the toolbox?** The Docker engine creates the mount and must be able to see the source path. The lab exposes the repository to both the toolbox and engine at the same path, so `$PWD` works for both.

**Why tmpfs for scratch data?** It avoids writing temporary data to disk, and a size limit prevents it from using too much memory. The data is lost when the container stops, so do not use it for files that must persist.

## Do it

### 1. A named volume outlives its containers

**Command**

```bash
docker volume create course-data
```

**Result**

```text
course-data
```

**Command**

```bash
docker run --rm -v course-data:/data alpine:3.22.2 sh -c 'echo "saved at $(date +%T)" > /data/note.txt'
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker run --rm -v course-data:/data alpine:3.22.2 cat /data/note.txt
```

**Result**

```text
saved at 15:57:21
```

**Command**

```bash
docker volume inspect -f '{{.Mountpoint}}' course-data
```

**Result**

```text
/var/lib/docker/volumes/course-data/_data
```

**Command**

```bash
docker run --rm --privileged --pid=host alpine:3.22.2 cat /proc/1/root/var/lib/docker/volumes/course-data/_data/note.txt
```

**Result**

```text
saved at 15:57:21
```

**What you should see.** The first container writes the note and exits. Although `--rm` removes that container, the next container can still read the note from `course-data`. `docker volume inspect` shows the host path. The debug container from module 0.1 can read the same file through `/proc/1/root`, because `--pid=host` gives it the host's process view. On a Mac, the path is inside OrbStack's VM, not on the Mac's filesystem.

### 2. A bind mount shows a host folder, both ways

<!-- fails-ok -->

**Command**

```bash
mkdir -p platform-engineering/0-docker/work/site && echo '<h1>from the repo</h1>' > platform-engineering/0-docker/work/site/index.html
```

**Result**

```text
No terminal output.
```

**Command**

```bash
SITE="$PWD/platform-engineering/0-docker/work/site"
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker run -d --name course-site -p 8885:80 -v "$SITE":/usr/share/nginx/html:ro nginx:1.28.0-alpine
```

**Result**

```text
fc39d0c16f6123ab51dd5e8dde2a061dcf2e74622bf8860157337c97d478bd07
```

**Command**

```bash
curl -s --retry 5 --retry-all-errors --retry-delay 1 http://host.docker.internal:8885/
```

**Result**

```text
<h1>from the repo</h1>
```

**Command**

```bash
echo '<h1>changed in the toolbox</h1>' > "$SITE/index.html"; curl -s http://host.docker.internal:8885/
```

**Result**

```text
<h1>changed in the toolbox</h1>
```

**Command**

```bash
docker exec course-site touch /usr/share/nginx/html/new.txt
```

**Result**

```text
touch: /usr/share/nginx/html/new.txt: Read-only file system
```

**Command**

```bash
docker run --rm -v "$SITE":/site alpine:3.22.2 sh -c 'echo from-a-container > /site/c.txt; ls -ln /site'
```

**Result**

```text
total 8
-rw-r--r--    1 0        0               17 Nov 21 15:57 c.txt
-rw-rw-rw-    1 0        0               32 Nov 21 15:57 index.html
```

**Command**

```bash
ls -ln "$SITE"
```

**Result**

```text
total 8
-rw-r--r-- 1 501 20 17 Nov 21 15:57 c.txt
-rw-rw-rw- 1 501 20 32 Nov 21 15:57 index.html
```

**Command**

```bash
docker run --rm --mount type=bind,src=/home/lab/not-on-the-host,dst=/x alpine:3.22.2 true
```

**Result**

```text
docker: Error response from daemon: invalid mount config for type "bind": bind source path does not exist: /home/lab/not-on-the-host.
See 'docker run --help'.
```

**What you should see.**

1. nginx serves the repository file. Editing it in the toolbox changes the page immediately, without rebuilding or restarting the container.
2. `:ro` makes the mount read-only inside the container. The container cannot create a file there, but the toolbox can still edit the host folder.
3. The second container writes a file as root. On a Mac, OrbStack maps the container's owner ID to the Mac user ID; in the recorded run, these appear as `0` and `501`. On Linux, root ownership is preserved on the host, so the ordinary user may need `sudo` to edit or delete the file.
4. The final command fails because `/home/lab` exists only inside the toolbox, not on the Docker host. The engine resolves the bind source on its own host, so the lab uses `$PWD`, a path available to both.

### 3. A volume copies the image's files, a bind mount hides them

**Command**

```bash
docker run --rm -v course-html:/usr/share/nginx/html nginx:1.28.0-alpine ls /usr/share/nginx/html
```

**Result**

```text
50x.html
index.html
```

**Command**

```bash
mkdir -p platform-engineering/0-docker/work/empty
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker run --rm -v "$PWD/platform-engineering/0-docker/work/empty":/usr/share/nginx/html nginx:1.28.0-alpine ls -A /usr/share/nginx/html | wc -l
```

**Result**

```text
0
```

**What you should see.** The first mount creates the empty volume `course-html`, and Docker copies nginx's two default pages into it. The empty bind mount hides the image's directory and shows no files. Docker creates a missing named volume automatically, so a typo in a volume name can create an unintended volume.

### 4. tmpfs: in memory, with a size limit

**Command**

```bash
docker run --rm --tmpfs /scratch:size=16m alpine:3.22.2 sh -c 'df -h /scratch | tail -1; dd if=/dev/zero of=/scratch/f bs=1M count=20 2>&1 | head -1'
```

**Result**

```text
tmpfs                    16.0M         0     16.0M   0% /scratch
dd: error writing '/scratch/f': No space left on device
```

**Command**

```bash
docker run -d --name course-tmp --tmpfs /scratch alpine:3.22.2 sleep 600
```

**Result**

```text
3b7908068ed41d1100e66aea14c5e5813bd123a58b6bfa804cdad9cebd2f7c36
```

**Command**

```bash
docker exec course-tmp sh -c 'echo temp > /scratch/t.txt; echo kept > /kept.txt'
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker restart course-tmp
```

**Result**

```text
course-tmp
```

**Command**

```bash
docker exec course-tmp sh -c 'ls /scratch; cat /kept.txt'
```

**Result**

```text
kept
```

**What you should see.** The tmpfs has a 16 MB limit, so the attempt to write 20 MB fails with `No space left on device`. After the restart, `/scratch` is empty, but the file in the writable layer remains. tmpfs lasts only while the container runs; its writable layer lasts until the container is removed.

### 5. A non-root app and the owner of a volume

Module 0.2 built an image that runs as user 65532. Fresh volumes are owned by root, so a non-root app may not be able to write to one.

<!-- fails-ok -->

**Command**

```bash
docker run --rm --user 1000 -v course-data:/data alpine:3.22.2 touch /data/x
```

**Result**

```text
touch: /data/x: Permission denied
```

**Command**

```bash
printf 'FROM alpine:3.22.2\nLABEL lab.course=docker\nRUN mkdir /data && chown 1000:1000 /data\nUSER 1000\n' | docker build -q -t course/owner:1 -
```

**Result**

```text
sha256:92fd9aca69190855175cbe06f8f62f227d1d43ddc0a47774f22ffa1a85b2253d
```

**Command**

```bash
docker run --rm -v course-owned:/data course/owner:1 sh -c 'touch /data/x && ls -ln /data'
```

**Result**

```text
total 0
-rw-r--r--    1 1000     0                0 Nov 21 15:57 x
```

**What you should see.** User 1000 cannot write to `course-data`, whose directory belongs to root. The `course/owner:1` image creates `/data` and assigns it to user 1000. When a new volume is mounted there, Docker copies that ownership into the volume, so the app can write without changing permissions at run time. Set the mount directory's owner in the image to match the app's user.

### 6. Compose: volumes in a project

In module 0.3, Compose named the `data` volume `course-compose_data` using the project name. Compose also labels project volumes, which makes them easy to list:

**Command**

```bash
docker volume create --label com.docker.compose.project=course-demo course-demo_data
```

**Result**

```text
course-demo_data
```

**Command**

```bash
docker volume ls --filter label=com.docker.compose.project=course-demo --format '{{.Name}}'
```

**Result**

```text
course-demo_data
```

**What you should see.** The volume has the `course-demo` project label. Compose uses its project label to select volumes for `down -v`, rather than removing volumes owned by other projects.

### 7. Back up a volume and restore it

A volume has no direct export command. This temporary container mounts the volume and a host folder, then writes a tar archive into that folder.

**Command**

```bash
BK="$PWD/platform-engineering/0-docker/work/backup"; mkdir -p "$BK"
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker run --rm -v course-data:/data:ro -v "$BK":/backup alpine:3.22.2 tar czf /backup/course-data.tgz -C /data .
```

**Result**

```text
No terminal output.
```

**Command**

```bash
tar tzf "$BK/course-data.tgz"
```

**Result**

```text
./
./note.txt
```

**Command**

```bash
docker volume create course-restored
```

**Result**

```text
course-restored
```

**Command**

```bash
docker run --rm -v course-restored:/data -v "$BK":/backup:ro alpine:3.22.2 tar xzf /backup/course-data.tgz -C /data
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker run --rm -v course-restored:/data alpine:3.22.2 cat /data/note.txt
```

**Result**

```text
saved at 15:57:21
```

**What you should see.** The archive contains `note.txt`, and `course-restored` contains the same note after restore. The source is mounted read-only. For a database, stop writes before copying its files; a live file copy may be inconsistent. Use the database's dump tool for a consistent live backup.

## Tasks

### Task 0.4.1: keep Redis's data across a new container

**Command**

```bash
./lab.sh task setup 0.4.1
```

**Result**

```text
== setup task 0.4.1
No container course-task-redis and no volume course-task-redisdata exist.
```

> Run a container `course-task-redis` from `redis:8.2.2-alpine` whose data folder `/data` lives in a named volume `course-task-redisdata`, so a new container with the same volume finds the data again. Store the key `course` with the value `docker` in it.

<details>
<summary>Solution</summary>

**Command**

```bash
docker run -d --name course-task-redis -v course-task-redisdata:/data redis:8.2.2-alpine
```

**Result**

```text
77e572a0d7d8feb9a6ab33f990707bd46cfe81716019113f5786ceebdf758b01
```

**Command**

```bash
sleep 2; docker exec course-task-redis redis-cli set course docker
```

**Result**

```text
OK
```

**Command**

```bash
docker exec course-task-redis redis-cli save
```

**Result**

```text
OK
```

`save` writes the data to `/data/dump.rdb` at once; Redis also saves on its own on a schedule and when it stops cleanly.

</details>

**Command**

```bash
./lab.sh task check 0.4.1
```

**Result**

```text
== check task 0.4.1
  PASS  course-task-redis runs redis:8.2.2-alpine
  PASS  /data is the named volume course-task-redisdata
  PASS  the key course holds docker
  PASS  a new container on the same volume finds the key
== task 0.4.1: 4 passed, 0 failed
```

### Task 0.4.2: let a non-root app write to a fresh volume

**Command**

```bash
./lab.sh task setup 0.4.2
```

**Result**

```text
== setup task 0.4.2
With a fresh volume, course/task-writer:1 fails:
sh: can't create /data/out.txt: Permission denied
```

> The folder `platform-engineering/0-docker/work/task-0.4.2` holds a Dockerfile for an app that runs as user 1000 and writes `/data/out.txt`. With a fresh volume it fails with `Permission denied`. Change the Dockerfile so it works with a fresh volume and without running as root, build it as `course/task-writer:2`, and run it once as `course-task-writer` with the volume `course-task-out` at `/data`.

<details>
<summary>Solution</summary>

Create `/data` in the image and give it to user 1000 before `USER`; a new volume copies that owner.

**Command**

```bash
cat platform-engineering/0-docker/work/task-0.4.2/Dockerfile
```

**Result**

```text
FROM alpine:3.22.2
LABEL lab.course=docker
USER 1000
CMD ["sh", "-c", "date > /data/out.txt && echo wrote /data/out.txt"]
```

**Command**

```bash
printf 'FROM alpine:3.22.2\nLABEL lab.course=docker\nRUN mkdir -p /data && chown 1000:1000 /data\nUSER 1000\nCMD ["sh", "-c", "date > /data/out.txt && echo wrote /data/out.txt"]\n' > platform-engineering/0-docker/work/task-0.4.2/Dockerfile
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker build -q -t course/task-writer:2 platform-engineering/0-docker/work/task-0.4.2
```

**Result**

```text
sha256:c3e4a944b03b3c3a7494220f742768f64b8caa4479fe65a4d6defcad1d44d068
```

**Command**

```bash
docker run --name course-task-writer -v course-task-out:/data course/task-writer:2
```

**Result**

```text
wrote /data/out.txt
```

</details>

**Command**

```bash
./lab.sh task check 0.4.2
```

**Result**

```text
== check task 0.4.2
  PASS  image course/task-writer:2 runs as user 1000
  PASS  course-task-writer ran course/task-writer:2 and exited 0
  PASS  the volume course-task-out holds out.txt, owned by 1000
  PASS  a brand-new volume works too
== task 0.4.2: 4 passed, 0 failed
```

### Task 0.4.3: back up a volume and restore it into another

**Command**

```bash
./lab.sh task setup 0.4.3
```

**Result**

```text
== setup task 0.4.3
The volume course-task-src holds:
/data/reports/r1.txt
/data/reports/r2.txt
/data/reports/r3.txt
/data/app.conf
```

> The volume `course-task-src` holds some files. Write a gzip-compressed tar archive of its content to `platform-engineering/0-docker/work/task-0.4.3/src.tgz`, then restore the archive into a new volume `course-task-copy`, so both volumes hold the same files.

<details>
<summary>Solution</summary>

**Command**

```bash
T="$PWD/platform-engineering/0-docker/work/task-0.4.3"
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker run --rm -v course-task-src:/data:ro -v "$T":/backup alpine:3.22.2 tar czf /backup/src.tgz -C /data .
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker run --rm -v course-task-copy:/data -v "$T":/backup:ro alpine:3.22.2 tar xzf /backup/src.tgz -C /data
```

**Result**

```text
No terminal output.
```

</details>

**Command**

```bash
./lab.sh task check 0.4.3
```

**Result**

```text
== check task 0.4.3
  PASS  src.tgz is a gzip tar archive with app.conf
  PASS  the volume course-task-copy exists
  PASS  course-task-copy holds the same files as course-task-src
== task 0.4.3: 3 passed, 0 failed
```

## Investigate

1. A teammate runs `docker compose down -v` to "restart cleanly" and the test database is empty afterwards. Which table row explains it, and which command did they want?
2. Why did nginx in step 3 show its default pages with a new volume, while the same volume mounted at the same path in a second, different image shows nginx's files, not the new image's?
3. On a Linux build server, a CI job runs `docker run -v "$PWD":/src golang go build` and the next job fails to delete `/src/bin`. Explain, and name two fixes.
4. Why does a tmpfs mount suit a container's secrets better than a file in a named volume?

<details>
<summary>Answers</summary>

1. The row `docker compose down -v`: `-v` removes the project's named volumes, and the database's files lived in one. `docker compose down` followed by `up`, or simply `docker compose restart`, keeps the volume.
2. Docker copies an image's files into a volume only when the volume is empty, the first time it's mounted. After that the volume holds nginx's files, and any later image sees those, whatever its own folder holds. Volumes belong to the data, not to the image.
3. The container runs as root, and on Linux a bind mount shows the host's real owners, so the build output in `bin` belongs to root and the CI user has no right to delete it. Run the build as the CI user, `--user "$(id -u):$(id -g)"`, or copy the output out with `docker cp` instead of writing into a bind mount. On a Mac with OrbStack the file share maps owners, so the same command seems fine there.
4. A tmpfs never touches a disk, so the secret never lands in `/var/lib/docker`, in a backup of the volume or on a disk that someone images later, and it disappears when the container stops. Module 0.6 shows how Compose secrets use the same idea.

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

This removes the containers, `course-` volumes, the `course/owner` image and the work folder, including the backup archive.
