# Module 5.1: an LLM behind the shop

> New to a term here, like VirtualService or waypoint? The [glossary](../glossary.md) explains every Istio resource and term in this course.

**Before this module:** the lab from the [quick start](../../README.md#quick-start). Steps 1 to 3 need no Istio knowledge. The optional mesh part at the end builds on the Istio track, modules 3.3, 3.5 and 3.11.

**You need:** the lab running (`./lab.sh start` starts or repairs it), Ollama with `qwen2.5:3b`, and the assistant image `k8s-lab/assistant:1.2.0`. [What you need](#what-you-need) below has the details. Step 3 uses Jaeger, so keep `./lab.sh ui` running in a spare terminal.

AI services are becoming common in Kubernetes, but many of them follow the same simple pattern:

1. A normal service gathers some data.
2. It sends the data to a language model, together with a question.
3. It returns the model's answer.

This module adds an **assistant** to the shop. It answers questions about orders by sending order data and your question to a model running in Ollama on your machine. You will ask questions, count the tokens in each answer, and follow one model call through a trace. In the optional last part, you will use the mesh to control who can call the model and how long a call may take. Platform teams use the same controls in production.

Time: about 50 minutes. This is the first of three AI modules. While the model answers, it uses about 2.4 GB of extra memory on your Mac.

## What you need

- [Ollama](https://ollama.com) running on your machine with `qwen2.5:3b`. Install the model with `ollama pull qwen2.5:3b` (1.9 GB on disk). The module's numbers come from this model.
- Enough memory. The lab uses about 5 GB, and `qwen2.5:3b` adds about 2.4 GB while it answers, so the whole test run peaked at 16.5 GB on a 24 GB Mac. A 14-billion-parameter model gives better answers but needs about 9 GB, which doesn't fit next to the lab on 24 GB. Ollama unloads a model after 5 idle minutes and gives the memory back.
- The assistant image `k8s-lab/assistant:1.2.0`, which `./lab.sh up` builds and loads into the cluster. If your lab is older than 21 November 2026, run `./lab.sh up` once before this module, because otherwise the assistant pod stops at `ImagePullBackOff`. Check with `docker exec k3d-k8s-lab-server-0 crictl images | grep assistant`.
- Another Ollama model, or Claude through the Anthropic API, also works. [Choosing the model for the AI modules](../../docs/ai-models.md) shows how to switch.
- macOS with OrbStack or Docker Desktop, which both let containers reach your machine under the name `host.docker.internal`.

### On Linux (Ubuntu 24.04)

On Linux, plain Docker Engine does not resolve `host.docker.internal`. Ollama also listens only on `127.0.0.1` by default, so pods cannot reach it. Fix both parts: make Ollama listen on every interface, then add its name to the cluster's DNS. [Ollama on Linux](../../README.md#ollama-on-linux) gives the commands and a check.

## Concept: what the assistant does

![One question to the assistant: orders from the backend, then an answer from Ollama, both checked by the waypoint](../../docs/diagrams/chapters/5.1-assistant-flow.svg)

Follow one question from your terminal to the model and back:

1. You send a question with `curl` to `POST /api/ask` on the ingress gateway.
2. The gateway routes the request to the assistant.
3. The assistant asks the backend for 10 recent orders, through the waypoint. This takes about 5 ms.
4. The assistant sends the orders and your question to Ollama on your Mac, again through the waypoint.
5. Ollama returns the answer and the token counts after about 1 to 10 seconds.
6. The assistant returns the answer, the tokens, the seconds and a `trace_id` to you.

The model has no built-in knowledge of your shop's current orders. The assistant therefore fetches the orders and puts them in the **prompt**, the text sent to the model with your question. The model can then answer from the supplied data instead of relying on what it learned during training. This pattern is called **retrieval-augmented generation (RAG)**.

## Concept: why LLM traffic is different

Compare a model call with a normal shop API call:

| | A normal API call | A model call |
|---|---|---|
| Duration | milliseconds | seconds, sometimes minutes |
| Cost | close to nothing | real money, counted in tokens |
| Retry if it fails? | usually harmless | doubles the cost and the wait |
| What to measure | requests, errors, latency | the same, plus tokens in and out |
| What leaks if someone reads it | an order list | whatever went into the prompt |

Models read and write **tokens**: small pieces of text, often about four English characters each. Hosted models charge separately for input and output tokens. A local GPU also spends time processing them. That is why a model dashboard should show token counts alongside response time.

## Concept: how a model writes an answer

Each model call can have three phases. They explain the different timings you will see:

| Phase | What happens | What drives its time |
|---|---|---|
| Load | Ollama reads the model file from disk into memory | Only on the first call, or after 5 idle minutes. It's the gap between 1.34 and 0.34 seconds in step 2 |
| Prefill | The model reads the whole prompt in one pass | The number of input tokens, but each one is cheap |
| Decode | The model writes the answer one token at a time. Every new token needs a full pass through the model | The number of output tokens, times the time per token |

The answer length mostly determines how long the user waits. At about 66 tokens per second, writing 20 tokens takes about 0.3 seconds, most of the 0.34 seconds measured in step 2. The assistant limits answer length with `max_tokens`. If a timeout cuts off decoding, the work spent on tokens so far is lost.

Input tokens affect the cost. The model does not remember earlier calls, so the assistant sends the order data and question again each time. The same input is counted again when a question is repeated.

## The bigger picture: AI gateways

As more apps began calling models, teams needed a control point between the apps and models. An **AI gateway** fills that role, much like a toll booth on the road to a model. Products such as agentgateway, kgateway and Envoy AI Gateway add features that a classic proxy may not provide:

- rate limits counted in tokens instead of requests
- switching between model providers
- caching repeated prompts
- filtering what goes into a prompt and what comes out

Their basic job is still familiar. In this module, plain Istio will:

- They put the model behind a proxy.
- They give each caller an identity.
- They decide who may call which endpoint.
- They record every call.

Newer Istio releases add AI-specific features, including model-aware load balancing through the Gateway API Inference Extension (module 5.2) and agentgateway as a waypoint. The lab uses Istio 1.24, from before those features, but the basic controls still apply.

Model servers also create a security risk. Ollama has **no authentication**, so anyone who can reach its port can chat with it, download models or delete them. From inside a cluster, that can mean any pod. This module adds a rule to limit who may reach it.

## Why this way

**Why run Ollama on your Mac instead of in the cluster?** Your Mac's GPU runs `qwen2.5:3b` at about 66 tokens per second, and can run a 14B model if you have enough memory. The lab's Kubernetes node is a Linux VM with no access to that GPU, so only tiny models run at a useful speed there. Module 5.2 tries one in the cluster to show the difference. In production, teams often call a hosted model API from OpenAI, Anthropic or Google. The mesh sends those outside calls through **egress**, its path for outbound traffic.

**Why does the assistant need its own AuthorizationPolicy for the backend?** The policy from module 3.3 allows only `sa/frontend`. The assistant uses a different identity, `sa/assistant`, so the backend rejects its request until you add a rule. This is **deny by default**: a new AI feature does not gain access to order data just because it was added.

**Why put Ollama behind a ServiceEntry?** Without one, the mesh sees only an IP address. A **ServiceEntry** gives the outside address a name, like saving a phone number in your contacts. Then metrics, logs and traces can name the model, and the waypoint can apply rules to its calls. Module 3.11 explains this pattern.

**Why not retry model calls?** A retry starts the whole generation again. The user waits longer, and the model processes the tokens again. If a call fails, return the error so the user can decide what to do.

**Why does the timeout matter?** A stuck model call keeps a GPU busy. A timeout that is too long wastes GPU time; one that is too short discards work before the model finishes. Step 6 shows what happens when the timeout fires.

## Do it

### 1. Deploy the assistant

The assistant runs beside the shop and reads orders from the backend. A mesh rule lets the backend answer only approved callers. The second file adds the assistant to that list, and allows only `GET /api/orders`. In the optional section, you remove that rule and see the request fail.

**Command**

```bash
kubectl apply -f platform-engineering/manifests/5.1-assistant.yaml -f platform-engineering/manifests/5.1-allow-assistant.yaml
```

**Result**

```text
serviceaccount/assistant created
deployment.apps/assistant created
service/assistant created
httproute.gateway.networking.k8s.io/assistant created
authorizationpolicy.security.istio.io/backend-allow-assistant created
```

**Command**

```bash
kubectl -n shop set env deploy/assistant OLLAMA_MODEL=qwen2.5:3b
```

**Result**

```text
No output.
```

**Command**

```bash
kubectl -n shop rollout status deploy/assistant
```

**Result**

```text
deployment "assistant" successfully rolled out
```

**Command**

```bash
curl -s http://localhost:8080/api/model; echo
```

**Result**

```text
{"model":"qwen2.5:3b","ollama":"http://host.docker.internal:11434","max_tokens":120}
```

**What you should see.** The JSON reports the model, Ollama's URL and the `max_tokens` limit of 120. If your Mac has more memory, you can set another model listed by `ollama list`. If you see `no healthy upstream` just after rollout, wait a few seconds. The gateway may not have learned the new pod's address yet.

### 2. Ask a question

**Command**

```bash
ask() { curl -s -m 180 -X POST http://localhost:8080/api/ask -H 'Content-Type: application/json' -d "{\"question\":\"$1\"}"; echo; }
```

**Result**

```text
No output.
```

**Command**

```bash
ask "How many orders are there, and what was ordered?"
```

**Result**

```text
{"answer":"There are 5 orders. The items ordered are verify, find-me, book, life, and book.","model":"qwen2.5:3b","input_tokens":390,"output_tokens":23,"model_seconds":0.46,"orders_seen":5,"trace_id":"9511b1c3b479aff17a13a4c8b5c1a670"}
```

**What you should see.** The answer includes `input_tokens`, `output_tokens` and `model_seconds`. Across test runs, calls used 197 to 390 input tokens and 20 to 25 output tokens. Input grew as more orders collected in Redis. A first call took 1.34 to 2.54 seconds because Ollama loaded the model into memory. With the model already loaded, the same question took 0.34 to 0.46 seconds.

Check the answer against the data. When asked which item people ordered most, the model said "book", then claimed "There is no item named verify in the order data" even though an order was for `verify`. Small models sometimes contradict the context they were given. Module 5.4 looks more closely at this problem.

### 3. Read the model call in a trace

Each answer's `trace_id` points to the full trace. Open Jaeger at http://localhost:16686, paste the ID into the search box, and inspect its spans.

**What you should see.** Spans like these from the test run:

| Span | Time |
|---|---|
| ingress gateway to assistant | 247 ms |
| assistant: `GET` the orders, through the waypoint, the mesh proxy in front of the backend, to the backend and Redis | 5 ms |
| assistant: `chat qwen2.5:3b` | 233 ms |
| waypoint: `host.docker.internal:11434` | 230 ms |

Open the `chat ...` span to see tags that follow OpenTelemetry's conventions for generative AI: `gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens`. The model uses almost all of the request time; the other shop services use very little.

Prometheus records the token counts too. In Grafana, open Explore, choose Prometheus and run this query:

```text
sum by (type) (assistant_llm_tokens_total)
```

**What you should see.** The query shows many more input tokens than output tokens: 1,152 versus 55 in the test run. Each prompt includes order data, while the answers are short.

## Optional: the mesh around the model

Steps 1 to 3 used the mesh without looking inside it. Here you will inspect the identity rule that lets the assistant reach the backend, give the model a name in the mesh, restrict who can call it, and set a timeout. These are the same controls platform teams use in production. For more detail, see [module 3.3](../3-istio/03-authorization.md) on AuthorizationPolicy, [module 3.5](../3-istio/05-resilience.md) on timeouts and [module 3.11](../3-istio/11-egress.md) on ServiceEntry.

### 4. Meet the 403

Remove the assistant from the backend's allow list, then ask again:

**Command**

```bash
kubectl delete -f platform-engineering/manifests/5.1-allow-assistant.yaml
```

**Result**

```text
authorizationpolicy.security.istio.io "backend-allow-assistant" deleted
```

**Command**

```bash
ask "How many orders are there?"
```

**Result**

```text
{"error":"backend call failed: Client error '403 Forbidden' for url 'http://backend.shop.svc.cluster.local:8000/api/orders?limit=10'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403","trace_id":"b040ff903391cb8940f41ade522f3250"}
```

**Command**

```bash
kubectl apply -f platform-engineering/manifests/5.1-allow-assistant.yaml
```

**Result**

```text
authorizationpolicy.security.istio.io/backend-allow-assistant created
```

**What you should see.** A few seconds after deleting the rule, the assistant returns `backend call failed: Client error '403 Forbidden'`. The backend's waypoint checks the caller identity, `sa/assistant`, against its policy. The baseline allows only the frontend, so the assistant's request is refused. Apply the file again to allow it.

### 5. See what the mesh knows about the model

**Command**

```bash
kubectl -n istio-system logs ds/ztunnel --since=5m | grep 'src.workload="assistant' | grep 11434 | tail -1
```

**Result**

```text
2026-11-14T23:34:47.698315Z	info	access	connection complete	src.addr=10.42.0.67:37346 src.workload="assistant-788d9f78bb-nfx4c" src.namespace="shop" dst.addr=0.250.250.254:11434 direction="outbound" bytes_sent=1364 bytes_recv=497 duration="453ms"
```

**What you should see.** The log has `dst.addr=` followed by an IP and port 11434, such as `0.250.250.254:11434`, but it has no service name. The mesh can see where the call went, but not which service it was meant for. Register Ollama so the mesh can identify it:

**Command**

```bash
kubectl apply -f platform-engineering/manifests/5.1-ollama-serviceentry.yaml
```

**Result**

```text
serviceentry.networking.istio.io/ollama created
```

**Command**

```bash
kubectl -n shop rollout restart deploy/assistant && kubectl -n shop rollout status deploy/assistant
```

**Result**

```text
deployment.apps/assistant restarted
Waiting for deployment "assistant" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "assistant" rollout to finish: 1 old replicas are pending termination...
deployment "assistant" successfully rolled out
```

**Command**

```bash
ask "Which item was ordered most?"
```

**Result**

```text
{"answer":"The item \"book\" was ordered most, with a total of 2 orders.","model":"qwen2.5:3b","input_tokens":385,"output_tokens":18,"model_seconds":0.4,"orders_seen":5,"trace_id":"12633631edb0833d9a29765d62441c8f"}
```

**Command**

```bash
kubectl -n istio-system logs ds/ztunnel --since=1m | grep 'src.workload="assistant' | grep host.docker | tail -1
```

**Result**

```text
2026-11-14T23:35:14.951831Z	info	access	connection complete	src.addr=10.42.0.68:47994 src.workload="assistant-55f74d448-tbt4x" src.namespace="shop" src.identity="spiffe://cluster.local/ns/shop/sa/assistant" dst.addr=10.42.0.211:15008 dst.hbone_addr=240.240.0.11:11434 dst.service="host.docker.internal" dst.workload="waypoint-b9b76876f-f7cpq" dst.namespace="shop" dst.identity="spiffe://cluster.local/ns/shop/sa/waypoint" direction="outbound" bytes_sent=1344 bytes_recv=594 duration="396ms"
```

**What you should see.** The log now includes `dst.service="host.docker.internal"` and `dst.workload="waypoint-..."`. This shows that the model call passes through the waypoint and has a service name. Restarting the assistant gives it a fresh pod, which resolves the name to the ServiceEntry's virtual IP, as module 3.11 describes.

### 6. Protect Ollama's admin API

Ollama listens for more than chat requests:

- `/api/tags` lists your models.
- `/api/pull` downloads new ones.
- `/api/delete` removes them.

Ollama also has endpoints to list, download and delete models. The policy below allows only the assistant to make chat and read-only calls:

**Command**

```bash
kubectl apply -f platform-engineering/manifests/5.1-ollama-policy.yaml -f platform-engineering/manifests/3.3-course-client.yaml
```

**Result**

```text
authorizationpolicy.security.istio.io/ollama-chat-only created
serviceaccount/course-client unchanged
deployment.apps/course-client unchanged
```

**Command**

```bash
kubectl -n shop rollout status deploy/course-client
```

**Result**

```text
deployment "course-client" successfully rolled out
```

**Command**

```bash
kubectl -n shop exec deploy/course-client -- curl -s -o /dev/null -w "list models -> %{http_code}\n" http://host.docker.internal:11434/api/tags
```

**Result**

```text
list models -> 403
```

**Command**

```bash
kubectl -n shop exec deploy/course-client -- curl -s -o /dev/null -w "delete a model -> %{http_code}\n" \
  -X DELETE -d '{"model":"lab-model-that-does-not-exist"}' http://host.docker.internal:11434/api/delete
```

**Result**

```text
delete a model -> 403
```

**Command**

```bash
ask "How many orders are there?"
```

**Result**

```text
{"answer":"There are 5 orders in the recent order data.","model":"qwen2.5:3b","input_tokens":385,"output_tokens":12,"model_seconds":0.32,"orders_seen":5,"trace_id":"d3de7ec7c54d74050c01f5e0cec20d3b"}
```

**What you should see.** Both calls from the course client return `403`, while the assistant still gets an answer. The delete request names a model that does not exist, so it would not remove anything even without the policy. Never test the delete request with a real model name.

### 7. Watch a timeout cut a model call off

**Command**

```bash
kubectl apply -f platform-engineering/manifests/5.1-llm-timeout.yaml
```

**Result**

```text
httproute.gateway.networking.k8s.io/ollama-timeout created
```

**Command**

```bash
ask "How many orders are there?"
```

**Result**

```text
{"error":"model call failed: Server error '504 Gateway Timeout' for url 'http://host.docker.internal:11434/api/chat'\nFor more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/504","trace_id":"fe8bffb976aeeda0e3b415676daa8d5e"}
```

**What you should see.** After about a tenth of a second, the call returns `model call failed: Server error '504 Gateway Timeout'`. The route allows 100 ms, but even a two-word answer took more than 200 ms in step 3. The waypoint therefore closes the request before the model finishes. If you use Homebrew's Ollama on a Mac, inspect its log:

**Command**

```bash
tail -n 5 /opt/homebrew/var/log/ollama.log
```

**Result**

```text
slot print_timing: id  0 | task 102 |       total time =     191.48 ms /    23 tokens
slot print_timing: id  0 | task 102 |    graphs reused =         98
slot      release: id  0 | task 102 | stop processing: n_tokens = 396, truncated = 0
srv  update_slots: all slots are idle
[GIN] 2026/11/14 - 23:35:24 | 200 |  318.795042ms |       127.0.0.1 | POST     "/api/chat"
```

In one test with a 3-second timeout, the log showed status `500` after 3 seconds, then `srv stop: cancel task`. Ollama stopped generating when the waypoint closed the connection. Other model servers may keep generating after the client leaves, wasting GPU time. In the run above, the answer needed only about 0.3 seconds. Ollama finished and logged `200`, even though the waypoint had already timed out at 100 ms.

## Investigate

1. A teammate suggests `retries: {attempts: 3}` for model calls "because models sometimes fail". What does that cost, in time and in tokens, when the model is slow rather than broken?
2. Step 3 showed far more input tokens than output tokens. Name two ways to cut the input side.
3. Without the policy from step 6, what does Ollama let a compromised pod anywhere in the `shop` namespace do?
4. Your company switches from Ollama to a hosted model API that charges per token. Which parts of this module stay exactly the same, and which change?

<details>
<summary>Answers</summary>

1. Every retry starts the generation from the beginning. A slow model can hit the same timeout on each try, so three retries can make the user wait up to four times longer and repeat the token cost. Retries can help with fast failures, such as a refused connection, but they do not fix a slow generation.
2. There are three ways:
   - Send less data. Fetch fewer orders (`limit` in the backend call), or only the fields the question needs.
   - Choose relevant data. Search for orders that match the question first. A full RAG system can do this with a vector database, which finds text by meaning.
   - Cache repeated answers. A cache can return a saved answer without calling the model again.
3. Ollama checks nothing, so the pod gets four powers:
   - It lists your models.
   - It chats with them as much as it likes, on your GPU.
   - It downloads huge new models until your disk fills up.
   - It deletes the models you have.

   The waypoint rule is the only barrier. That is why it names approved identities and endpoints instead of allowing an entire namespace.
4. The identity, the policies, the ServiceEntry pattern, the traces and the token metrics all stay, while three things change:
   - The ServiceEntry gets a public host name and port 443, with TLS origination as in module 3.11.
   - An API key enters the picture, and it belongs in a Secret, not in the image.
   - Timeouts and token counts start to matter for the bill, not just for the GPU.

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

This removes the assistant, its route and policies, the ServiceEntry and the timeout. Ollama continues to run on your machine.
