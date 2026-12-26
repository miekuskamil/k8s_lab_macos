# Module 3.11: egress, traffic that leaves the mesh

> New to a term here, like VirtualService or waypoint? The [glossary](../glossary.md) explains every Istio resource and term in this course.

**Before this module:** modules 3.1 to 3.3, and 11 helps.

**You need:** the lab running (`./lab.sh start` starts or repairs it), and internet access: the module calls httpbin.org.

Modules 3.2 to 3.5 controlled traffic between your own services, so this module looks the other way, at calls from your pods out to the internet. The plan has four steps:

1. You find out what the mesh knows about these calls by default, which is almost nothing.
2. You register an external host, so the mesh treats it like one of its own services.
3. You put L7 rules on that host.
4. You lock a pod in, so the mesh is its only way out.

Time: about 45 minutes. You need internet access, because the exercises call `example.com` and `httpbin.org`.

## Concept: what the mesh sees by default

Run a call from a mesh pod to an outside website and look at ztunnel's log line for it:

```text
src.workload="course-client-..." dst.addr=104.20.23.154:443 direction="outbound"
```

An IP address and a port are all the mesh records, with no hostname, no HTTP method, no path and no response code. ztunnel knows only what the packet tells it, and the packet carries an IP, while Kubernetes has no Service for `example.com`, so the mesh has nothing to match the IP against. It lets the connection through and writes down the address.

For most teams this is the first uncomfortable surprise, because the honest answer to "which of our services call the internet, and where to?" turns out to be "we don't know".

[Module 3.16](16-life-of-an-outbound-request.md) follows such a call below the mesh, through every interface and NAT step from the pod to your router, and shows what changes when a waypoint makes the call instead.

## Concept: how a ServiceEntry gives the mesh a name to work with

To control a call, the mesh first needs a name for the place it goes, and a ServiceEntry gives it one. It adds an external host to the mesh's service registry, the same list that holds your Kubernetes Services, so the mesh then routes, secures and measures its traffic like any other service.

Ambient mode needs one more piece, because ztunnel matches traffic by IP while `httpbin.org` has many IPs that change. So the mesh gives the host a fixed address of its own, like a forwarding address for mail:

1. istiod gives the ServiceEntry a stable virtual IP from `240.240.0.0/16`, an address no real machine has.
2. ztunnel answers the pod's DNS queries itself.
3. The pod asks for `httpbin.org` and gets `240.240.0.1` back.
4. The pod connects to that address.
5. ztunnel recognises the address and sends the connection to the waypoint.

![A call to httpbin.org through ztunnel and the waypoint](../../docs/diagrams/chapters/3.11-egress-flow.svg)

Two settings in the lab's Istio install make this work:

- `ambient.dnsCapture` on istio-cni lets ztunnel answer DNS queries.
- `PILOT_ENABLE_IP_AUTOALLOCATE` on istiod hands out the virtual IPs.

Istio 1.24 ships with both off, newer releases turn them on by default, and the lab sets them in `helm/`.

## Concept: TLS origination

In the diagram the app speaks plain HTTP, and the waypoint opens the TLS connection to the real server, a trick called TLS origination. It sounds backwards at first, because you normally want apps to encrypt their own traffic.

The mesh enforces rules only on what it reads, though. If the app opens TLS itself, the waypoint sees a sealed envelope and knows only the server name. With origination, the waypoint does four things in order:

1. It reads the method and the path.
2. It applies the L7 rules.
3. It records the response code.
4. Only then does it encrypt the request for the real server.

The plain HTTP never crosses the network bare, because the hop from the app to the waypoint still travels inside HBONE mTLS.

## Concept: three resources, one external host

The manifests for this module hold three Istio resources for httpbin.org, and each does one job:

| Resource | Its job here | Closest thing in plain Kubernetes |
|---|---|---|
| ServiceEntry `httpbin-org` | Puts `httpbin.org` in the registry on port 80 and sends it on to port 443 (`targetPort`). Its label `istio.io/use-waypoint: waypoint` sends the traffic through the waypoint. | A Service of type `ExternalName`, which only adds a DNS alias: no policy, no metrics |
| DestinationRule `httpbin-org-tls` | `tls.mode: SIMPLE` tells the waypoint to open TLS to the real server. This is the origination. | none |
| AuthorizationPolicy `httpbin-org-read-only` (step 5) | Attaches to the ServiceEntry through `targetRefs` and allows only GET on two paths, only for the course client | none: a NetworkPolicy stops at IPs and ports |

`resolution: DNS` tells the waypoint to look up httpbin.org's real addresses itself when it connects, so the `240.240.0.1` address matters only between the pod and ztunnel.

A common mistake treats a ServiceEntry as a firewall rule, but it allows nothing and blocks nothing, because it only gives the mesh a name. Blocking needs the NetworkPolicy in step 4, and rules per request need the AuthorizationPolicy in step 5.

## The bigger picture: why egress control matters

Most security work points inwards and asks who may call your service. Egress asks the opposite question, where your services may call out to, and teams often never ask it, which attackers count on.

Think about what happens after a break-in. Malware inside a pod wants two things:

- to download its next stage,
- to send your data somewhere.

Both need an outbound connection, so a cluster that lets every pod reach every address on the internet makes both easy. Some of the most damaging supply-chain attacks of recent years worked exactly like this, with a compromised build tool or library phoning home to its owner.

Auditors ask about egress too, because standards such as PCI DSS expect you to list and limit outbound connections from systems that handle card data, and "we allow everything" doesn't pass.

The usual pattern has three layers, and this module builds all three:

1. Know where traffic goes. Register the external hosts you depend on as ServiceEntries, so they show up by name in metrics and logs.
2. Send it through one controlled exit. Here that exit is the waypoint, while bigger setups use a dedicated egress gateway.
3. Block everything else at the network layer, so nothing slips past the exit.

## Why this way

**Why does the lock-down use a Kubernetes NetworkPolicy and not an Istio rule?** An AuthorizationPolicy runs on a proxy, and a proxy sees only traffic that reaches it. A connection to an address the mesh doesn't know never touches the waypoint, so no Istio rule ever runs on it. A NetworkPolicy works one level lower, in the node's packet filter, and drops the packets wherever they go, so Istio and Kubernetes each do the part they're good at.

**Why does the NetworkPolicy allow the whole pod network?** The pod still needs to reach the waypoint, or the controlled exit closes too, and in ambient mode that traffic leaves as HBONE to the waypoint's pod IP on port 15008. So the policy allows two ranges, which keeps the cluster reachable and closes everything outside it:

- `10.42.0.0/16`, the pods.
- `10.43.0.0/16`, the Services, including DNS.

**Why does `https://httpbin.org` fail after the lock-down, when `http://httpbin.org` works?** The ServiceEntry declares only port 80, so a call on port 443 goes like this:

1. The call to port 443 on the virtual IP matches nothing.
2. So ztunnel treats it as unknown traffic.
3. The NetworkPolicy blocks the real IP.

That's deliberate, because the only way to httpbin.org now runs through the waypoint, where the rules apply.

**Why not just block the internet for every pod?** Many apps need it to reach payment providers, email APIs and package mirrors, so the goal is a short, named list of allowed destinations with rules on each one, not a wall.

## Do it

If your lab existed before this module, run `./lab.sh up` once, after `git pull`. It turns on DNS capture and virtual IPs, then restarts istio-cni. Pods pick up DNS capture only when they start, which is why the exercises restart the course client.

**Command**

```bash
kubectl apply -f platform-engineering/manifests/3.3-course-client.yaml
```

**Result**

```text
serviceaccount/course-client unchanged
deployment.apps/course-client unchanged
```

**Command**

```bash
kubectl -n shop rollout restart deploy/course-client
```

**Result**

```text
deployment.apps/course-client restarted
```

**Command**

```bash
kubectl -n shop rollout status deploy/course-client
```

**Result**

```text
deployment "course-client" successfully rolled out
```

### 1. See what the mesh knows by default

**Command**

```bash
kubectl -n shop exec deploy/course-client -- curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

**Result**

```text
200
```

**Command**

```bash
kubectl -n istio-system logs ds/ztunnel --since=1m | grep course-client | grep outbound | tail -1
```

**Result**

```text
2026-11-14T23:12:09.638660Z	info	access	connection complete	src.addr=10.42.0.232:48554 src.workload="course-client-595cccd86c-kvzzj" src.namespace="shop" dst.addr=104.20.23.154:443 direction="outbound" bytes_sent=823 bytes_recv=5376 duration="109ms"
```

**What you should see.** `200`, and a log line with `dst.addr=` followed by an IP and port 443, with no hostname anywhere.

### 2. Register httpbin.org

**Command**

```bash
kubectl apply -f platform-engineering/manifests/3.11-serviceentry.yaml
```

**Result**

```text
serviceentry.networking.istio.io/httpbin-org created
destinationrule.networking.istio.io/httpbin-org-tls created
```

**Command**

```bash
kubectl -n shop get serviceentry httpbin-org -o jsonpath='{.status.addresses}{"\n"}'
```

**Result**

```json
[{"host":"httpbin.org","value":"240.240.0.7"},{"host":"httpbin.org","value":"2001:2::7"}]
```

**Command**

```bash
kubectl -n shop exec deploy/course-client -- nslookup httpbin.org
```

**Result**

```text
Server:		10.43.0.10
Address:	10.43.0.10:53

Name:	httpbin.org
Address: 2001:2::7

Name:	httpbin.org
Address: 240.240.0.7
```

**What you should see.** istiod gave the ServiceEntry an address from its `240.240.0.0/16` range, `240.240.0.7` in this run and `240.240.0.1` in an earlier one, plus an IPv6 twin, so DNS inside the pod now returns that address instead of httpbin's real ones.

### 3. Watch the waypoint add TLS

**Command**

```bash
kubectl -n shop exec deploy/course-client -- curl -s http://httpbin.org/get | grep '"url"'
```

**Result**

```text
  "url": "https://httpbin.org/get"
```

**Command**

```bash
kubectl -n istio-system logs ds/ztunnel --since=1m | grep course-client | grep httpbin | tail -1
```

**Result**

```text
2026-11-14T23:12:18.601862Z	info	access	connection complete	src.addr=10.42.0.232:45856 src.workload="course-client-595cccd86c-kvzzj" src.namespace="shop" src.identity="spiffe://cluster.local/ns/shop/sa/course-client" dst.addr=10.42.0.211:15008 dst.hbone_addr=240.240.0.7:80 dst.service="httpbin.org" dst.workload="waypoint-b9b76876f-f7cpq" dst.namespace="shop" dst.identity="spiffe://cluster.local/ns/shop/sa/waypoint" direction="outbound" bytes_sent=78 bytes_recv=709 duration="499ms"
```

**What you should see.** The app asked for `http://`, yet httpbin reports `"url": "https://httpbin.org/get"`, so the request reached httpbin over TLS. The ztunnel line shows `dst.service="httpbin.org"` and `dst.workload="waypoint-..."`, which means the call went through the waypoint.

### 4. Lock the course client in

**Command**

```bash
kubectl apply -f platform-engineering/manifests/3.11-egress-lockdown.yaml
```

**Result**

```text
networkpolicy.networking.k8s.io/course-client-egress created
```

**Command**

```bash
kubectl -n shop exec deploy/course-client -- curl -sS -m 8 -o /dev/null https://example.com
```

**Result**

```text
curl: (35) TLS connect error: error:00000000:lib(0)::reason(0)
command terminated with exit code 35
```

**Command**

```bash
kubectl -n shop exec deploy/course-client -- curl -s -o /dev/null -w "%{http_code}\n" http://httpbin.org/get
```

**Result**

```text
200
```

**What you should see.** example.com fails with `curl: (35) TLS connect error` or `Connection reset by peer`, while httpbin.org, through the waypoint, still returns `200`.

The error is a reset rather than a timeout, for three reasons in order:

1. ztunnel listens inside the pod's network namespace, so it accepts the connection locally.
2. ztunnel then tries the real server and fails to reach it.
3. ztunnel closes the pod's connection.

You met the same effect with Redis in module 3.3.

### 5. Put L7 rules on the way out

**Command**

```bash
kubectl apply -f platform-engineering/manifests/3.11-egress-policy.yaml
```

**Result**

```text
authorizationpolicy.security.istio.io/httpbin-org-read-only created
```

**Command**

```bash
for p in get headers ip; do
  kubectl -n shop exec deploy/course-client -- curl -s -o /dev/null -w "GET /$p -> %{http_code}\n" http://httpbin.org/$p
done
```

**Result**

```text
GET /get -> 200
GET /headers -> 200
GET /ip -> 403
```

**Command**

```bash
kubectl -n shop exec deploy/course-client -- curl -s -o /dev/null -w "POST /post -> %{http_code}\n" -X POST http://httpbin.org/post
```

**Result**

```text
POST /post -> 403
```

**What you should see.** `200` for `/get` and `/headers`, and `403` for `/ip` and for the POST, because the waypoint read each request and checked it against the rule, on traffic bound for the internet.

### 6. Find the egress traffic in Prometheus

Wait 30 seconds for a scrape, then open Grafana, Explore, Prometheus, and run:

```text
sum by (source_workload, response_code) (istio_requests_total{reporter="waypoint", destination_service="httpbin.org"})
```

**What you should see.** One line per workload and response code, for example `course-client 200` and `course-client 403`, where step 1 gave you only an IP.

## Investigate

1. The rule in step 5 only allows the course client. Call httpbin.org from the frontend: `kubectl -n shop exec deploy/frontend -- node -e 'fetch("http://httpbin.org/get").then(r => console.log(r.status))'`. What status do you get? Now restart the frontend (`kubectl -n shop rollout restart deploy/frontend`) and try again. Explain the difference.
2. After step 4, `curl -m 8 https://example.com` fails at once instead of waiting 8 seconds. Why doesn't it time out?
3. The course client calls `https://httpbin.org/get` after step 4. It fails. Which two changes would let it work, and which one keeps the L7 rules?
4. Where in Kiali does the egress traffic appear after step 3?

<details>
<summary>Answers</summary>

1. The answer depends on when your frontend pod started.
   - If it started before DNS capture was on, the first call returns `200`, because that pod still resolves httpbin.org to its real IP, so ztunnel never links the call to the ServiceEntry, the call skips the waypoint, and the rule never runs.
   - After the restart, the new pod gets DNS capture, resolves the ServiceEntry's `240.240.0.x` address and goes through the waypoint, where it gets `403`, because the rule allows only the course client.

   The lesson repeats module 3.3: an L7 rule applies only to traffic that reaches the proxy enforcing it. On a lab built from scratch with this module in place, both calls return `403`.
2. The connection never leaves the pod as a TCP handshake to example.com, because ztunnel answers it inside the pod's network namespace:
   1. ztunnel accepts the connection.
   2. ztunnel tries the real server and runs into the NetworkPolicy.
   3. ztunnel resets the client's connection straight away.
3. Two changes would work:
   - Add port 443 to the ServiceEntry, with `protocol: TLS`. Traffic stays on the waypoint, but the waypoint then sees only TLS, so it checks the server name and nothing more, with no paths and no methods.
   - Allow the real IPs in the NetworkPolicy, which skips the mesh entirely.

   Neither keeps the full L7 rules, which only TLS origination, the setup in this module, does.
4. In the traffic graph for the `shop` namespace, httpbin.org shows up as a service node of its own, reached through the waypoint. Turn on "Service nodes" in the Display menu if you don't see it. Before step 2 the mesh had no name for those calls, so no httpbin.org node existed.

</details>

## Clean up

**Command**

```bash
./platform-engineering/reset.sh
```

**Result**

```text
Removing course rules from the shop namespace
Applying the baseline Istio config from manifests/istio
Turning off the backend experiment settings
Asking ArgoCD to sync istio-config from Git
Done. Baseline: 100% of backend traffic to v1, no faults, no extra rules.
```

This removes the ServiceEntry, the AuthorizationPolicy and the NetworkPolicy, while DNS capture and virtual IPs stay on, because they belong to the lab's Istio install.
