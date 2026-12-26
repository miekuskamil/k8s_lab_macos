# Module 0.5: networking in depth

> New to a term here, like veth pair, bridge, masquerade or conntrack? The [glossary](../glossary.md#docker-and-compose) explains every term in this course.

**Before this module:** [module 0.1](01-containers-and-images.md) for namespaces and the privileged debug container, and [module 0.3](03-docker-compose.md) for networks and service names. No cluster needed.

**You need:** the toolbox shell, in the repo folder, and internet access. You build a small debug image with the Linux network tools, about 15 MB.

Docker networking usually works without much setup, so its path is easy to miss until a connection fails. A timeout, an unreachable published port or an unexpected firewall result can come from different stages of the same packet path. This module follows packets through the Docker host's interfaces, routes and firewall rules. You will inspect a container's virtual cable and bridge, check Docker DNS, then trace traffic between containers, across networks, to the internet and through a published port.

Time: about 75 minutes. Adds a handful of small containers, under 50 MiB together.

**Command**

```bash
./lab.sh reset docker
```

**Result**

```text
Removing the Docker track's containers, networks, volumes and images
Done. No course containers, networks or volumes are left.
```

## Concept: a bridge, a veth pair per container, and a network namespace each

Module 0.1 showed that a container has its own network namespace, with separate interfaces, addresses, routes and firewall rules. Docker connects that namespace to the host with a veth pair, a virtual link with two ends. One end appears inside the container as `eth0`; the other remains on the Docker host and connects to a bridge, a virtual switch in the kernel.

Each default Docker bridge network has its own bridge interface. The built-in network uses `docker0`; a new network gets a bridge named `br-` followed by part of its ID. The bridge's address is the network gateway; in the recorded run it is `192.168.148.1`. Containers send traffic for other subnets to this gateway. Same-network traffic is switched between veth ports, while traffic to other networks is routed by the host and may have its address rewritten.

![One bridge network: each container's eth0 is one end of a veth pair whose other end plugs into the bridge](../../docs/diagrams/chapters/0.5-bridge.svg)

Follow a request from `course-a` to the nginx in `course-b` on the same network:

1. course-a resolves `course-b` to `192.168.148.3`. Because that address is on the same subnet, the route uses `eth0`.
2. The packet crosses course-a's veth pair and enters the host through the veth interface.
3. The bridge uses the destination MAC address, learned through ARP, to send the frame to course-b's veth.
4. The frame reaches course-b's `eth0`; nginx replies along the reverse path. The addresses do not change.

## Concept: Docker's DNS server lives inside each container

Containers on a user-created network can resolve each other by name; the default `docker0` network does not provide this DNS service. Docker sets the container's resolver to `127.0.0.11` in `/etc/resolv.conf`. That loopback address stays inside the container's namespace. Docker adds NAT rules there to redirect DNS requests from port 53 to a random port where `dockerd` listens in the same namespace. The daemon answers container names from Docker's records and forwards other names to the host's DNS servers.

![Docker's embedded DNS: a NAT rule in the container's namespace sends port 53 to a dockerd socket in the same namespace](../../docs/diagrams/chapters/0.5-dns.svg)

1. A program in course-a asks `127.0.0.11:53` to resolve `course-b`.
2. The namespace's `DOCKER_OUTPUT` chain redirects the request to dockerd's socket. In the recorded run, UDP uses port `48364`.
3. dockerd returns course-b's address, or forwards an unknown name such as `example.com` to the host's DNS servers.
4. `DOCKER_POSTROUTING` changes the reply's source port back to 53, so the program sees a response from `127.0.0.11:53`.

## Concept: leaving the host with masquerade, entering with DNAT

A container address such as `192.168.148.2` is private to the Docker host. The router outside the host does not know how to send a reply to it. For internet traffic, Docker adds a `POSTROUTING` rule that changes the packet's source to the host's address. This is masquerading. Connection tracking, or conntrack, records the original and changed addresses so the kernel can send the reply back to the container.

Published ports use destination NAT in the other direction. With `-p 8886:80`, Docker adds a DNAT rule so traffic for host port 8886 is sent to port 80 on the container. A filter rule allows that traffic through. Traffic from the host itself to `localhost:8886` does not follow the same NAT path, so Docker uses a userland proxy to accept the connection and open one to the container. The proxy is `docker-proxy` on Linux and OrbStack's agent on a Mac.

![The NAT rules: masquerade on the way out, DNAT on the way in, conntrack remembering both](../../docs/diagrams/chapters/0.5-nat.svg)

Outbound, course-a calls `example.com`:

1. The packet crosses the veth and bridge. The host route sends it to the default gateway through `eth0`.
2. Docker's `MASQUERADE` rule in `POSTROUTING` changes the source address to the address on `eth0`.
3. conntrack records both address pairs and reverses the change on the reply to course-a.

Inbound, a client calls port 8886 of the Docker host:

4. The `DOCKER` DNAT rule in `PREROUTING` changes the destination to the container address and port 80.
5. A `FORWARD` rule accepts the packet, and the bridge delivers it to the container.
6. A host-local client uses the userland proxy instead. The container log can therefore show a different source address.

## The bigger picture: the same plumbing under Kubernetes

Kubernetes uses similar packet paths. A CNI plugin connects pods to the node; kube-proxy or the CNI sets up Service forwarding, and the node may masquerade traffic leaving the cluster. Module [3.16](../3-istio/16-life-of-an-outbound-request.md) follows a request through these layers in the lab. Implementations change: Docker can use nftables, and CNIs such as Cilium can use eBPF instead of long iptables chains. The troubleshooting questions remain: which interface did the packet use, what changed its address, and where is that rule?

## Why this way

**Why a bridge and veth pairs instead of giving containers real network cards?** A host can run many containers with only a few physical interfaces. Veth pairs and bridges connect them without adding devices to the physical network, while container addresses stay on the host's private networks.

**Why does the default `docker0` network have no names?** It keeps older Docker behavior for compatibility. User-created networks and Compose project networks provide DNS names, so use those for applications.

**Why masquerade and not plain routing?** Routing would require upstream routers to know each container subnet. Masquerading uses the host's address instead, so no route needs to be added outside the host.

**Why does Docker drop traffic between its networks?** Docker uses networks to separate groups of containers. A database should be reachable from its own app, not every container on the host. Docker 29 uses rules in the `raw` table to drop packets arriving for a container through the wrong bridge.

## Do it

### 1. A debug container on the Docker host

The toolbox has its own network namespace, separate from the Docker host. This privileged debug container uses `--net=host` and `--pid=host` to inspect the host's network and processes, as in module 0.1. On a Mac, the Docker host is OrbStack's Linux VM. The `onhost` function avoids repeating the container options.

**Command**

```bash
docker build -q -t course/nettools:1.0 platform-engineering/0-docker/lab/nettools
```

**Result**

```text
sha256:b0c2dc2f099f7cec3ca25c971af4d20a4a47f7a28f4f28003fefbc2329d4fe84
```

**Command**

```bash
onhost() { docker run --rm --privileged --net=host --pid=host course/nettools:1.0 "$@"; }
```

**Result**

```text
No terminal output.
```

**Command**

```bash
onhost iptables -V
```

**Result**

```text
iptables v1.8.11 (nf_tables)
```

**Command**

```bash
docker network ls --filter driver=bridge --format '{{.Name}}'
```

**Result**

```text
bridge
infra_default
k3d-k8s-lab
k8s-lab-toolbox_default
kind
```

**Command**

```bash
docker network inspect bridge -f '{{range .IPAM.Config}}{{.Subnet}} gateway {{.Gateway}}{{end}}'
```

**Result**

```text
192.168.215.0/24 gateway 192.168.215.1
```

**Command**

```bash
onhost ip -br addr show docker0
```

**Result**

```text
docker0          DOWN           192.168.215.1/24 fe80::9804:c3ff:fed5:176/64 
```

**What you should see.** `iptables` reports the `nf_tables` backend used by Docker, so the following commands inspect active rules. The default `bridge` subnet is `192.168.215.0/24` on the recorded OrbStack setup and `172.17.0.0/16` on a Linux Docker host. Its gateway is assigned to `docker0`. The other listed bridges belong to the lab's clusters and toolbox.

### 2. Find a container's veth pair

<!-- fails-ok -->

**Command**

```bash
docker run -d --name course-a alpine:3.22.2 sleep 3600
```

**Result**

```text
9923b401e52927cc3f03e7f24039288bf52d1b5fa34c1da3a050df043c746f6e
```

**Command**

```bash
docker run -d --name course-b nginx:1.28.0-alpine
```

**Result**

```text
7b6319bfb7864c700572045cce97959d8e516e266584c1a17b1485df958f42eb
```

**Command**

```bash
docker exec course-a ip -4 -o addr show eth0 | awk '{print $2, $4}'
```

**Result**

```text
eth0 192.168.215.2/24
```

**Command**

```bash
docker exec course-a ip route
```

**Result**

```text
default via 192.168.215.1 dev eth0 
192.168.215.0/24 dev eth0 scope link  src 192.168.215.2 
```

**Command**

```bash
IDX=$(docker exec course-a cat /sys/class/net/eth0/iflink); echo $IDX
```

**Result**

```text
1414
```

**Command**

```bash
onhost ip -o link | awk -F': ' -v i="$IDX" '$1==i {print $2}'
```

**Result**

```text
vetha49114f@if3
```

**Command**

```bash
onhost bridge link show master docker0 | awk '{print $2}' | cut -d@ -f1
```

**Result**

```text
vetha49114f
veth95faf76
```

**Command**

```bash
docker exec course-a ping -c1 -W1 course-b
```

**Result**

```text
ping: bad address 'course-b'
```

**What you should see.**

1. course-a's `eth0` has an address on the default network. Its route table sends local-subnet traffic directly and other traffic to the gateway on `docker0`.
2. `/sys/class/net/eth0/iflink` gives the host-side interface number. The matching host interface is a veth with a generated name.
3. `bridge link` lists the veth interfaces attached to `docker0`.
4. `ping course-b` fails with `bad address`. The default network has no service-name DNS, so course-a's configured DNS does not know that name.

### 3. A network of your own, and Docker's DNS server

**Command**

```bash
docker rm -f course-a course-b
```

**Result**

```text
course-a
course-b
```

**Command**

```bash
docker network create course-net
```

**Result**

```text
a378543de3114a94a7c5ed6317321c7602acee9db5fc82a5136f7f2b07e35f8e
```

**Command**

```bash
BR=br-$(docker network inspect -f '{{slice .Id 0 12}}' course-net); echo $BR
```

**Result**

```text
br-a378543de311
```

**Command**

```bash
onhost ip -br addr show $BR
```

**Result**

```text
br-a378543de311  DOWN           192.168.148.1/24 
```

**Command**

```bash
docker run -d --name course-a --network course-net alpine:3.22.2 sleep 3600
```

**Result**

```text
498f875b7876d018248f6b23a05a5dd7b03a846dbd4a71b3010d4f8d8cdc7b56
```

**Command**

```bash
docker run -d --name course-b --network course-net nginx:1.28.0-alpine
```

**Result**

```text
63aaaedbb3c51cc54c143d929f313070e35492a69298d45261143fe56e3036fc
```

**Command**

```bash
docker exec course-a grep -v '^#' /etc/resolv.conf
```

**Result**

```text
nameserver 127.0.0.11
options ndots:0
```

**Command**

```bash
docker exec course-a getent hosts course-b
```

**Result**

```text
192.168.148.3     course-b  course-b
```

**Command**

```bash
PIDA=$(docker inspect -f '{{.State.Pid}}' course-a)
```

**Result**

```text
No terminal output.
```

**Command**

```bash
onhost nsenter -t $PIDA -n iptables -t nat -S | grep -E 'DNAT|SNAT'
```

**Result**

```text
-A DOCKER_OUTPUT -d 127.0.0.11/32 -p tcp -m tcp --dport 53 -j DNAT --to-destination 127.0.0.11:43949
-A DOCKER_OUTPUT -d 127.0.0.11/32 -p udp -m udp --dport 53 -j DNAT --to-destination 127.0.0.11:45090
-A DOCKER_POSTROUTING -s 127.0.0.11/32 -p tcp -m tcp --sport 43949 -j SNAT --to-source :53
-A DOCKER_POSTROUTING -s 127.0.0.11/32 -p udp -m udp --sport 45090 -j SNAT --to-source :53
```

**Command**

```bash
onhost nsenter -t $PIDA -n ss -lntup | awk '{print $1, $5, $7}'
```

**Result**

```text
Netid Local Peer
udp 127.0.0.11:45090 users:(("dockerd",pid=13,fd=99))
tcp 127.0.0.11:43949 users:(("dockerd",pid=13,fd=103))
```

**What you should see.**

1. Docker created a bridge for the new network, with its own subnet and gateway. The recorded gateway is `192.168.148.1/24`.
2. course-a's `/etc/resolv.conf` points to `127.0.0.11`; `getent hosts course-b` resolves the service name. BusyBox `nslookup course-b` may append a host search domain and fail. A trailing dot in `course-b.` requests the exact name.
3. `nsenter -t $PIDA -n` runs `iptables` in course-a's namespace. The rules redirect DNS on port 53 to separate random TCP and UDP ports, then restore port 53 on replies.
4. `ss` shows that dockerd listens on those ports, using sockets inside the container's namespace.

### 4. Trace a request on one bridge

Start the capture in the background, make one request, and wait for the capture to finish. `-i any` captures on every interface of the host, so each packet appears once per interface it crosses.

**Command**

```bash
IPB=$(docker inspect -f '{{(index .NetworkSettings.Networks "course-net").IPAddress}}' course-b); echo $IPB
```

**Result**

```text
192.168.148.3
```

**Command**

```bash
onhost sh -c "timeout 8 tcpdump -lnni any -c 4 'host $IPB and tcp port 80' 2>/dev/null | cut -c17-110" &
```

**Result**

```text
No terminal output.
```

**Command**

```bash
sleep 3; docker exec course-a wget -qO /dev/null http://course-b/; wait
```

**Result**

```text
veth86a735c P   IP 192.168.148.2.46446 > 192.168.148.3.80: Flags [S], seq 2546513211, win 6424
veth21f79b3 Out IP 192.168.148.2.46446 > 192.168.148.3.80: Flags [S], seq 2546513211, win 6424
veth21f79b3 P   IP 192.168.148.3.80 > 192.168.148.2.46446: Flags [S.], seq 4085885947, ack 254
veth86a735c Out IP 192.168.148.3.80 > 192.168.148.2.46446: Flags [S.], seq 4085885947, ack 254
```

**Command**

```bash
docker exec course-a ip neigh
```

**Result**

```text
192.168.148.3 dev eth0 lladdr 8a:d9:18:3e:81:f0 ref 1 used 0/0/0 probes 4 REACHABLE
```

**What you should see.** The capture sees the SYN enter on course-a's veth and leave on course-b's veth. The SYN-ACK takes the reverse path. Both packets keep the container addresses `192.168.148.2` and `192.168.148.3`; traffic within one bridge is not NATed. The bridge itself does not show the switched frame at the IP layer. `ip neigh` shows the MAC address course-a learned for course-b with ARP.

### 5. Two networks: isolated, then connected

![Two networks: Linux drops the direct path, and a second interface on the other network is the supported path](../../docs/diagrams/chapters/0.5-two-networks.svg)

1. course-a sends to course-c's address through its own `eth0` and `course-net`'s bridge, and the host routes the packet towards `course-net2`, where a `raw` rule for course-c drops it because it came in through the wrong bridge.
2. After `docker network connect`, course-a has an `eth1` on `course-net2` and reaches course-c through that network's own bridge, the path Docker allows.

<!-- fails-ok -->

**Command**

```bash
docker network create course-net2
```

**Result**

```text
1625d3a065586d472412c2c1f7429fffcf20e3f02641e19d7a43f1e41b867eaf
```

**Command**

```bash
docker run -d --name course-c --network course-net2 nginx:1.28.0-alpine
```

**Result**

```text
6cee6cfb60355152406374b132d09b3a30b4e4ff4c72e3deb777ff20e8a8ff59
```

**Command**

```bash
IPC=$(docker inspect -f '{{(index .NetworkSettings.Networks "course-net2").IPAddress}}' course-c); echo $IPC
```

**Result**

```text
192.168.155.2
```

**Command**

```bash
docker exec course-a wget -qO /dev/null -T 3 http://$IPC/; echo "exit code $?"
```

**Result**

```text
exit code 0
```

**Command**

```bash
onhost iptables -t raw -S PREROUTING | grep "$IPC"
```

**Result**

```text
No terminal output.
```

**What you should see.** Results depend on the Docker host. On Linux, course-a's request times out with exit code 1. Docker's `raw` table drops packets for course-c that arrive through the wrong bridge. On the recorded Mac with OrbStack, the request succeeds because OrbStack allows direct routing and has an `ACCEPT` rule in `DOCKER-USER`. That setup also allows traffic between Docker networks, so do not use it to test network isolation. The Linux test host printed:

**Command**

<!-- norun -->
```bash
docker exec course-a wget -qO /dev/null -T 3 http://$IPC/; echo "exit code $?"
```

**Result**

```text
wget: download timed out
exit code 1
```

**Command**

<!-- norun -->
```bash
onhost iptables -t raw -L PREROUTING -v -n | grep "$IPC"
```

**Result**

```text
    3   180 DROP       all  --  !br-83b4213cc85f *       0.0.0.0/0            172.20.0.2
```

The rule counter records the three SYN packets `wget` sent before timing out. On either host, the supported way for course-a to reach course-c is to attach course-a to the second network as well:

**Command**

```bash
docker network connect course-net2 course-a
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker exec course-a ip -4 -o addr | awk '{print $2, $4}'
```

**Result**

```text
lo 127.0.0.1/8
eth0 192.168.148.2/24
eth1 192.168.155.3/24
```

**Command**

```bash
docker exec course-a ip route
```

**Result**

```text
default via 192.168.148.1 dev eth0 
192.168.148.0/24 dev eth0 scope link  src 192.168.148.2 
192.168.155.0/24 dev eth1 scope link  src 192.168.155.3 
```

**Command**

```bash
docker exec course-a wget -qO /dev/null -T 3 http://course-c/; echo "exit code $?"
```

**Result**

```text
exit code 0
```

**What you should see.** course-a now has `eth1` on `course-net2`, connected by another veth pair. Its route table sends that subnet through `eth1` and keeps the default route on `eth0`. The service name `course-c` resolves and the request succeeds. Compose uses the same approach when a service needs both front-end and back-end networks.

### 6. Out to the internet: masquerade and conntrack

**Command**

```bash
SUB=$(docker network inspect -f '{{range .IPAM.Config}}{{.Subnet}}{{end}}' course-net); echo $SUB
```

**Result**

```text
192.168.148.0/24
```

**Command**

```bash
onhost iptables -t nat -S POSTROUTING | grep -- "-s $SUB"
```

**Result**

```text
-A POSTROUTING -s 192.168.148.0/24 ! -o br-a378543de311 -j MASQUERADE
```

**Command**

```bash
onhost ip route get 1.1.1.1 | head -1
```

**Result**

```text
1.1.1.1 via 192.168.139.1 dev eth0 src 192.168.139.2 uid 0 
```

**Command**

```bash
IPA=$(docker inspect -f '{{(index .NetworkSettings.Networks "course-net").IPAddress}}' course-a)
```

**Result**

```text
No terminal output.
```

**Command**

```bash
EX=$(docker exec course-a nslookup example.com | awk '/^Address: / && !/:.*:/ {print $2; exit}'); echo $EX
```

**Result**

```text
104.20.23.154
```

**Command**

```bash
onhost sh -c "timeout 10 tcpdump -lnni any -c 4 'host $EX and tcp[tcpflags] & tcp-syn != 0' 2>/dev/null | cut -c17-110" &
```

**Result**

```text
No terminal output.
```

**Command**

```bash
sleep 3; docker exec course-a wget -qO /dev/null -T 5 --header 'Host: example.com' http://$EX/; wait
```

**Result**

```text
veth86a735c P   IP 192.168.148.2.44478 > 104.20.23.154.80: Flags [S], seq 3991177474, win 6424
br-a378543de311 In  IP 192.168.148.2.44478 > 104.20.23.154.80: Flags [S], seq 3991177474, win 
eth0  Out IP 192.168.139.2.44478 > 104.20.23.154.80: Flags [S], seq 3991177474, win 64240, opt
eth0  In  IP 104.20.23.154.80 > 192.168.139.2.44478: Flags [S.], seq 2553793017, ack 399117747
```

**Command**

```bash
docker exec -d course-a sh -c "sleep 20 | nc $EX 80"
```

**Result**

```text
No terminal output.
```

**Command**

```bash
sleep 2; onhost conntrack -L -p tcp -d $EX 2>/dev/null | grep "src=$IPA"
```

**Result**

```text
tcp      6 src=192.168.148.2 dst=104.20.23.154 sport=44478 dport=80 src=104.20.23.154 dst=192.168.139.2 sport=80 dport=44478 [OFFLOAD] mark=0 use=2
tcp      6 src=192.168.148.2 dst=104.20.23.154 sport=37167 dport=80 src=104.20.23.154 dst=192.168.139.2 sport=80 dport=37167 [OFFLOAD] mark=0 use=2
```

**What you should see.**

1. Docker's rule masquerades packets from `course-net` when they leave through an interface other than that network's bridge.
2. The host route sends internet traffic through `eth0` and the default gateway.
3. The SYN crosses the bridge with course-a's address, then leaves `eth0` with the host's address. In the recorded OrbStack run that is `192.168.139.2`; on Linux it is the server's LAN address. The reply returns to that host address.
4. conntrack stores the original and translated address pairs so the kernel can route the reply to course-a. OrbStack may show `[OFFLOAD]` because it uses a flow table for established connections; Linux may show states such as `ESTABLISHED` and `[ASSURED]`. On a Mac, OrbStack's app carries traffic from its VM to the Mac's network; module [3.16](../3-istio/16-life-of-an-outbound-request.md) follows that extra hop.

### 7. In through a published port: DNAT and the userland proxy

**Command**

```bash
docker run -d --name course-web --network course-net -p 8886:80 nginx:1.28.0-alpine
```

**Result**

```text
8f9ad6599bbb4d2932ca2847fefcf7110a6064eab2afad2164f188b5b7829fe0
```

**Command**

```bash
IPW=$(docker inspect -f '{{(index .NetworkSettings.Networks "course-net").IPAddress}}' course-web); echo $IPW
```

**Result**

```text
192.168.148.4
```

**Command**

```bash
onhost iptables -t nat -S DOCKER | grep 8886
```

**Result**

```text
-A DOCKER ! -i br-a378543de311 -p tcp -m tcp --dport 8886 -j DNAT --to-destination 192.168.148.4:80
```

**Command**

```bash
onhost iptables -S DOCKER | grep "$IPW"
```

**Result**

```text
-A DOCKER -d 192.168.148.4/32 ! -i br-a378543de311 -o br-a378543de311 -p tcp -m tcp --dport 80 -j ACCEPT
```

**Command**

```bash
onhost ss -ltnp | grep ':8886 ' | awk '{print $4, $6}'
```

**Result**

```text
0.0.0.0:8886 users:(("orbstack-agent:",pid=18,fd=26))
[::]:8886 users:(("orbstack-agent:",pid=18,fd=28))
```

**Command**

```bash
GW=$(docker network inspect -f '{{range .IPAM.Config}}{{.Gateway}}{{end}}' bridge); echo $GW
```

**Result**

```text
192.168.215.1
```

**Command**

```bash
onhost iptables -t nat -L DOCKER -v -n | grep 8886 | awk '{print $1, $3, $NF}'
```

**Result**

```text
0 DNAT to:192.168.148.4:80
```

**Command**

```bash
docker run --rm alpine:3.22.2 wget -qO /dev/null -T 3 http://$GW:8886/; echo "exit code $?"
```

**Result**

```text
exit code 0
```

**Command**

```bash
onhost iptables -t nat -L DOCKER -v -n | grep 8886 | awk '{print $1, $3, $NF}'
```

**Result**

```text
1 DNAT to:192.168.148.4:80
```

**Command**

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://host.docker.internal:8886/
```

**Result**

```text
200
```

**Command**

```bash
docker logs course-web 2>&1 | grep GET | awk '{print $1, $7, $12}'
```

**Result**

```text
192.168.148.1 / "Wget"
192.168.148.1 / "curl/8.14.1"
```

**What you should see.**

1. `-p 8886:80` creates a DNAT rule in the `nat` table and an `ACCEPT` rule in the `filter` table. The first sends host port 8886 to course-web's port 80.
2. `ss` shows the process listening on the published port: OrbStack's `orbstack-agent` on a Mac or `docker-proxy` on Linux.
3. The test container sends traffic to the host's `docker0` address. The DNAT counter rises from 0 to 1, showing that this request used the kernel rule.
4. The toolbox request reaches nginx through the userland proxy. Both requests appear to come from the `course-net` gateway, `192.168.148.1` in the test run. The proxy opens a new connection, so nginx may not see the original client address. A reverse proxy can pass that address in a header such as `X-Forwarded-For`.

### 8. Host networking and no networking

**Command**

```bash
docker run --rm --network host alpine:3.22.2 ip -o link | awk -F': ' '{print $2}' | grep -E '^(eth0|docker0|br-)' | head -4
```

**Result**

```text
eth0@if7
br-0b94905845af
docker0
br-3daa69f8963f
```

**Command**

```bash
docker run --rm --network none alpine:3.22.2 ip -o link | awk -F': ' '{print $2}'
```

**Result**

```text
lo
tunl0@NONE
```

**What you should see.** With `--network host`, the container shares the host's network namespace and sees its interfaces. A process listens directly on host ports without NAT or a proxy; this is simpler but removes network isolation. With `--network none`, the container has only loopback and, on this kernel, a `tunl0` stub. This is useful for a job that must not communicate over a network.

## Tasks

### Task 0.5.1: a front-end and a back-end network

**Command**

```bash
./lab.sh task setup 0.5.1
```

**Result**

```text
== setup task 0.5.1
No task containers or networks exist yet.
```

> Create two networks, `course-task-front` and `course-task-back`. Run `course-task-db` from `redis:8.2.2-alpine` on the back network only, `course-task-app` from `alpine:3.22.2` with the command `sleep 3600` on both networks, and `course-task-edge` from `alpine:3.22.2` with `sleep 3600` on the front network only. The app must reach the database by its name, and the edge container must not resolve the name `course-task-db`.

<details>
<summary>Solution</summary>

**Command**

```bash
docker network create course-task-front
```

**Result**

```text
91fd345c2b27f59d8c91a42f42595dcc14a778892be9193785ee0923cea404d3
```

**Command**

```bash
docker network create course-task-back
```

**Result**

```text
c1941086a13417f80262d7383d3b3937eb6750958cc7e2a15b9ed5b4086bc5e9
```

**Command**

```bash
docker run -d --name course-task-db --network course-task-back redis:8.2.2-alpine
```

**Result**

```text
8f4cb74ecf101d6f0b5812528788899eec0fc1de4cb7a2dccfe3ab3981dd1dfa
```

**Command**

```bash
docker run -d --name course-task-app --network course-task-back alpine:3.22.2 sleep 3600
```

**Result**

```text
c7344a9d5f7d87c23f5f6eed83e731c3f6fe2ea5104422452dbb60deaeae974e
```

**Command**

```bash
docker network connect course-task-front course-task-app
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker run -d --name course-task-edge --network course-task-front alpine:3.22.2 sleep 3600
```

**Result**

```text
b533d78bb6afb62b1792ec567e021951506b3837c4355673fad094e02202d7c4
```

**Command**

```bash
docker exec course-task-app getent hosts course-task-db
```

**Result**

```text
192.168.158.2     course-task-db  course-task-db
```

</details>

**Command**

```bash
./lab.sh task check 0.5.1
```

**Result**

```text
== check task 0.5.1
  PASS  course-task-db runs redis on course-task-back only
  PASS  course-task-app is on both networks
  PASS  course-task-edge is on course-task-front only
  PASS  the app resolves course-task-db and reaches its port 6379
  PASS  the edge container does not resolve course-task-db
== task 0.5.1: 5 passed, 0 failed
```

### Task 0.5.2: find a container's veth and its traffic

**Command**

```bash
./lab.sh task setup 0.5.2
```

**Result**

```text
== setup task 0.5.2
course-task-talker runs. Write to platform-engineering/0-docker/work/task-0.5.2/veth.txt and target.txt.
```

> Container `course-task-talker` sends a request to a web server every second. Write the name of the host side of its veth pair, such as `veth1a2b3c4`, to `platform-engineering/0-docker/work/task-0.5.2/veth.txt`, and the IPv4 address it sends its requests to, to `target.txt` in the same folder.

<details>
<summary>Solution</summary>

`iflink` inside the container gives the interface number of the host end, and a short capture on that veth shows the destination.

**Command**

```bash
onhost() { docker run --rm --privileged --net=host --pid=host course/nettools:1.0 "$@"; }
```

**Result**

```text
No terminal output.
```

**Command**

```bash
IDX=$(docker exec course-task-talker cat /sys/class/net/eth0/iflink)
```

**Result**

```text
No terminal output.
```

**Command**

```bash
V=$(onhost ip -o link | awk -F': ' -v i="$IDX" '$1==i {print $2}' | cut -d@ -f1); echo $V
```

**Result**

```text
veth2966f8d
```

**Command**

```bash
echo $V > platform-engineering/0-docker/work/task-0.5.2/veth.txt
```

**Result**

```text
No terminal output.
```

**Command**

```bash
onhost timeout 5 tcpdump -lnni $V -c 1 'tcp[tcpflags] & tcp-syn != 0' 2>/dev/null
```

**Result**

```text
16:13:07.081628 IP 10.231.0.2.36654 > 10.231.0.103.80: Flags [S], seq 2274899417, win 64240, options [mss 1460,sackOK,TS val 527306273 ecr 0,nop,wscale 10], length 0
```

**Command**

```bash
onhost timeout 5 tcpdump -lnni $V -c 1 'tcp[tcpflags] & tcp-syn != 0' 2>/dev/null | awk '{print $5}' | cut -d. -f1-4 > platform-engineering/0-docker/work/task-0.5.2/target.txt
```

**Result**

```text
No terminal output.
```

</details>

**Command**

```bash
./lab.sh task check 0.5.2
```

**Result**

```text
== check task 0.5.2
  PASS  veth.txt names the host end of the talker's veth pair (veth2966f8d)
  PASS  target.txt holds the address it calls
== task 0.5.2: 2 passed, 0 failed
```

### Task 0.5.3: publish a port on the loopback address only

**Command**

```bash
./lab.sh task setup 0.5.3
```

**Result**

```text
== setup task 0.5.3
No container course-task-admin exists. Port 8896 is free for it.
```

> Run `course-task-admin` from `nginx:1.28.0-alpine` so that Docker publishes its port 80 on port 8896 of the Docker host's loopback address `127.0.0.1` only, not on every address. Then write the destination that Docker's DNAT rule for that port rewrites to, in the form `address:port`, to `platform-engineering/0-docker/work/task-0.5.3/dnat.txt`.

<details>
<summary>Solution</summary>

`-p 127.0.0.1:8896:80` binds the port to one address, and the DNAT rule then matches only that destination.

**Command**

```bash
onhost() { docker run --rm --privileged --net=host --pid=host course/nettools:1.0 "$@"; }
```

**Result**

```text
No terminal output.
```

**Command**

```bash
docker run -d --name course-task-admin -p 127.0.0.1:8896:80 nginx:1.28.0-alpine
```

**Result**

```text
65504da683b9e9a3a576c4879d58962f89181ba07e1ff9aa9d0cea1539df455f
```

**Command**

```bash
onhost iptables -t nat -S DOCKER | grep 8896
```

**Result**

```text
-A DOCKER -d 127.0.0.1/32 ! -i docker0 -p tcp -m tcp --dport 8896 -j DNAT --to-destination 192.168.215.2:80
```

**Command**

```bash
onhost iptables -t nat -S DOCKER | grep 8896 | sed 's/.*--to-destination //' > platform-engineering/0-docker/work/task-0.5.3/dnat.txt
```

**Result**

```text
No terminal output.
```

</details>

**Command**

```bash
./lab.sh task check 0.5.3
```

**Result**

```text
== check task 0.5.3
  PASS  course-task-admin publishes 80 on 127.0.0.1:8896 only
  PASS  the DNAT rule matches only 127.0.0.1
  PASS  dnat.txt holds the rule's destination (192.168.215.2:80)
== task 0.5.3: 3 passed, 0 failed
```

## Investigate

1. In step 4, the capture showed no packet on the bridge itself, yet in step 6 the outgoing SYN appeared on the bridge. What's the difference between the two packets?
2. A teammate runs a database with `-p 5432:5432` on a Linux server whose host firewall, `ufw`, blocks port 5432, and the database is still reachable from the internet. Using step 7, explain why.
3. Two Compose projects on one Linux host both use a service named `db`. Why does the app of each project reach its own `db`, and what would a container connected to both networks get?
4. A container's request to `example.com` hangs, while `docker exec` into the container and `nslookup example.com` works. Name two places from this module to look at first.

<details>
<summary>Answers</summary>

1. In step 4 both containers sat on the same bridge, so the bridge switched the frame from one port to the other at layer 2, and the packet never went up to the host's IP layer, where `-i any` would see it on the bridge. In step 6 the destination was outside the subnet, so the bridge handed the packet up to the host as the gateway, where the host routed it out of `eth0`; that's the moment the capture shows it on the bridge with `In`.
2. Docker's DNAT rule in `PREROUTING` rewrites the destination to the container before the packet reaches the host's `INPUT` chain, where `ufw` keeps its rules for the host's own ports. The packet then goes through `FORWARD`, where Docker's `ACCEPT` rule lets it through. Publish on `127.0.0.1` only, as in task 0.5.3, or add rules to the `DOCKER-USER` chain, which Docker keeps for exactly this.
3. Each project has its own network and its own DNS records, and dockerd answers a name with the containers of the networks the asking container belongs to. A container on both networks gets two answers for `db`, one from each network, and which one it uses depends on the order of the answers, which is why such a container should use names that differ between the networks, or network aliases.
4. First, the egress path from step 6: the masquerade rule's counter and `conntrack -L` for the container's address, to see whether the SYN leaves and whether a reply comes back. Second, the host's route and firewall: `ip route get` and the `FORWARD` chain, including `DOCKER-USER`, where a company rule may drop the traffic. DNS working only proves that dockerd, which runs on the host, reaches the DNS server, not that the container's own packets get out.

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

This removes the containers, `course-net`, `course-net2`, the task networks and the `course/nettools` image. Docker also removes the bridges, veth pairs and rules that belong to those networks.
