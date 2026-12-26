# Module 3.17: sidecar mode in depth

> New to a term here, like Sidecar resource or PassthroughCluster? The [glossary](../glossary.md) explains every term in this course.

**Before this module:** modules 3.1, 3.2 and 3.9. Module 3.15 helps with the iptables part.

**You need:** the lab running (`./lab.sh start` starts or repairs it), `istioctl`, and Docker access to the lab node (`docker exec k3d-k8s-lab-server-0 ...`), as in module 3.15.

Module 3.9 showed that a sidecar appears in your pod and carries its traffic, and this module opens the box. A team that runs sidecars in production meets four puzzles sooner or later: a pod comes up without a sidecar, one connection skips the mesh, every proxy uses 40 MiB while its app uses 5, and somebody asks whether ambient would cost less. You work through each one on the lab, with numbers, in four topics:

1. How the injector decides which pods get a sidecar.
2. How a few iptables rules hand every connection to Envoy.
3. How the Sidecar resource cuts the config each proxy receives.
4. What sidecars cost next to ambient, measured on the same node.

Time: about 50 minutes. Adds about 150 MiB while it runs: two pods with sidecars in `course-proxy`, two ambient pods in `course-ambient`.

## Concept: four webhooks decide who gets a sidecar

A mutating admission webhook is a call the API server makes before it stores an object, so an outside service edits the object first, and module 3.9 showed that istiod's injector works this way. The surprise is that istiod registers four webhooks rather than one, each with its own selectors, and the API server calls istiod only if one of them matches the new pod.

The selectors look at labels in two places: a namespace selector reads the labels on the pod's namespace, while an object selector reads the labels on the pod itself, and both must match for a webhook to fire. Here are the four, as the lab registers them:

| Webhook | Namespace must have | Pod must have |
|---|---|---|
| `namespace.sidecar-injector` | `istio-injection=enabled` | no `sidecar.istio.io/inject=false` label |
| `rev.namespace.sidecar-injector` | `istio.io/rev=default`, and no `istio-injection` label | no `sidecar.istio.io/inject=false` label |
| `object.sidecar-injector` | neither label | `sidecar.istio.io/inject=true`, and no `istio.io/rev` |
| `rev.object.sidecar-injector` | neither label | `istio.io/rev=default` |

Three rules follow from the table, and step 3 tests each one:

1. `istio-injection` wins over `istio.io/rev`. Even `istio-injection=disabled` blocks the revision webhook, because that webhook demands that the label is absent.
2. A pod label `sidecar.istio.io/inject=false` stops the webhook from firing at all, so the API server never even calls istiod.
3. A pod in an unlabelled namespace still gets a sidecar if the pod itself asks with `sidecar.istio.io/inject=true`.

The same key also exists as an annotation, `sidecar.istio.io/inject: "false"`, but webhook selectors read only labels, so the annotation works one level later: the API server calls istiod, and istiod reads the annotation and declines. The result looks the same, but tools that read only the selectors get it wrong, as step 3 shows.

None of this touches running pods, because a webhook runs once, when the API server creates the pod, which is why labelling a namespace changes nothing until you restart its pods.

## Concept: iptables hands every connection to Envoy

The app in a sidecar pod has no idea Envoy exists, yet a connection it opens to `httpbin:8000` ends up in Envoy anyway. A few NAT rules in the pod's own network namespace do the trick, where NAT means rewriting a connection's destination address or port as it passes through the kernel.

The `istio-init` container writes those rules before any other container starts and then exits, and its arguments say exactly what to write:

| Flag | Value in the lab | Meaning |
|---|---|---|
| `-p` | `15001` | port of Envoy's outbound listener |
| `-z` | `15006` | port of Envoy's inbound listener |
| `-u` | `1337` | user ID whose traffic stays untouched, Envoy's own |
| `-m` | `REDIRECT` | rewrite the destination port, keep the IP |
| `-i` | `*` | capture outbound traffic to every IP range |
| `-b` | `*` | capture inbound traffic on every port |
| `-d` | `15090,15021,15020` | inbound ports to skip: metrics and health checks |

![The iptables chains that send outbound traffic to Envoy on 15001 and inbound traffic to Envoy on 15006](../../docs/diagrams/chapters/3.17-traffic-capture.svg)

An outgoing connection takes four steps through the chains:

1. The app's connection enters the `OUTPUT` chain, which jumps to `ISTIO_OUTPUT`.
2. `ISTIO_OUTPUT` sees a connection from a user other than 1337, so it jumps to `ISTIO_REDIRECT`.
3. `ISTIO_REDIRECT` rewrites the destination port to 15001, where Envoy listens.
4. Envoy opens its own connection to the real destination. That connection comes from user 1337, so `ISTIO_OUTPUT` returns it untouched, and it leaves the pod.

Step 4 prevents an endless loop, because without the exception for user 1337, Envoy's own connection would land back in Envoy. Incoming traffic works the same way in steps 5 to 8: `PREROUTING` jumps to `ISTIO_INBOUND`, which skips a few ports and sends everything else to Envoy on 15006, and Envoy then calls the app over localhost from the address `127.0.0.6`, a special source that the rules also leave alone.

This setup has a cost, because writing NAT rules needs the Linux capabilities `NET_ADMIN` and `NET_RAW`, so every app pod carries a privileged init container. Istio's CNI plugin removes that cost by writing the same rules from outside the pod on each node while the pod's sandbox starts, so the pod gets only a small `istio-validation` init container that checks the rules and needs no extra capabilities. The lab's sidecars still use `istio-init`, because the lab installs istiod with Helm and leaves its `pilot.cni.enabled` value off, and module 3.20 shows the other case.

## Concept: every proxy hears about every Service

By default istiod sends each sidecar the config for every Service in the mesh, which is the safe choice, because istiod doesn't know which Services an app will call. So the client sidecar in this module, which never calls Kiali, Grafana or the shop, still holds a cluster, a route and endpoints for each one.

On a lab with 36 Services that waste stays small, but in a cluster with 5,000 Services and 2,000 sidecars it hurts in three ways:

1. Every sidecar holds megabytes of config it never uses, so each one needs more memory.
2. Every change to any Service triggers a push to all 2,000 sidecars.
3. istiod spends its CPU building config nobody reads.

The Sidecar resource fixes this by telling istiod which hosts a group of sidecars may reach, so istiod sends them only that part of the mesh. A Sidecar named `default` with no `workloadSelector` covers the whole namespace, and its `egress.hosts` field lists patterns in the form `namespace/host`, where `./*` means every Service in the same namespace and `istio-system/*` keeps the control plane reachable.

![A Sidecar resource cuts the client proxy from 62 clusters to 16](../../docs/diagrams/chapters/3.17-sidecar-scope.svg)

The same resource sets an outbound policy. With `outboundTrafficPolicy.mode: REGISTRY_ONLY` the proxy refuses any destination it doesn't know, while the default, `ALLOW_ANY`, passes unknown destinations through untouched, and Envoy names those two destinations `BlackHoleCluster` and `PassthroughCluster`. You meet both in step 7.

## The bigger picture: from sidecar sprawl to scoped config

Large sidecar meshes ran into the config problem early, with teams at Airbnb, eBay and others reporting sidecars that each held hundreds of megabytes and istiod pushes that took minutes. The fix became a standard piece of advice: put a default Sidecar resource in every namespace, and widen it only where an app really calls out.

That advice has a weak spot, because someone has to keep the host lists current. When an app starts calling a new Service and nobody updates its Sidecar, the call quietly falls back to `PassthroughCluster` and loses mTLS, routing rules and metrics without any error, as step 6 shows.

Ambient mode attacks the same problem from another side, because ztunnel holds only the workloads of its own node and a compact address list, while a waypoint holds config only for the Services that use it. So nobody writes Sidecar resources in ambient mode, and Istio has no ambient equivalent of the resource. Recent Istio versions also added a discovery selector setting in istiod's mesh config, so istiod ignores whole namespaces it never needs, and both point the same way: the control plane should send each proxy as little as possible.

## Why this way

**Why does the injector use a webhook rather than a controller that patches pods later?** A running pod keeps the containers it started with, and Kubernetes doesn't let anyone add a container to a running pod, so the only moment to add the sidecar is before the API server stores the pod.

**Why REDIRECT and not routing tricks?** REDIRECT keeps the original destination address in the kernel's connection table, and Envoy reads it back with the `SO_ORIGINAL_DST` socket option, so it learns where the app wanted to go, which is how one listener on 15001 serves every destination.

**Why a user ID to skip Envoy's own traffic?** The kernel knows which user owns each socket, and checking it costs nothing, so because Envoy runs as user 1337 and the app never does, the user ID marks Envoy's traffic without any change to the app.

**Why set proxy resources with annotations, not on the Deployment?** The `istio-proxy` container doesn't exist in your Deployment, because the injector creates it and so also chooses its resources, and the annotations are your way to pass a value to the injector.

## Do it

### 1. Look at the four webhooks

**Command**

```bash
kubectl get mutatingwebhookconfiguration istio-sidecar-injector \
  -o jsonpath='{range .webhooks[*]}{.name}{"\n  ns:  "}{.namespaceSelector.matchExpressions}{"\n  pod: "}{.objectSelector.matchExpressions}{"\n"}{end}'
```

**Result**

```text
rev.namespace.sidecar-injector.istio.io
  ns:  [{"key":"istio.io/rev","operator":"In","values":["default"]},{"key":"istio-injection","operator":"DoesNotExist"}]
  pod: [{"key":"sidecar.istio.io/inject","operator":"NotIn","values":["false"]}]
rev.object.sidecar-injector.istio.io
  ns:  [{"key":"istio.io/rev","operator":"DoesNotExist"},{"key":"istio-injection","operator":"DoesNotExist"}]
  pod: [{"key":"sidecar.istio.io/inject","operator":"NotIn","values":["false"]},{"key":"istio.io/rev","operator":"In","values":["default"]}]
namespace.sidecar-injector.istio.io
  ns:  [{"key":"istio-injection","operator":"In","values":["enabled"]}]
  pod: [{"key":"sidecar.istio.io/inject","operator":"NotIn","values":["false"]}]
object.sidecar-injector.istio.io
  ns:  [{"key":"istio-injection","operator":"DoesNotExist"},{"key":"istio.io/rev","operator":"DoesNotExist"}]
  pod: [{"key":"sidecar.istio.io/inject","operator":"In","values":["true"]},{"key":"istio.io/rev","operator":"DoesNotExist"}]
```

**What you should see.** Four webhooks, each with a namespace selector and a pod selector, matching the table in the first concept section. All four point at the same istiod Service and differ only in who they catch.

### 2. Label a namespace, then restart its pods

**Command**

```bash
kubectl apply -f platform-engineering/manifests/3.17-apps.yaml
```

**Result**

```text
namespace/course-proxy created
serviceaccount/httpbin created
serviceaccount/client created
deployment.apps/httpbin created
service/httpbin created
deployment.apps/client created
```

**Command**

```bash
kubectl -n course-proxy rollout status deploy/client
```

**Result**

```text
deployment "client" successfully rolled out
```

**Command**

```bash
kubectl label namespace course-proxy istio-injection=enabled
```

**Result**

```text
namespace/course-proxy labeled
```

**Command**

```bash
kubectl -n course-proxy get pods
```

**Result**

```text
NAME                      READY   STATUS    RESTARTS   AGE
client-57854fb759-7wzht   1/1     Running   0          17s
httpbin-fb884c77d-tq667   1/1     Running   0          17s
```

**Command**

```bash
istioctl x check-inject -n course-proxy deploy/httpbin
```

**Result**

```text
WEBHOOK                 REVISION  INJECTED      REASON
istio-sidecar-injector  default   ✔             Namespace label istio-injection=enabled matches
```

**What you should see.** The pods show `1/1` both before and after the label, while `check-inject` says the next pod will get a sidecar, and why.

The label affects only pods created from now on, so restart the Deployments:

**Command**

```bash
kubectl -n course-proxy rollout restart deploy
```

**Result**

```text
deployment.apps/client restarted
deployment.apps/httpbin restarted
```

**Command**

```bash
kubectl -n course-proxy rollout status deploy/client
```

**Result**

```text
deployment "client" successfully rolled out
```

**Command**

```bash
kubectl -n course-proxy get pods
```

**Result**

```text
NAME                       READY   STATUS    RESTARTS   AGE
client-5d5c9576c7-ngbkf    2/2     Running   0          23s
httpbin-69c6848488-qqptt   2/2     Running   0          23s
```

**Command**

```bash
kubectl -n course-proxy get pod -l app=client -o jsonpath='{.items[0].metadata.annotations.sidecar\.istio\.io/status}{"\n"}'
```

**Result**

```json
{"initContainers":["istio-init"],"containers":["istio-proxy"],"volumes":["workload-socket","credential-socket","workload-certs","istio-envoy","istio-data","istio-podinfo","istio-token","istiod-ca-cert"],"imagePullSecrets":null,"revision":"default"}
```

**What you should see.** New pods with `2/2`. The annotation `sidecar.istio.io/status` is the injector's receipt, listing what it added: `"initContainers":["istio-init"],"containers":["istio-proxy"]`, eight volumes, and `"revision":"default"`.

### 3. Test each injection rule

Each pod below tests one row of the webhook table, so run them in order, because the namespace labels change in between:

**Command**

```bash
kubectl -n course-proxy run opt-out-label --image=curlimages/curl:8.11.1 \
  --labels=sidecar.istio.io/inject=false --command -- sleep infinity
```

**Result**

```text
pod/opt-out-label created
```

**Command**

```bash
kubectl -n course-proxy run opt-out-annotation --image=curlimages/curl:8.11.1 \
  --annotations=sidecar.istio.io/inject=false --command -- sleep infinity
```

**Result**

```text
pod/opt-out-annotation created
```

**Command**

```bash
kubectl label namespace course-proxy istio-injection-
```

**Result**

```text
namespace/course-proxy unlabeled
```

**Command**

```bash
kubectl label namespace course-proxy istio.io/rev=default
```

**Result**

```text
namespace/course-proxy labeled
```

**Command**

```bash
kubectl -n course-proxy run by-revision --image=curlimages/curl:8.11.1 --command -- sleep infinity
```

**Result**

```text
pod/by-revision created
```

**Command**

```bash
kubectl label namespace course-proxy istio-injection=disabled
```

**Result**

```text
namespace/course-proxy labeled
```

**Command**

```bash
kubectl -n course-proxy run disabled-wins --image=curlimages/curl:8.11.1 --command -- sleep infinity
```

**Result**

```text
pod/disabled-wins created
```

**Command**

```bash
kubectl label namespace course-proxy istio.io/rev- istio-injection-
```

**Result**

```text
namespace/course-proxy unlabeled
```

**Command**

```bash
kubectl -n course-proxy run no-label --image=curlimages/curl:8.11.1 --command -- sleep infinity
```

**Result**

```text
pod/no-label created
```

**Command**

```bash
kubectl -n course-proxy run opt-in --image=curlimages/curl:8.11.1 \
  --labels=sidecar.istio.io/inject=true --command -- sleep infinity
```

**Result**

```text
pod/opt-in created
```

**Command**

```bash
kubectl label namespace course-proxy istio-injection=enabled
```

**Result**

```text
namespace/course-proxy labeled
```

**Command**

```bash
kubectl -n course-proxy get pod opt-out-label opt-out-annotation by-revision disabled-wins no-label opt-in \
  -o custom-columns='NAME:.metadata.name,CONTAINERS:.spec.containers[*].name'
```

**Result**

```text
NAME                 CONTAINERS
opt-out-label        opt-out-label
opt-out-annotation   opt-out-annotation
by-revision          by-revision,istio-proxy
disabled-wins        disabled-wins
no-label             no-label
opt-in               opt-in,istio-proxy
```

**What you should see.** Each line matches a rule from the concept section:

1. The label and the annotation both keep the sidecar out.
2. `istio.io/rev=default` injects on its own.
3. `istio-injection=disabled` beats the revision label.
4. A pod in an unlabelled namespace gets a sidecar only when it asks for one.

Now ask `check-inject` about the two opt-out pods:

**Command**

```bash
istioctl x check-inject -n course-proxy opt-out-label
```

**Result**

```text
WEBHOOK                 REVISION  INJECTED      REASON
istio-sidecar-injector  default   ✘             Pod has sidecar.istio.io/inject=false label, preventing injection
```

**Command**

```bash
istioctl x check-inject -n course-proxy opt-out-annotation
```

**Result**

```text
WEBHOOK                 REVISION  INJECTED      REASON
istio-sidecar-injector  default   ✔             Namespace label istio-injection=enabled matches
```

**Command**

```bash
kubectl -n course-proxy delete pod opt-out-label opt-out-annotation by-revision disabled-wins no-label opt-in --wait=false
```

**Result**

```text
pod "opt-out-label" deleted
pod "opt-out-annotation" deleted
pod "by-revision" deleted
pod "disabled-wins" deleted
pod "no-label" deleted
pod "opt-in" deleted
```

**What you should see.** The label case shows `✘` with `Pod has sidecar.istio.io/inject=false label, preventing injection`, while the annotation case shows `✔` with `Namespace label istio-injection=enabled matches`, although that pod has no sidecar, because `check-inject` reads only the webhook selectors and the annotation lives one level deeper, inside istiod. Prefer the label, because the API server then skips the webhook call entirely, and tools report the truth.

### 4. Read the iptables rules inside the pod

**Command**

```bash
kubectl -n course-proxy get pod -l app=client -o jsonpath='{.items[0].spec.initContainers[0].args}{"\n"}'
```

**Result**

```json
["istio-iptables","-p","15001","-z","15006","-u","1337","-m","REDIRECT","-i","*","-x","","-b","*","-d","15090,15021,15020","--log_output_level=default:info"]
```

**Command**

```bash
NODE=k3d-k8s-lab-server-0
```

**Result**

```text
No output.
```

**Command**

```bash
POD=$(kubectl -n course-proxy get pod -l app=client -o jsonpath='{.items[0].metadata.name}')
```

**Result**

```text
No output.
```

**Command**

```bash
CID=$(docker exec $NODE crictl ps --name curl --label io.kubernetes.pod.name=$POD -q)
```

**Result**

```text
No output.
```

**Command**

```bash
PID=$(docker exec $NODE crictl inspect --output go-template --template '{{.info.pid}}' $CID)
```

**Result**

```text
No output.
```

**Command**

```bash
docker exec $NODE nsenter -t $PID -n iptables-save -t nat | tail -2
```

**Result**

```text
# Warning: iptables-legacy tables present, use iptables-legacy-save to see them
COMMIT
# Completed on Sat Nov 14 23:23:18 2026
```

**Command**

```bash
docker exec $NODE nsenter -t $PID -n iptables-legacy-save -t nat | grep -E '^-A'
```

**Result**

```text
-A PREROUTING -p tcp -j ISTIO_INBOUND
-A OUTPUT -p tcp -j ISTIO_OUTPUT
-A ISTIO_INBOUND -p tcp -m tcp --dport 15008 -j RETURN
-A ISTIO_INBOUND -p tcp -m tcp --dport 15090 -j RETURN
-A ISTIO_INBOUND -p tcp -m tcp --dport 15021 -j RETURN
-A ISTIO_INBOUND -p tcp -m tcp --dport 15020 -j RETURN
-A ISTIO_INBOUND -p tcp -j ISTIO_IN_REDIRECT
-A ISTIO_IN_REDIRECT -p tcp -j REDIRECT --to-ports 15006
-A ISTIO_OUTPUT -s 127.0.0.6/32 -o lo -j RETURN
-A ISTIO_OUTPUT ! -d 127.0.0.1/32 -o lo -p tcp -m tcp ! --dport 15008 -m owner --uid-owner 1337 -j ISTIO_IN_REDIRECT
-A ISTIO_OUTPUT -o lo -m owner ! --uid-owner 1337 -j RETURN
-A ISTIO_OUTPUT -m owner --uid-owner 1337 -j RETURN
-A ISTIO_OUTPUT ! -d 127.0.0.1/32 -o lo -p tcp -m tcp ! --dport 15008 -m owner --gid-owner 1337 -j ISTIO_IN_REDIRECT
-A ISTIO_OUTPUT -o lo -m owner ! --gid-owner 1337 -j RETURN
-A ISTIO_OUTPUT -m owner --gid-owner 1337 -j RETURN
-A ISTIO_OUTPUT -d 127.0.0.1/32 -j RETURN
-A ISTIO_OUTPUT -j ISTIO_REDIRECT
-A ISTIO_REDIRECT -p tcp -j REDIRECT --to-ports 15001
```

The middle lines find the app container's process ID, the same way module 3.15 did, and `nsenter -n` then runs iptables inside that process's network namespace.

**What you should see.** First the arguments from the concept table, and then a surprise: `iptables-save` shows an empty NAT table and a warning, `iptables-legacy tables present, use iptables-legacy-save to see them`. Linux has two iptables back ends, the older legacy one and the newer nftables one, and `istio-init` in Istio 1.24 picked legacy while the node's own tools default to nftables, so the rules exist in the other back end, which `iptables-legacy-save` shows, as the last command above prints.

Read it in the diagram's order:

1. Inbound: ports 15008, 15090, 15021 and 15020 return early. Port 15008 is HBONE, the others are Envoy's metrics and health ports from the `-d` flag. Everything else goes to 15006.
2. Outbound: connections from `127.0.0.6` return, because they are Envoy calling the app.
3. Connections owned by user 1337 return, so Envoy's own traffic leaves the pod. The same rules repeat for group 1337.
4. Connections to `127.0.0.1` return, so the app talks to itself freely.
5. Everything left goes to `ISTIO_REDIRECT`, port 15001.

### 5. Let one port skip the sidecar

Some traffic shouldn't pass through Envoy, such as a database driver with its own TLS, and the annotation `traffic.sidecar.istio.io/excludeOutboundPorts` tells `istio-init` to leave those ports alone. First check what httpbin sees today, then add the annotation:

**Command**

```bash
kubectl -n course-proxy exec deploy/client -c curl -- curl -s http://httpbin:8000/headers | grep -oE '"(X-Forwarded-Client-Cert|X-Envoy-Attempt-Count)"'
```

**Result**

```text
"X-Envoy-Attempt-Count"
"X-Forwarded-Client-Cert"
```

**Command**

```bash
cat platform-engineering/manifests/3.17-exclude-port.yaml
```

**Result**

```yaml
# Module 3.17: a patch for the client Deployment. It tells istio-init to leave outgoing
# connections to port 8000 alone, so they skip the client's own Envoy. Apply it with
#   kubectl -n course-proxy patch deploy client --patch-file platform-engineering/manifests/3.17-exclude-port.yaml
spec:
  template:
    metadata:
      annotations:
        traffic.sidecar.istio.io/excludeOutboundPorts: "8000"
```

**Command**

```bash
kubectl -n course-proxy patch deploy client --patch-file platform-engineering/manifests/3.17-exclude-port.yaml
```

**Result**

```text
deployment.apps/client patched
```

**Command**

```bash
kubectl -n course-proxy rollout status deploy/client
```

**Result**

```text
deployment "client" successfully rolled out
```

**Command**

```bash
kubectl -n course-proxy get pod -l app=client -o jsonpath='{.items[*].spec.initContainers[0].args}{"\n"}'
```

**Result**

```json
["istio-iptables","-p","15001","-z","15006","-u","1337","-m","REDIRECT","-i","*","-x","","-b","*","-d","15090,15021,15020","-o","8000","--log_output_level=default:info"]
```

**Command**

```bash
kubectl -n course-proxy exec deploy/client -c curl -- curl -s http://httpbin:8000/headers | grep -oE '"(X-Forwarded-Client-Cert|X-Envoy-Attempt-Count|Traceparent)"'
```

**Result**

```text
"Traceparent"
```

**What you should see.** Before the patch, httpbin sees `X-Envoy-Attempt-Count` and `X-Forwarded-Client-Cert`, the headers the client's Envoy adds. After the patch, the new pod's `istio-init` carries one extra pair of arguments, `"-o","8000"`, and the same request arrives with only `Traceparent`.

The connection skipped the client's Envoy, so no mTLS and no client identity reached httpbin, while the request still passed httpbin's own Envoy on the way in, which added the trace header. httpbin accepts plain text because its mTLS mode is PERMISSIVE, so under STRICT this call would fail.

Undo the patch:

**Command**

```bash
kubectl -n course-proxy rollout undo deploy/client
```

**Result**

```text
deployment.apps/client rolled back
```

**Command**

```bash
kubectl -n course-proxy rollout status deploy/client
```

**Result**

```text
Waiting for deployment "client" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "client" rollout to finish: 1 old replicas are pending termination...
deployment "client" successfully rolled out
```

### 6. Measure the config, then cut it with a Sidecar resource

Wait until `kubectl -n course-proxy get pods` shows one client pod, then count what the client's Envoy holds:

**Command**

```bash
for t in cluster listener route endpoint; do printf "%-9s" $t; istioctl proxy-config $t deploy/client -n course-proxy | tail -n +2 | wc -l; done
```

**Result**

```text
cluster        61
listener       75
route          45
endpoint       51
```

**Command**

```bash
kubectl -n course-proxy exec deploy/client -c istio-proxy -- pilot-agent request GET config_dump | wc -c
```

**Result**

```text
  718023
```

**Command**

```bash
kubectl -n course-proxy exec deploy/client -c istio-proxy -- pilot-agent request GET memory | grep allocated
```

**Result**

```text
 "allocated": "11477520",
```

`pilot-agent request` asks Envoy's admin port from inside the pod, where `config_dump` is Envoy's whole running config and `memory` reports its heap.

**What you should see.** The counts above, from this run: 61 clusters and 718 KB of config for a client that calls one Service, while an earlier run counted 62 clusters and 725 KB. Now apply the Sidecar resource and count again:

**Command**

```bash
cat platform-engineering/manifests/3.17-sidecar-scope.yaml
```

**Result**

```yaml
# Module 3.17: limit what every sidecar in course-proxy hears about.
# A Sidecar named "default" with no workloadSelector applies to the whole namespace.
# egress.hosts lists "namespace/host" patterns: "./*" means every Service in this
# namespace, "istio-system/*" keeps istiod reachable. Everything else drops out of the
# proxies' config, which shrinks it and the memory it needs.
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: default
  namespace: course-proxy
spec:
  egress:
    - hosts:
        - "./*"
        - "istio-system/*"
```

**Command**

```bash
kubectl apply -f platform-engineering/manifests/3.17-sidecar-scope.yaml
```

**Result**

```text
sidecar.networking.istio.io/default created
```

**Command**

```bash
for t in cluster listener route endpoint; do printf "%-9s" $t; istioctl proxy-config $t deploy/client -n course-proxy | tail -n +2 | wc -l; done
```

**Result**

```text
cluster        16
listener       26
route          11
endpoint       12
```

**Command**

```bash
kubectl -n course-proxy exec deploy/client -c istio-proxy -- pilot-agent request GET config_dump | wc -c
```

**Result**

```text
  453599
```

**Command**

```bash
istioctl proxy-config cluster deploy/client -n course-proxy --direction outbound
```

**Result**

```text
SERVICE FQDN                               PORT      SUBSET     DIRECTION     TYPE     DESTINATION RULE
httpbin.course-proxy.svc.cluster.local     8000      -          outbound      EDS
istiod.istio-system.svc.cluster.local      443       -          outbound      EDS
istiod.istio-system.svc.cluster.local      15010     -          outbound      EDS
istiod.istio-system.svc.cluster.local      15012     -          outbound      EDS
istiod.istio-system.svc.cluster.local      15014     -          outbound      EDS
kiali.istio-system.svc.cluster.local       9090      -          outbound      EDS
kiali.istio-system.svc.cluster.local       20001     -          outbound      EDS
```

**What you should see.** Within seconds, and without a restart, the counts drop to the ones above. The outbound clusters shrink to httpbin, istiod and Kiali, which also lives in `istio-system`, and the config dump drops by about a third rather than more, because the inbound listener on 15006 and Envoy's bootstrap stay the same size whatever the Sidecar says.

Envoy rarely hands memory back, so the heap shows the saving only in a fresh pod. Restart the client, wait a minute, and measure again:

**Command**

```bash
kubectl -n course-proxy rollout restart deploy/client
```

**Result**

```text
deployment.apps/client restarted
```

**Command**

```bash
kubectl -n course-proxy rollout status deploy/client
```

**Result**

```text
deployment "client" successfully rolled out
```

**Command**

```bash
kubectl -n course-proxy exec deploy/client -c istio-proxy -- pilot-agent request GET memory | grep allocated
```

**Result**

```text
 "allocated": "6983624",
```

**What you should see.** `"allocated": "6983624"` in this run and `"7107016"` in an earlier one, so about 7 MB against 11.5 to 11.8 MB before, which is about 40% less Envoy heap on a small lab. `kubectl top` showed the whole `istio-proxy` container at 29 MiB with the Sidecar and 35 MiB without.

Now the catch. Call a Service outside the list:

**Command**

```bash
kubectl -n course-proxy exec deploy/client -c curl -- curl -s -m 5 -o /dev/null -w "headlamp %{http_code}\n" http://headlamp.headlamp/
```

**Result**

```text
headlamp 200
```

**Command**

```bash
kubectl -n course-proxy exec deploy/client -c curl -- curl -s -m 5 -o /dev/null -w "frontend %{http_code}\n" http://frontend.shop:3000/healthz
```

**Result**

```text
frontend 000
command terminated with exit code 52
```

**What you should see.** `headlamp 200`, then `frontend 000` with `command terminated with exit code 52`, an empty reply. Both calls left through `PassthroughCluster`, as plain TCP with no mTLS. Headlamp sits outside the mesh and doesn't care, but the frontend lives in the ambient `shop` namespace, where a STRICT PeerAuthentication refuses plain text. Before the Sidecar, the client's Envoy knew the frontend and spoke mTLS to it, while now it knows nothing about it and passes the bytes through blind.

### 7. Block unknown destinations

**Command**

```bash
diff platform-engineering/manifests/3.17-sidecar-scope.yaml platform-engineering/manifests/3.17-sidecar-registry-only.yaml
```

**Result**

```text
1,5c1,3
< # Module 3.17: limit what every sidecar in course-proxy hears about.
< # A Sidecar named "default" with no workloadSelector applies to the whole namespace.
< # egress.hosts lists "namespace/host" patterns: "./*" means every Service in this
< # namespace, "istio-system/*" keeps istiod reachable. Everything else drops out of the
< # proxies' config, which shrinks it and the memory it needs.
---
> # Module 3.17: the same Sidecar as 3.17-sidecar-scope.yaml, plus an outbound policy.
> # REGISTRY_ONLY sends any destination the proxy doesn't know to BlackHoleCluster,
> # so a pod in course-proxy reaches only the hosts listed under egress.
15a14,15
>   outboundTrafficPolicy:
>     mode: REGISTRY_ONLY
```

**Command**

```bash
kubectl apply -f platform-engineering/manifests/3.17-sidecar-registry-only.yaml
```

**Result**

```text
sidecar.networking.istio.io/default configured
```

**Command**

```bash
kubectl -n course-proxy exec deploy/client -c curl -- curl -s -m 5 -o /dev/null -w "headlamp %{http_code}\n" http://headlamp.headlamp/
```

**Result**

```text
headlamp 000
command terminated with exit code 56
```

**Command**

```bash
kubectl -n course-proxy exec deploy/client -c curl -- curl -s -o /dev/null -w "httpbin %{http_code}\n" http://httpbin:8000/status/200
```

**Result**

```text
httpbin 200
```

**What you should see.** `headlamp 000` with `command terminated with exit code 56`, a reset connection, and `httpbin 200`, because the unknown destination now goes to `BlackHoleCluster`, which drops it. Port 80 on Headlamp isn't a port Envoy knows as HTTP for this pod, so Envoy treats the call as TCP and resets it instead of answering with an HTTP error. Module 3.20 sets the same policy mesh-wide, in istiod's config.

### 8. Set the sidecar's own resources

**Command**

```bash
kubectl -n course-proxy get pod -l app=httpbin -o jsonpath='{.items[0].spec.containers[?(@.name=="istio-proxy")].resources}{"\n"}'
```

**Result**

```json
{"limits":{"cpu":"2","memory":"1Gi"},"requests":{"cpu":"100m","memory":"128Mi"}}
```

**Command**

```bash
cat platform-engineering/manifests/3.17-proxy-resources.yaml
```

**Result**

```yaml
# Module 3.17: a patch for the httpbin Deployment. The annotations sit on the pod
# template, because the injector reads them from each new pod. Apply it with
#   kubectl -n course-proxy patch deploy httpbin --patch-file platform-engineering/manifests/3.17-proxy-resources.yaml
spec:
  template:
    metadata:
      annotations:
        sidecar.istio.io/proxyCPU: "50m"
        sidecar.istio.io/proxyMemory: "64Mi"
        sidecar.istio.io/proxyCPULimit: "200m"
        sidecar.istio.io/proxyMemoryLimit: "128Mi"
```

**Command**

```bash
kubectl -n course-proxy patch deploy httpbin --patch-file platform-engineering/manifests/3.17-proxy-resources.yaml
```

**Result**

```text
deployment.apps/httpbin patched
```

**Command**

```bash
kubectl -n course-proxy rollout status deploy/httpbin
```

**Result**

```text
deployment "httpbin" successfully rolled out
```

**Command**

```bash
kubectl -n course-proxy get pod -l app=httpbin -o jsonpath='{.items[0].spec.containers[?(@.name=="istio-proxy")].resources}{"\n"}'
```

**Result**

```json
{"limits":{"cpu":"200m","memory":"128Mi"},"requests":{"cpu":"50m","memory":"64Mi"}}
```

**What you should see.** The lab's default first, then, once the old pod is gone, the new pod's values in the last line.

The default request of 128 MiB is about four times what the proxy really uses here, so on a node with 50 sidecar pods those requests reserve over 6 GiB that the scheduler never hands to anyone else. The limit matters too, because if you set the memory limit below what the proxy needs for its config, the kernel kills Envoy and the pod drops every connection, and step 6's numbers tell you where that floor sits.

### 9. Compare with ambient on the same node

Deploy the same two apps in an ambient namespace:

**Command**

```bash
kubectl apply -f platform-engineering/manifests/3.17-ambient-apps.yaml
```

**Result**

```text
namespace/course-ambient created
serviceaccount/httpbin created
serviceaccount/client created
deployment.apps/httpbin created
service/httpbin created
deployment.apps/client created
```

**Command**

```bash
kubectl -n course-ambient rollout status deploy/client
```

**Result**

```text
deployment "client" successfully rolled out
```

**Command**

```bash
kubectl -n course-ambient rollout status deploy/httpbin
```

**Result**

```text
deployment "httpbin" successfully rolled out
```

Then measure latency. The function below sends 300 requests from each client over one kept-alive connection and prints the median (p50) and the 95th percentile (p95):

**Command**

```bash
latency() {
```

**Result**

```text
  kubectl -n "$1" exec deploy/client -c curl -- sh -c 'curl -s -w "%{time_total}\n" $(for i in $(seq 1 300); do printf -- "-o /dev/null http://httpbin:8000/get "; done) | sort -n | awk "{a[NR]=\$1} END {printf \"p50 %.2f ms, p95 %.2f ms\n\", a[int(NR*0.5)]*1000, a[int(NR*0.95)]*1000}"'
}
```

**Command**

```bash
latency course-proxy
```

**Result**

```text
p50 0.27 ms, p95 0.42 ms
```

**Command**

```bash
latency course-ambient
```

**Result**

```text
p50 0.12 ms, p95 0.28 ms
```

**Command**

```bash
kubectl label namespace course-ambient istio.io/dataplane-mode-
```

**Result**

```text
namespace/course-ambient unlabeled
```

**Command**

```bash
latency course-ambient
```

**Result**

```text
p50 0.09 ms, p95 0.30 ms
```

**Command**

```bash
kubectl label namespace course-ambient istio.io/dataplane-mode=ambient
```

**Result**

```text
namespace/course-ambient labeled
```

The middle lines take `course-ambient` out of the mesh for one measurement, so you get a baseline without any proxy, which in ambient mode takes a label and no restart.

**What you should see.** The test runs for this module gave these ranges, and the transcript above is one of those runs:

| Path | p50 | p95 |
|---|---|---|
| sidecar to sidecar, two Envoys | 0.22 to 0.28 ms | 0.35 to 0.45 ms |
| ambient, ztunnel only | 0.07 to 0.12 ms | 0.13 to 0.30 ms |
| no mesh | 0.05 to 0.09 ms | 0.19 to 0.30 ms |

On a kept-alive connection ambient adds almost nothing, because ztunnel only moves bytes through a tunnel it already opened, while two Envoys add about 0.2 ms, because each one parses and rebuilds every HTTP request. The absolute numbers stay tiny on one node, but the difference grows with request size, with CPU limits, and with L7 features like retries. Ambient with a waypoint adds one Envoy back, so it lands between the two.

Now the memory:

**Command**

```bash
kubectl top pod -n course-proxy --containers
```

**Result**

```text
POD                       NAME          CPU(cores)   MEMORY(bytes)
client-7c4c4dd89b-lkmfz   curl          0m           0Mi
client-7c4c4dd89b-lkmfz   istio-proxy   3m           30Mi
httpbin-8669c4f84-cr4xn   httpbin       1m           2Mi
httpbin-8669c4f84-cr4xn   istio-proxy   5m           28Mi
```

**Command**

```bash
kubectl top pod -n course-ambient --containers
```

**Result**

```text
POD                       NAME      CPU(cores)   MEMORY(bytes)
client-57854fb759-jm222   curl      3m           0Mi
httpbin-fb884c77d-48ftg   httpbin   2m           3Mi
```

**Command**

```bash
kubectl top pod -n istio-system | grep ztunnel
```

**Result**

```text
ztunnel-htqw5            5m           22Mi
```

**What you should see.** In the test run each `istio-proxy` used 27 to 38 MiB, depending on the Sidecar resource and the time since start, while the ambient pods had no proxy at all: `curl` used 0 to 2 MiB and `httpbin` 3 to 7 MiB, and ztunnel used 17 to 22 MiB for every ambient pod on the node together. So the sidecar cost grows with every pod, while ztunnel's cost grows with every node.

## Investigate

1. A colleague labels a namespace `istio.io/rev=default` but keeps an old `istio-injection=disabled` label "just in case". New pods get no sidecar. Which webhook would have fired, and which selector stopped it?
2. In step 6, the Sidecar shrank listeners from 75 to 26. Which kind of listener disappeared? Compare `istioctl proxy-config listener deploy/client -n course-proxy` with the Sidecar applied and after `kubectl -n course-proxy delete sidecar default`.
3. Step 5 excluded port 8000 on the client. Which annotation would make httpbin's sidecar ignore incoming traffic on port 8080 instead, and what would httpbin's access log then miss?
4. Your team runs 300 sidecar pods and wants to cut proxy memory. List three things from this module, in the order you'd try them.

<details>
<summary>Answers</summary>

1. `rev.namespace.sidecar-injector` would have fired for `istio.io/rev=default`, but its namespace selector also demands `istio-injection` DoesNotExist, and the namespace has that label, so the webhook skips the pod. `namespace.sidecar-injector` doesn't match either, because it wants the value `enabled`, as step 3's `disabled-wins` pod showed.
2. Outbound listeners for other namespaces' Services, which Envoy builds in two shapes. An HTTP port gets one shared listener on `0.0.0.0`, such as `0.0.0.0 3000` for the shop's frontend and `0.0.0.0 80` for Headlamp, while a TCP port gets one listener per Service IP, such as `10.43.100.21 6379` for the shop's Redis and `10.43.0.10 53` for kube-dns. With the Sidecar, only the ports of httpbin and the `istio-system` Services remain (8000, 9090, 15010, 15012, 15014, 20001 and 443), plus the fixed ones: 15001, 15006, 15008, 15021 and 15090.
3. `traffic.sidecar.istio.io/excludeInboundPorts: "8080"` on httpbin's pod template, so incoming connections to 8080 skip `ISTIO_IN_REDIRECT` and reach the app directly. httpbin's Envoy would log nothing for them, record no metrics with `reporter="destination"`, and enforce no AuthorizationPolicy or STRICT mTLS on that port. The client's sidecar still sends mTLS, which the app doesn't understand, so the call breaks: in the test run every call got `503` with `TLS_error ... WRONG_VERSION_NUMBER`. That's why inbound exclusions suit only ports that never carry mesh traffic, such as a metrics port scraped from outside.
4. First, a default Sidecar resource per namespace with `./*` and `istio-system/*`, widened per app as needed, because it cuts config for every proxy at once, and step 6 measured 40% less heap. Second, lower requests with `sidecar.istio.io/proxyMemory` and `proxyCPU`, based on measured use plus headroom, which frees scheduler capacity. Third, move namespaces that need only mTLS and L4 policy to ambient, where the per-pod cost drops to zero. Watch for `PassthroughCluster` in access logs after the first change, because a missing host fails quietly.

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

This deletes the `course-proxy` and `course-ambient` namespaces, with the Sidecar resource and the patched Deployments inside them.
