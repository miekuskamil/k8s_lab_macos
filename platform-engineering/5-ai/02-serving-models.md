# Module 5.2: serving models inside the cluster

> New to a term here, like VirtualService or waypoint? The [glossary](../glossary.md) explains every Istio resource and term in this course.

**Before this module:** [module 5.1](01-llm-in-the-shop.md), for the AI basics. Step 3 puts a waypoint, the mesh's HTTP proxy, in front of the model servers, and the concept below explains what it changes. The Istio track's [module 3.4](../3-istio/04-traffic-routing.md) covers routing in depth.

**You need:** the lab running (`./lab.sh start` starts or repairs it), and internet access: the module downloads about 900 MB of models, once per run.

Module 5.1 called a model outside Kubernetes. Teams also run models inside a cluster for privacy, lower cost, or access to a GPU cluster. Here you will deploy two small model servers and see why they behave differently from normal APIs:

1. A model server is a heavy workload that starts slowly.
2. Requests differ hugely in cost, and that confuses load balancers.
3. A request names its model in the body, where routers don't look.

The load-balancing problem has led to a new Kubernetes standard.

Time: about 50 minutes. This is the second of three AI modules. It downloads about 900 MB of models, once per run.

## Concept: a model server is an odd workload

| | A normal web service | A model server |
|---|---|---|
| Container image | tens of MB | hundreds of MB to several GB |
| Data it needs before it starts | none | the model file: 0.4 GB here, 5 to 150 GB in production |
| Time to become ready | seconds | until the model sits in memory: seconds to minutes |
| Cost of one request | about the same for every request | from milliseconds to minutes, depending on prompt and answer length |
| Requests at once | hundreds | a handful per GPU, often one |

The lab runs **llama.cpp**, a fast open-source model server, with two tiny models:

- Qwen2.5 0.5B Instruct (490 MB) runs on two replicas.
- SmolLM2 360M Instruct (390 MB) runs on one replica.

Each replica handles one request at a time (`--parallel 1`) and queues the rest, like a busy GPU. llama.cpp uses the OpenAI-compatible `/v1/chat/completions` API, which most AI tools can call.

## Concept: why LLM load balancing is hard

A normal load balancer assumes requests take about the same time. Model requests do not: "Say hi" takes 30 milliseconds, but "Write a long story" keeps a server busy for 25 seconds. If a short question lands behind the long one, it waits even when another replica is idle. It is like a full trolley blocking one checkout while another checkout is free.

The diagram shows how this happens with ztunnel. It spreads connections, but does not inspect the requests they carry:

![ztunnel balances connections, so short questions land on a replica busy with a long story](../../docs/diagrams/chapters/5.2-l4-balancing.svg)

Each method can see different information:

| Method | Decides by | Knows about request cost? |
|---|---|---|
| ztunnel (L4) | connection, round robin or random | no |
| Waypoint, Istio's default `LEAST_REQUEST` | number of requests in progress: picks two pods at random, takes the less busy one | a little: it counts requests, not their size |
| Gateway API Inference Extension | the model server's own metrics: queue length, memory cache use | yes |

You will measure the first two methods. The third needs a newer Istio version than this lab uses.

Use these three facts to predict what the tests will show:

- Each replica has one slot (`--parallel 1`), so one request runs and the others wait in that replica's queue.
- `llm-load.sh` opens a new connection for every short question.
- One of the two replicas stays busy with the long story the whole time.

ztunnel picks a pod for each new connection without checking its queue. Each short question therefore has about a one-in-two chance of landing behind the long story. Expect about 5 of 10 questions to get stuck.

The waypoint sees each HTTP request and counts how many requests are in progress for each pod. Its `LEAST_REQUEST` method picks two pods at random, then chooses the less busy one. A short request lands on the busy pod only if both picks choose it. With two pods, that happens about one time in four. Expect about 2 or 3 of 10 questions to get stuck, then compare that prediction with steps 2 and 3.

This is the difference between layer 4 (L4) and layer 7 (L7) balancing. kube-proxy and ztunnel choose a pod for a connection. A proxy that reads HTTP, such as the waypoint, can choose for each request.

## The bigger picture: the Gateway API Inference Extension

Counting requests helps, but does not tell a balancer whether one request is short or long. To address this, the Kubernetes networking group published an extension to the Gateway API in 2025. It adds two parts:

- An **InferencePool** is a group of model server pods.
- An **endpoint picker** is a small service that the gateway asks "which pod should take this request?"

With the extension, the gateway handles each request in three steps:

1. The gateway receives a request for the pool and asks the endpoint picker for a pod.
2. The endpoint picker reads each server's metrics, such as the queue length `llamacpp:requests_deferred` from this module.
3. The endpoint picker answers with the pod that will respond fastest, and the gateway sends the request there.

A companion feature reads the model name from the JSON body, so one address serves many models.

Istio supports the extension from version 1.27. Serving systems such as llm-d, KServe and NVIDIA Dynamo use it. This lab runs Istio 1.24, so you will measure the problem and inspect the metrics the extension uses, but not install the extension itself.

Autoscaling has a similar problem. A GPU can be full while its server's CPU stays quiet, so CPU use may not show that requests are waiting. Teams often scale on queue length or tokens per second instead. KEDA is one autoscaler that reads these metrics from Prometheus.

## Why this way

**Why use llama.cpp instead of Ollama, as in module 5.1?** The official Ollama image is 2.8 GB. The llama.cpp server image is 300 MB and exposes the queue metrics used in this module. Both can serve the same GGUF model files.

**Why does an init container download the model?** Model files are large, and teams often change them without rebuilding the image. An init container downloads the file into a volume before the server starts. When two pods start together, each writes to a temporary file and renames it after the download finishes. This prevents a server from reading a partly downloaded file. Both pods still download a copy, which uses extra bandwidth. Production systems can avoid that by preloading models into a shared cache or an image volume.

**Why use a startup probe on `/health`?** While loading the model, llama.cpp returns `503` from `/health`; when it is ready, it returns `200`. The startup probe waits for `200`, so Kubernetes does not send requests to a pod that is still loading.

**Why route by a header when the request names its model in the body?** Gateway API and Istio route by HTTP headers and paths, not by reading request bodies. Reading each JSON body would use extra time and memory. The Inference Extension adds a separate router that can read the model name from the body.

## Do it

### 1. Deploy the model servers

**Command**

```bash
kubectl apply -f platform-engineering/manifests/5.2-namespace.yaml
```

**Result**

```text
namespace/ai created
persistentvolumeclaim/models created
servicemonitor.monitoring.coreos.com/ai-models created
```

**Command**

```bash
kubectl apply -f platform-engineering/manifests/5.2-llm-qwen.yaml -f platform-engineering/manifests/3.3-course-client.yaml
```

**Result**

```text
deployment.apps/llm-qwen created
service/llm-qwen created
serviceaccount/course-client unchanged
deployment.apps/course-client unchanged
```

**Command**

```bash
kubectl -n ai get pods -w          # Init, then Running 0/1, then 1/1. Ctrl-C when both are 1/1
```

**Result**

```text
NAME                        READY   STATUS     RESTARTS   AGE
llm-qwen-67bb5b994f-m9f6d   0/1     Init:0/1   0          8s
llm-qwen-67bb5b994f-s54sk   0/1     Init:0/1   0          8s
llm-qwen-67bb5b994f-s54sk   0/1     PodInitializing   0          21s
llm-qwen-67bb5b994f-m9f6d   0/1     PodInitializing   0          22s
llm-qwen-67bb5b994f-m9f6d   0/1     Running           0          38s
llm-qwen-67bb5b994f-s54sk   0/1     Running           0          38s
llm-qwen-67bb5b994f-m9f6d   0/1     Running           0          45s
llm-qwen-67bb5b994f-m9f6d   1/1     Running           0          45s
llm-qwen-67bb5b994f-s54sk   1/1     Running           0          45s
```

**Command**

```bash
kubectl -n ai logs deploy/llm-qwen -c fetch-model
```

**Result**

```text
Found 2 pods, using pod/llm-qwen-67bb5b994f-m9f6d
total 479884
drwxrwxrwx    1 root     root            66 Nov 14 23:36 .
drwxr-xr-x    1 root     root            12 Nov 14 23:36 ..
-rw-r--r--    1 curl_user curl_group 491400032 Nov 14 23:36 qwen2.5-0.5b-instruct-q4_k_m.gguf
```

The `-w` option keeps watching until you press Ctrl-C. This transcript ends when both pods are `1/1`.

**What you should see.** Watch each pod move through three stages:

1. The `fetch-model` init container downloads the model.
2. The server starts and shows `0/1` while it loads the model into memory.
3. The pod turns `1/1` once the model sits in memory.

In two test runs, both pods became ready after 39 seconds and 45 seconds.

Ask a question through the mesh:

**Command**

```bash
kubectl -n shop exec deploy/course-client -- curl -s http://llm-qwen.ai.svc.cluster.local:8080/v1/chat/completions \
  -H 'Content-Type: application/json' -d '{"messages":[{"role":"user","content":"What is Kubernetes?"}],"max_tokens":60}'
```

**Result**

```text
{"choices":[{"finish_reason":"length","index":0,"message":{"role":"assistant","content":"Kubernetes, short for \"containerized\" or \"containerized\" orchestration, is a platform that enables you to deploy and manage containerized applications, applications that run in containers, or containers that run in containers, on a distributed infrastructure. Kubernetes is a high-level, open-source, scalable,"}}],"created":1794699438,"model":"qwen2.5-0.5b","system_fingerprint":"b11889-d854d98ba","object":"chat.completion","usage":{"completion_tokens":60,"prompt_tokens":33,"total_tokens":93,"prompt_tokens_details":{"cached_tokens":0}},"id":"chatcmpl-ISUzQEZZYj4oXzb7JAtj6WTDU5tndA9u","timings":{"cache_n":0,"prompt_n":33,"prompt_ms":389.149,"prompt_per_token_ms":11.79239393939394,"prompt_per_second":84.80042348817548,"predicted_n":60,"predicted_ms":749.409,"predicted_per_token_ms":12.70184745762712,"predicted_per_second":78.72870488611692}}
```

**What you should see.** The JSON includes `"model":"qwen2.5-0.5b"`, an answer and a `timings` block. Compare this run with module 5.1:

| | Module 5.1: your Mac's GPU | This module: the cluster's CPU |
|---|---|---|
| Model size | 3 billion parameters (`qwen2.5:3b`) | 0.5 billion |
| Hardware | the Mac's GPU | two CPU cores (`--threads 2`, limit `cpu: "2"`) |
| Speed, warm | about 66 tokens per second | about 90 tokens per second |
| Answer quality | mostly right, follows instructions | often vague or slightly wrong |

The cluster model runs faster without a GPU because it is six times smaller. That speed comes with a trade-off:

- A bigger model gives better answers, but needs more memory and better hardware.
- A small model runs anywhere, but answers worse.

In an earlier test, a 14-billion-parameter model on the same Mac GPU produced about 13 tokens per second.

### 2. Get stuck behind a long request

**Command**

```bash
./platform-engineering/llm-load.sh
```

**Result**

```text
short questions (seconds): 0.1 0.0 0.0 0.1 0.0 25.8 25.4 22.4 21.9 21.5
long generation: 29 s
short questions stuck behind it (over 2 s): 5 of 10
```

The script runs three steps:

1. It starts one long generation (2,000 tokens, about 25 seconds).
2. It sends 10 short questions, half a second apart, all from inside the mesh.
3. It prints how long each short question took.

**What you should see.** Most short questions take 0.0 to 0.1 seconds. Some take about 20 seconds because they reached the replica still working on the long story and waited in its queue. In the test runs, 4, 6, 4, 4, 5 and 5 questions out of 10 got stuck. ztunnel balances connections but cannot see how long each request will take.

### 3. Balance per request with a waypoint

**Command**

```bash
kubectl apply -f platform-engineering/manifests/5.2-waypoint.yaml
```

**Result**

```text
gateway.gateway.networking.k8s.io/waypoint created
```

**Command**

```bash
kubectl label ns ai istio.io/use-waypoint=waypoint
```

**Result**

```text
namespace/ai labeled
```

**Command**

```bash
kubectl -n ai wait --for=condition=Programmed gateway/waypoint
```

**Result**

```text
gateway.gateway.networking.k8s.io/waypoint condition met
```

**Command**

```bash
./platform-engineering/llm-load.sh
```

**Result**

```text
short questions (seconds): 0.1 0.0 0.0 0.1 0.0 0.0 0.1 0.1 25.1 23.1
long generation: 29 s
short questions stuck behind it (over 2 s): 2 of 10
```

**Command**

```bash
./platform-engineering/llm-load.sh
```

**Result**

```text
short questions (seconds): 0.0 0.1 0.0 0.0 0.0 0.1 0.1 0.1 0.0 21.9
long generation: 29 s
short questions stuck behind it (over 2 s): 1 of 10
```

**Command**

```bash
./platform-engineering/llm-load.sh
```

**Result**

```text
short questions (seconds): 0.0 0.1 0.1 0.1 0.0 0.0 0.1 23.0 22.5 20.5
long generation: 27 s
short questions stuck behind it (over 2 s): 3 of 10
```

**What you should see.** Fewer questions get stuck, but the problem does not disappear. The test runs gave 3, 0, 1, 1, 5, 2, 1 and 3 stuck questions out of 10, averaging 2. Before the waypoint, the average was 4.7. `LEAST_REQUEST` picks two pods at random and chooses the one with fewer active requests. Two limits still matter:

- With only two replicas, both random picks sometimes land on the busy pod.
- `LEAST_REQUEST` counts requests, not their size.

To do better, a balancer needs to read each server's queue. That is the job of the Inference Extension's endpoint picker.

You can inspect the queue yourself. While `llm-load.sh` runs, open Explore in Grafana, choose Prometheus and run this query:

```text
llamacpp:requests_deferred
```

**What you should see.** The result has one line per pod, labelled `model="qwen"`. A value above 0 means at least one question is waiting in that pod's queue.

### 4. Two models behind one address

**Command**

```bash
kubectl apply -f platform-engineering/manifests/5.2-llm-smol.yaml
```

**Result**

```text
deployment.apps/llm-smol created
service/llm-smol created
```

**Command**

```bash
kubectl -n ai rollout status deploy/llm-smol
```

**Result**

```text
Waiting for deployment "llm-smol" rollout to finish: 0 of 1 updated replicas are available...
deployment "llm-smol" successfully rolled out
```

**Command**

```bash
kubectl apply -f platform-engineering/manifests/5.2-route-by-model.yaml
```

**Result**

```text
service/llm created
httproute.gateway.networking.k8s.io/llm-by-model created
```

**Command**

```bash
ask() { kubectl -n shop exec deploy/course-client -- curl -s http://llm.ai.svc.cluster.local:8080/v1/chat/completions \
  -H 'Content-Type: application/json' "$@" | grep -o '"model":"[^"]*"'; }
```

**Result**

```text
No output.
```

**Command**

```bash
ask -d '{"messages":[{"role":"user","content":"Name a colour."}],"max_tokens":12}'
```

**Result**

```text
"model":"qwen2.5-0.5b"
```

**Command**

```bash
ask -H 'x-model: smollm2' -d '{"messages":[{"role":"user","content":"Name a colour."}],"max_tokens":12}'
```

**Result**

```text
"model":"smollm2-360m"
```

**Command**

```bash
ask -d '{"model":"smollm2-360m","messages":[{"role":"user","content":"Name a colour."}],"max_tokens":12}'
```

**Result**

```text
"model":"qwen2.5-0.5b"
```

**What you should see.** The responses name `qwen2.5-0.5b`, then `smollm2-360m`, then `qwen2.5-0.5b` again. The third request named SmolLM2 in its body, using the standard OpenAI format. The route still chose Qwen because it reads headers, not the body.

## Investigate

1. You run four replicas instead of two. How would that change the results of step 3, and why?
2. A teammate proposes `loadBalancer: {simple: ROUND_ROBIN}` in a DestinationRule for the model servers, "to be fair". What happens to the stuck questions?
3. Your model servers sit at 30% CPU, but users complain about slow answers. Which metric from this module would you scale on instead, and why does CPU mislead?
4. Why does the second model need its own Deployment, rather than loading both models into one server?

<details>
<summary>Answers</summary>

1. Expect fewer stuck questions, although this module did not test four replicas. With four replicas and one busy, both random picks choose that pod only 1 time in 16, instead of 1 in 4. Otherwise, `LEAST_REQUEST` chooses a less busy pod. The balancer still cannot tell a long request from a short one.
2. Expect more stuck questions; try it and count them. Round robin sends every other request to the busy replica, even when another replica is free. `LEAST_REQUEST` at least avoids pods that already have requests in progress.
3. Scale on queue length (`llamacpp:requests_deferred`) or wait time. Most model work is matrix maths on a GPU, or on a fixed number of CPU threads in this lab. CPU use can stay flat while requests pile up. The queue directly shows that users are waiting.
4. Each llama.cpp process serves one model, and that model uses the process's memory. Separate Deployments let you scale and update each model independently. Step 4's route depends on having a separate Deployment for each model. Some servers can load several models or adapters into one process, and the Inference Extension can route between them, but that adds complexity the lab does not need.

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

This deletes the `ai` namespace, its models and the ServiceMonitor.
