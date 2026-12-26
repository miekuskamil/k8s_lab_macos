# Start here: Istio in one picture

Spend about 15 minutes with this guide before starting track 3, the Istio service mesh. You don't need a cluster. The picture will help you see what each Istio resource does and, just as importantly, which proxy applies it. The modules build on that overview one idea at a time.

![Istio in one picture: the lab's request path, with every Istio resource grouped by the proxy that enforces it](../docs/diagrams/istio-resources.svg)

Want to move boxes around or add your own notes? Open [`docs/diagrams/istio-resources.excalidraw`](../docs/diagrams/istio-resources.excalidraw) at [excalidraw.com](https://excalidraw.com) (menu, Open). `docs/diagrams/make-istio-resources.py` generates both files.

## How to read the picture

The picture contains three kinds of things. Keeping them separate makes Istio easier to understand.

1. **Your pods** run the frontend, two backend versions and Redis. They run your application code and don't need to know about the mesh.
2. **Proxies** are the ingress gateway, the waypoint and ztunnel. They sit in the request path and do the work: encrypting, routing, checking and counting traffic.
3. **Resources you write** are YAML instructions for the proxies. A resource has no effect on its own; it matters only when a proxy applies it.

istiod, the control plane, connects your resources to the proxies. It reads the resources and sends each proxy the configuration it needs. istiod directs traffic indirectly; it never handles a request itself.

## Follow one request

Follow one call through the picture: `GET http://localhost:8080/api/orders`.

1. **The browser reaches the ingress gateway.** The ingress gateway is the cluster's front door. The **Gateway** resource opens its port. If you added TLS (module 3.10), the encryption used by HTTPS, the gateway also decrypts the connection here using the certificate referenced by the Gateway resource.
2. **The gateway checks the caller and selects a route.** This is the first point where the mesh decides who may enter.
   - A **RequestAuthentication** checks the user's token, if one arrives (module 3.12).
   - An **AuthorizationPolicy** on the gateway decides whether a token is required.
   - An **HTTPRoute** sends path `/` to the frontend.
3. **ztunnel carries the request to the frontend.** Traffic between mesh pods passes through a tunnel that ztunnel builds with mTLS. Both ends prove their identities, and ztunnel encrypts the traffic. A **PeerAuthentication** set to `STRICT` rejects plain-text traffic; without it, a pod outside the mesh could still connect without encryption.
4. **The frontend calls `backend:8000`.** Because the backend has a waypoint, ztunnel delivers the call to that waypoint instead of directly to a backend pod.
5. **The waypoint reads the HTTP request and applies three kinds of rules.**
   - An **AuthorizationPolicy** decides *whether* the frontend may call this path.
   - An **HTTPRoute** (or a **VirtualService**) decides *where* the request goes: for example, 90% to v1 and 10% to v2, or to the version selected by a header.
   - A **DestinationRule** decides *how* the waypoint talks to the selected pods: how many connections to open at once, which repeatedly failing pods to skip, and whether to use TLS.
6. **ztunnel carries the request from the waypoint to a backend pod.** A second **AuthorizationPolicy** works at L4, the connection level, and allows only the waypoint to open that connection. That prevents another pod from bypassing the waypoint's HTTP (L7) rules.
7. **Traffic leaving the mesh** can use a **ServiceEntry** to give an outside host such as `httpbin.org` a name in the mesh. The same kinds of rules can then apply to it (module 3.11).

Throughout the request, proxies report metrics, traces and logs. The **Telemetry** resource controls where traces go and which logs are written (module 3.6).

## Where, how, and whether

Three resources commonly appear at the waypoint. They are easy to confuse, but each answers a different question.

| Question | Resource | Example |
|---|---|---|
| **Whether** may this caller do this? | AuthorizationPolicy | only `sa/frontend` may call `GET /api/*` |
| **Where** does the request go? | HTTPRoute or VirtualService | 90% to v1, 10% to v2 |
| **How** do we talk to the destination? | DestinationRule | at most 1 pending request; eject a pod after 5 errors |

The proxy checks *whether* to allow a request before sending it anywhere. A denied request never reaches a pod; *where* and *how* apply only after it passes that check.

## Two APIs for the same job

Istio introduced its own routing API in 2017. Later, the Kubernetes project created a standard API, the Gateway API. Istio supports both, and you'll encounter both in real clusters, so it's useful to recognize each one.

| Job | Gateway API (what this course uses first) | Istio API (older, still everywhere) |
|---|---|---|
| Open a port for outside traffic | `Gateway` (`gateway.networking.k8s.io`), Istio creates the proxy for you | `Gateway` (`networking.istio.io`) on gateway pods you deploy yourself |
| Route requests | `HTTPRoute` | `VirtualService` |
| Split traffic between versions | weights on `backendRefs`, one Service per version | weights on `route` entries, versions as `subsets` in a DestinationRule |
| Inject faults | not available | `VirtualService` with `fault` |
| Connection pool, outlier detection, TLS to a backend | not available | `DestinationRule` (works together with HTTPRoute too) |

Both APIs have a resource named `Gateway`. Check the `apiVersion` line to tell them apart. Module 3.14 builds the same setup with both APIs side by side.

## Ambient mode and sidecar mode in one sentence each

- In **ambient** mode, one shared ztunnel per node encrypts traffic and handles L4, the connection level. A waypoint runs only for services that need HTTP features. The picture shows ambient mode, which the lab uses in its `shop` namespace.
- In **sidecar** mode (module 3.9), an Envoy proxy inside every pod does both jobs.

The resources are the same in both modes; only the proxy that applies them changes.

## Next

- Keep the [glossary](glossary.md) open in a tab. It explains every resource and term in this course, with small examples.
- Then start the track with [module 3.1: what a mesh adds](3-istio/01-what-a-mesh-adds.md).
