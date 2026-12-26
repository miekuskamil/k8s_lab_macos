# Module 5.4: RAG on Kubernetes

> New to a term here, like embedding or vector database? The [glossary](../glossary.md) explains every term in this course.

**Before this module:** [module 5.1](01-llm-in-the-shop.md) helps, because it introduced RAG with a handful of orders. No Istio needed.

**You need:** the lab running (`./lab.sh start` starts or repairs it), `helm`, Ollama with `nomic-embed-text` and `qwen2.5:3b`, and internet access for the Qdrant chart. [What you need](#what-you-need) below has the details.

Many company AI systems answer from *company documents* rather than from general knowledge. These documents might be runbooks, policies, tickets or wikis. A plain chat model has not seen them, so the system first finds useful passages, then gives those passages to the model:

1. The system finds the passages that match the question.
2. The system gives those passages to the model as the only thing it may answer from.

This pattern is called **retrieval-augmented generation (RAG)**. In this module, you will build a RAG service on Kubernetes using the course files as its documents. You will install a vector database, build and deploy the service, load the course text, and test where RAG can fail.

Time: about 45 minutes. The module adds about 200 MB to the cluster. The two models in Ollama on your Mac take 2.2 GB on disk, and the chat model takes about 2 GB of memory while it answers.

## What you need

- Another Ollama model, or Claude through the Anthropic API, also works. [Choosing the model for the AI modules](../../docs/ai-models.md) shows how to switch.
- Ollama on your Mac with two models:

  ```bash
  ollama pull nomic-embed-text     # 274 MB: turns text into vectors
  ollama pull qwen2.5:3b           # 1.9 GB: writes the answers
  ```

  The module uses a 3-billion-parameter chat model because it fits alongside the lab on a 24 GB Mac. Bigger models can answer better, but step 6 shows why model size is not the only factor.

### On Linux (Ubuntu 24.04)

Pods reach Ollama under the name `host.docker.internal`, which plain Docker Engine on Linux doesn't answer. If you already did the Ollama setup for module 5.1 in [Ollama on Linux](../../README.md#ollama-on-linux), you need nothing more, and otherwise do those two steps first.

## Concept: two phases

A RAG system has two phases. **Ingest** prepares documents when they change:

1. The service splits the course files at their headings, into chunks.
2. The embedding model turns each chunk into 768 numbers.
3. Qdrant stores each list of numbers together with its text.

**Ask** runs for each question:

1. The embedding model turns the question into 768 numbers too.
2. Qdrant finds the 4 nearest chunks.
3. The chat model answers only from those chunks.
4. The service returns the answer with its sources.

![RAG ingest and ask flows, joined by Qdrant](../../docs/diagrams/chapters/5.4-ingest-and-ask.svg)

An **embedding** is a list of numbers that represents a piece of text. Here, each embedding has 768 numbers; that list is called a **vector**. Think of each vector as a place on a map of meaning. Texts about similar things sit near each other. For example, "Roll back a bad release" and "git revert brings the app back" share few words, but their vectors can still be close.

A **vector database** stores vectors and quickly finds those closest to a new one. Qdrant, used in this module, measures closeness with **cosine similarity**. A score of 1 means the vectors point in the same direction; 0 means they are unrelated.

## Concept: where RAG goes wrong

An answer can go wrong at four points in the RAG flow. Each failure needs a different fix:

| Failure | What happens | Fix |
|---|---|---|
| Retrieval miss | The passage with the answer isn't among the top results, so the model never sees it | better chunking, more results (`TOP_K`), better embedding model, a reranker |
| Model ignores the context | The model answers from what it learned in training, or makes something up | strict prompt, `temperature: 0`, a better model, checking citations |
| Nothing relevant exists | The question is off-topic, and the model answers anyway | refuse below a similarity threshold, a prompt that allows "I don't know" |
| Stale index | The documents changed, but the vectors didn't | re-ingest on every change, ideally from CI |

## The bigger picture: RAG in production

Large AI platforms offer RAG, but many teams build their own systems because their data must stay inside the company. On Kubernetes, the parts are ordinary workloads:

- a vector database, such as Qdrant, Weaviate, Milvus, or Postgres with pgvector, as a StatefulSet with a volume
- an ingestion Job or pipeline, which loads the documents
- a stateless query service, which answers the questions

The model either runs in the cluster (module 5.2) or sits behind an API (module 5.1).

The difficult part is often the content, not the database. Teams must choose how to split documents, keep the index current and check the answers. One common check is an **evaluation set**: questions with known answers that the team runs after every change, much like unit tests.

## Why this way

**Why split at headings?** The service stores and searches each **chunk** as a separate piece of text. A chunk should contain one idea. Course headings marked `##` and `###` already divide the text into ideas, so each step or concept becomes a chunk, up to 1,500 characters. A fixed-size split could cut a sentence or table in half.

**Why does the service use plain HTTP for Qdrant and Ollama?** This keeps each step visible in about 150 lines of `apps/rag/main.py`. Frameworks such as LangChain and LlamaIndex wrap the same calls.

**Why set `temperature: 0`?** The model always chooses its most likely next word, so the same question gets the same answer. In a test run, the same question at the default temperature got a wrong answer once and a right one later. For answers based on documents, repeatability is more useful than creativity.

**Why put the documents in a ConfigMap?** It is a simple way to put files into a pod, and step 3 shows that the course fits within the 1 MiB limit. Real systems often load documents from Git, object storage or a wiki API in an ingestion job.

**Why make point ids from a hash of the text?** A Qdrant **point** stores one vector and its text. Its id comes from a hash of the chunk's text. If ingestion sees the same chunk again, it replaces the existing point instead of adding a duplicate, so ingestion can be repeated safely.

## Do it

### 1. Install Qdrant

**Command**

```bash
helm repo add qdrant https://qdrant.github.io/qdrant-helm && helm repo update qdrant
```

**Result**

```text
"qdrant" already exists with the same configuration, skipping
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "qdrant" chart repository
Update Complete. ⎈Happy Helming!⎈
```

**Command**

```bash
cat platform-engineering/manifests/5.4-qdrant-values.yaml
```

**Result**

```text
# Qdrant, a vector database, as one replica with a 1 GiB volume from k3s' local-path storage.
replicaCount: 1
persistence:
  size: 1Gi
resources:
  requests: {cpu: 20m, memory: 64Mi}
  limits: {memory: 512Mi}
```

**Command**

```bash
helm install qdrant qdrant/qdrant --version 1.20.0 -n course-rag --create-namespace \
  -f platform-engineering/manifests/5.4-qdrant-values.yaml --wait
```

**Result**

```text
NAME: qdrant
LAST DEPLOYED: Sat Nov 21 05:38:57 2026
NAMESPACE: course-rag
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
NOTES:
Qdrant v1.20.0 has been deployed successfully.
...
```

**Command**

```bash
kubectl -n course-rag get pods,pvc
```

**Result**

```text
NAME           READY   STATUS    RESTARTS   AGE
pod/qdrant-0   1/1     Running   0          14s

NAME                                            STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/qdrant-storage-qdrant-0   Bound    pvc-bc1e1f87-dbd2-499c-9842-f03794bbf051   1Gi        RWO            local-path     <unset>                 14s
```

**What you should see.** The install took 15 seconds in the test run. Qdrant runs in the StatefulSet pod `qdrant-0` and uses a `Bound` 1 GiB volume from k3s' `local-path` storage. The volume keeps the vectors when the pod restarts.

### 2. Build the service and give it to the cluster

**Command**

```bash
less apps/rag/main.py
```

**Result**

```text
"""Course RAG: answers questions about this course from its own Markdown files.

Ingest: split every .md file in DOCS_DIR into chunks at its headings, turn each chunk
into a vector with an Ollama embedding model, and store vectors plus text in Qdrant.
Ask: embed the question, fetch the closest chunks from Qdrant, and give them to a chat
model as the only context it may answer from.

Talks to Qdrant and Ollama over plain HTTP, so every step is visible in the code.
"""

import hashlib
import os
import re
import time
from pathlib import Path
...
```

**Command**

```bash
docker build -t k8s-lab/rag:1.3.0 apps/rag
```

**Result**

```text
...
#13 exporting config sha256:f9d5918a19794c5aa9ec03600b1fb5280597b876bdec04524bf6bf270250111a done
#13 exporting attestation manifest sha256:3473c69361eaa825e6915fe725bf1001cfa2b005d6eee2fa21bd908bd9ade287 0.0s done
#13 exporting manifest list sha256:e7f8a170f3cc4ed1ab5dfa42b1dd911dabf7d8f525ca80b1491d8b9a37a09c55 0.0s done
#13 naming to docker.io/k8s-lab/rag:1.3.0 done
#13 unpacking to docker.io/k8s-lab/rag:1.3.0 0.0s done
#13 DONE 0.1s
```

**Command**

```bash
k3d image import k8s-lab/rag:1.3.0 -c k8s-lab
```

**Result**

```text
INFO[0000] Importing image(s) into cluster 'k8s-lab'
INFO[0000] Starting new tools node...
INFO[0000] Starting node 'k3d-k8s-lab-tools'
INFO[0000] Saving 1 image(s) from runtime...
INFO[0001] Importing images into nodes...
INFO[0001] Importing images from tarball '/k3d/images/k3d-k8s-lab-images-20261115110105.tar' into node 'k3d-k8s-lab-server-0'...
INFO[0002] Removing the tarball(s) from image volume...
INFO[0003] Removing k3d-tools node...
INFO[0003] Successfully imported image(s)
INFO[0003] Successfully imported 1 image(s) into 1 cluster(s)
```

`less` opens the file in a pager. Use the arrow keys to scroll and press `q` to quit. The transcript shows the first lines of the file and the last lines of the build output.

**What you should see.** Docker builds a 310 MB image in about 10 seconds. k3d then prints `Successfully imported 1 image(s)`. The lab has no registry, so `k3d image import` copies the image directly to the node, as it does for the shop's images. In `main.py`, read the functions `chunks_of`, `embed` and `search`, followed by the `/ingest`, `/search` and `/ask` endpoints.

### 3. Give it the documents, and start it

**Command**

```bash
kubectl -n course-rag create configmap course-docs \
    $(printf -- '--from-file=%s ' README.md platform-engineering/{glossary,start-here}.md platform-engineering/1-applications/01-*.md platform-engineering/[235]-*/[0-9][0-9]-*.md)
```

**Result**

```text
configmap/course-docs created
```

**Command**

```bash
cat platform-engineering/manifests/5.4-rag-app.yaml
```

**Result**

```text
# Module 5.4: the RAG service. It reads the course's Markdown from the course-docs
# ConfigMap (created in step 3), stores vectors in Qdrant, and calls Ollama on your Mac
# for embeddings and answers.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rag
  namespace: course-rag
spec:
  replicas: 1
  selector:
    matchLabels: {app: rag}
  template:
    metadata:
      labels: {app: rag}
    spec:
      containers:
        - name: rag
          image: k8s-lab/rag:1.3.0
          imagePullPolicy: IfNotPresent
          ports: [{name: http, containerPort: 8000}]
          env:
            - {name: OLLAMA_URL, value: "http://host.docker.internal:11434"}
            - {name: QDRANT_URL, value: "http://qdrant.course-rag.svc.cluster.local:6333"}
            - {name: EMBED_MODEL, value: nomic-embed-text}
            - {name: CHAT_MODEL, value: "qwen2.5:3b"}
            - {name: DOCS_DIR, value: /docs}
            - {name: EXCLUDE_FILES, value: 04-rag-on-kubernetes.md}
          # Your AI settings from lab.env, once ./lab.sh ai has stored them.
          envFrom:
            - configMapRef: {name: llm-settings, optional: true}
            - secretRef: {name: llm-api-key, optional: true}
          volumeMounts:
            - {name: docs, mountPath: /docs, readOnly: true}
          readinessProbe:
            httpGet: {path: /healthz, port: http}
          resources:
            requests: {cpu: 20m, memory: 64Mi}
            limits: {memory: 256Mi}
      volumes:
        - name: docs
          configMap:
            name: course-docs
---
apiVersion: v1
kind: Service
metadata:
  name: rag
  namespace: course-rag
spec:
  selector: {app: rag}
  ports: [{name: http, port: 8000}]
```

**Command**

```bash
kubectl apply -f platform-engineering/manifests/5.4-rag-app.yaml
```

**Result**

```text
deployment.apps/rag created
service/rag created
```

**Command**

```bash
kubectl -n course-rag rollout status deploy/rag
```

**Result**

```text
Waiting for deployment "rag" rollout to finish: 0 of 1 updated replicas are available...
deployment "rag" successfully rolled out
```

**Command**

```bash
kubectl -n course-rag port-forward svc/rag 8090:8000 >/dev/null 2>&1 &
```

**Result**

```text
No output.
```

**What you should see.** Each course track has its own folder under `platform-engineering/`. The `printf` command builds a `--from-file` flag for the README, glossary, Istio picture, module 1.1 and every module in tracks 2, 3 and 5. Kubernetes stores each file as a ConfigMap key. The ConfigMap contains 38 files and about 960 KiB. Its limit is 1 MiB, leaving about 70 KiB free. The practice-cluster modules in tracks 1 and 4 have long transcripts and would exceed the limit, so the glob leaves them out. Terminal transcripts use most of the space. The manifest also sets `EXCLUDE_FILES: 04-rag-on-kubernetes.md`, so the app does not ingest this module itself.

This module includes test questions and their answers. If those examples were in the index, a question such as "What is the capital of Denmark?" could find the answer in step 6, and the model would repeat it. The test answer would have leaked into the data, like an exam answer left in a textbook. For the same reason, teams keep evaluation questions out of the index.

The app reaches Ollama on your Mac at `host.docker.internal:11434`, just as the assistant does in module 5.1.

### 4. Ingest the course

**Command**

```bash
curl -s -X POST localhost:8090/ingest; echo
```

**Result**

```text
{"files":36,"chunks":818,"dimensions":768,"embed_model":"nomic-embed-text","embed_prefixes":true,"embed_seconds":13.7,"total_seconds":14.1}
```

**Command**

```bash
kubectl get --raw /api/v1/namespaces/course-rag/services/qdrant:6333/proxy/collections/course | python3 -m json.tool | grep -E "points_count|status"
```

**Result**

```text
        "status": "green",
        "optimizer_status": "ok",
        "points_count": 818,
    "status": "ok",
```

**What you should see.** The response includes `"files":36,"chunks":818,"dimensions":768,"embed_prefixes":true`. The ConfigMap has 37 files, but the app skips this module. Embedding the text took 13 to 14 seconds on the Mac's GPU. Qdrant reports the same number of vectors as `points_count` and shows `"status": "green"`. Counts may change when the course text changes.

### Concept: task prefixes

`nomic-embed-text` was trained with a short label before each text. Stored passages use `search_document: `, while questions use `search_query: `. These labels tell the model whether it is encoding a passage or a search question. This helps a short question and a longer passage that answers it land closer together.

The app adds both labels automatically. That is what `"embed_prefixes":true` means. To measure their effect, the test run ingested the course twice, once with `EMBED_PREFIXES=off`:

| Question | Prefixes off | Prefixes on |
|---|---|---|
| What does ztunnel do? | first hit: module 3.19's "Upgrade ztunnel in place", 0.698 | first hit: module 3.2's "Concept: HBONE, the tunnel between nodes", 0.719 |
| Which Kyverno chart version does module 2.7 install? | first hit: module 2.7's install step, 0.677 | first hit: module 2.7's opening section, 0.731 |
| Synced and Degraded at the same time? | module 2.6's sync concept first, 0.675 | the same section first, 0.679 |
| Capital of Denmark (off-topic) | best score 0.476 | best score 0.535 |

With prefixes, the passage that explains a topic ranks ahead of one that only mentions it. But the prefixes also raise every score, even for off-topic questions. A score threshold chosen without prefixes will therefore be wrong when prefixes are enabled. Check the embedding model's documentation before use; other models may expect different labels.

### Concept: what a vector search does

Think of each embedding as an arrow in a space with 768 directions, rather than the two or three directions we can draw on a page. Texts with similar meanings point in similar directions. A search then works in three steps:

1. The service embeds the question with the same model it used for the document chunks. A different model could place vectors in a different space, where the distances would not be meaningful.
2. Qdrant compares the question vector with the stored vectors using cosine similarity. This measures the angle between them: 1 means the same direction and 0 means a right angle. That is why the collection uses `"distance": "Cosine"`.
3. Qdrant returns the `k` closest chunks, their scores and their text.

With about 800 chunks, Qdrant can compare the question with every chunk quickly. That would be too slow with millions. Qdrant therefore uses an **HNSW** index (Hierarchical Navigable Small World). It links nearby vectors in a graph and follows links toward the question instead of checking every vector. This is like asking for directions in a city where each neighbour points closer to your destination. The search is approximate, so it can sometimes miss a close chunk, but it returns results in milliseconds.

Treat each score as a ranking, not a probability. A score of 0.70 does not mean "70% right"; it means this chunk is closer than chunks with lower scores. Different embedding models produce different scores, so step 6 measures what counts as a good score for this set of questions.

### 5. Look at retrieval on its own

**Command**

```bash
curl -s -G localhost:8090/search --data-urlencode "q=how do I roll back a bad release with ArgoCD" | python3 -m json.tool
```

**Result**

```text
{
    "question": "how do I roll back a bad release with ArgoCD",
    "results": [
        {
            "score": 0.714,
            "file": "06-gitops-with-argocd.md",
            "heading": "Investigate"
        },
        {
            "score": 0.696,
            "file": "06-gitops-with-argocd.md",
            "heading": "6. Ordered deploys: hooks and waves"
        },
        {
            "score": 0.685,
            "file": "06-gitops-with-argocd.md",
            "heading": "5. A bad release, and `git revert`"
        },
        {
            "score": 0.683,
            "file": "README.md",
            "heading": "Git and ArgoCD"
        }
    ]
}
```

**Command**

```bash
curl -s -G localhost:8090/search --data-urlencode "q=Why is my pod stuck in Pending?" --data-urlencode k=10 | python3 -m json.tool
```

**Result**

```text
{
    "question": "Why is my pod stuck in Pending?",
    "results": [
        {
            "score": 0.694,
            "file": "09-k3s-lifecycle.md",
            "heading": "Concept: how a pod gets its network, and how one missing file stops it"
        },
        {
            "score": 0.691,
            "file": "08-nodes-and-cleanup.md",
            "heading": "Concept: PodDisruptionBudgets"
        },
        {
            "score": 0.688,
            "file": "01-prometheus-and-alerting.md",
            "heading": "4. Break it, get paged"
        },
        {
            "score": 0.682,
            "file": "16-life-of-an-outbound-request.md",
            "heading": "1. Start a client in its own ambient namespace"
        },
...
        {
            "score": 0.666,
            "file": "02-grafana-as-code.md",
            "heading": "4. A Grafana-managed alert"
        }
    ]
}
```

**What you should see.** For the rollback question, all four results come from useful places: three from module 2.6 and one from the guide's Git and ArgoCD section. The rollback step, `5. A bad release, and git revert`, ranks third with 0.685, close to module 2.6's Investigate section at 0.714. The question and the rollback step share few words, but the search still finds it because their meanings are similar.

The second question shows a limit. Its best answer is in module 3.15's `4. Make the scheduler say no`, which keeps two pods Pending and explains the scheduler's reasons. That section is not in the top 10. With `k=30`, it ranks **19th** with a score of 0.654. Higher results mention pods and problems, including a network failure in module 2.9, PodDisruptionBudgets in module 2.8 and an alert in module 2.1. With the default of 4 results, the model never receives the right section. This is a **retrieval miss**.

### Concept: what the chat model actually receives

The chat model does not contact Qdrant. The service gathers the search results into a prompt with two messages, then sends it to Ollama's `/api/chat`:

- The system message sets the rules: the model must use only the numbered context, cite sources as [1], [2], and say when it doesn't know.
- The user message holds the numbered chunks, each with its file and heading, and then the question.

![The system message and user message that the chat model receives](../../docs/diagrams/chapters/5.4-prompt.svg)

The model gets document information only through this prompt. If the search missed the right chunk, changing the prompt or using a larger model cannot restore it.

The chunks also make up most of the model's input. Models count input in tokens, or pieces of words. Each extra result in `TOP_K` adds its full text and tokens to every question. Step 7 measures the cost.

### 6. Ask

**Command**

```bash
ask() { curl -s -X POST localhost:8090/ask -H 'content-type: application/json' -d "{\"question\":\"$1\"}" | python3 -m json.tool; }
```

**Result**

```text
No output.
```

**Command**

```bash
ask "Why is my pod stuck in Pending?"
```

**Result**

```text
{
    "answer": "A pod is stuck in the Pending state if there is a missing file or configuration that is required for its initialization. This can happen if the configuration file for the pod is not present or if the file is corrupted. In the context provided, it is mentioned that a missing plugin can cause a pod to be stuck in the Pending state.",
    "sources": [
        {
            "n": 1,
            "score": 0.694,
            "file": "09-k3s-lifecycle.md",
            "heading": "Concept: how a pod gets its network, and how one missing file stops it"
        },
        {
            "n": 2,
            "score": 0.691,
            "file": "08-nodes-and-cleanup.md",
            "heading": "Concept: PodDisruptionBudgets"
        },
...
    "chat_model": "qwen2.5:3b",
    "input_tokens": 837,
    "output_tokens": 68,
    "retrieve_seconds": 0.06,
    "total_seconds": 3.4
}
```

**Command**

```bash
ask "Which Kyverno chart version does module 2.7 install?"
```

**Result**

```text
{
    "answer": "Module 2.7 installs the Kyverno chart version 3.8.2. This is indicated in the command `helm install kyverno kyverno/kyverno --version 3.8.2`.",
    "sources": [
        {
            "n": 1,
            "score": 0.731,
            "file": "07-kyverno-policy-as-code.md",
            "heading": "Module 2.7: Kyverno, policy as code"
        },
        {
            "n": 2,
            "score": 0.717,
            "file": "07-kyverno-policy-as-code.md",
            "heading": "1. Install Kyverno"
        },
...
    "chat_model": "qwen2.5:3b",
    "input_tokens": 1857,
    "output_tokens": 47,
    "retrieve_seconds": 0.03,
    "total_seconds": 2.2
}
```

**Command**

```bash
ask "What is the capital of Denmark?"
```

**Result**

```text
{
    "answer": "I don't know.",
    "sources": [
        {
            "n": 1,
            "score": 0.535,
            "file": "01-llm-in-the-shop.md",
            "heading": "On Linux (Ubuntu 24.04)"
        },
        {
            "n": 2,
            "score": 0.532,
            "file": "16-life-of-an-outbound-request.md",
            "heading": "2. DNS: how the pod finds example.com"
        },
...
    "chat_model": "qwen2.5:3b",
    "input_tokens": 1071,
    "output_tokens": 6,
    "retrieve_seconds": 0.03,
    "total_seconds": 0.8
}
```

**What you should see.** The test run produced these answers:

| Question | Answer | Notes |
|---|---|---|
| Pod stuck in Pending | "a missing plugin can cause a pod to be stuck in the Pending state" | wrong for this question, and confident. A missing CNI plugin is a rare node failure, while the usual cause, a scheduler that finds no node, never reached the model, which had only the four related passages from step 5 |
| Kyverno chart version | "3.8.2" | right, from module 2.7 |
| Capital of Denmark | "I don't know." | right. The best match scored 0.535, against about 0.68 to 0.73 for course questions |

Answers took 0.8 to 3.4 seconds. Almost all that time was spent in the chat model; retrieval took 0.03 to 0.06 seconds. The first question used 837 input tokens, mostly for the four chunks. In earlier runs, the index held less course text and the same question retrieved a PodDisruptionBudget instead. That answer was also wrong and confident.

Check the first answer's sources. Retrieval found text *related* to pods and failures. The model followed its instructions: it used only the supplied text and cited it. But that text was not the right context, so the answer was plausible and wrong. This is a common RAG failure, and a better prompt cannot fix missing evidence.

### 7. Trade tokens for recall

Changing the setting starts a new pod. The port-forward from step 3 still uses port 8090 for the old pod, so the third command stops it before starting a new one.

**Command**

```bash
kubectl -n course-rag set env deploy/rag TOP_K=8
```

**Result**

```text
deployment.apps/rag env updated
```

**Command**

```bash
kubectl -n course-rag rollout status deploy/rag
```

**Result**

```text
deployment "rag" successfully rolled out
```

**Command**

```bash
kill %1 2>/dev/null; kubectl -n course-rag port-forward svc/rag 8090:8000 >/dev/null 2>&1 &
```

**Result**

```text
No output.
```

**Command**

```bash
ask "Why is my pod stuck in Pending?"
```

**Result**

```text
{
    "answer": "A pod is stuck in the Pending status if the node on which it is scheduled cannot be assigned a pod IP address. This can happen due to several reasons such as the node not being ready, missing CNI (Container Networking Interface) plugins, or the node not having enough available IP addresses. In the context provided, it is mentioned that in k3d, a k3s restart restarts the whole node container, so every pod on that node needs a new sandbox at once. This can cause pods to remain in the Pending state until the node is ready again.",
    "sources": [
        {
            "n": 1,
            "score": 0.694,
            "file": "09-k3s-lifecycle.md",
            "heading": "Concept: how a pod gets its network, and how one missing file stops it"
        },
...
        {
            "n": 8,
            "score": 0.672,
            "file": "13-outlier-detection-and-retries.md",
            "heading": "Investigate"
        }
    ],
    "chat_model": "qwen2.5:3b",
    "input_tokens": 2136,
    "output_tokens": 116,
    "retrieve_seconds": 0.06,
    "total_seconds": 3.2
}
```

**What you should see.** The eight results are the first eight from step 5, so `4. Make the scheduler say no`, ranked 19th, is still missing. The answer is longer and lists more causes, but all relate to networks and nodes because that is all the model received. For the same question, input grows from 837 to 2,136 tokens, more than double, without improving the answer. In an earlier run with less course text, the scheduler section ranked 8th and this setting fixed the answer. This shows that a fixed `TOP_K` depends on which documents are in the index.

More results reduce misses only when the right section ranks just below the limit. They always increase input tokens: hosted models charge for them, and local models spend time processing them. Restore the default with `kubectl -n course-rag set env deploy/rag TOP_K-`.

## Investigate

1. You edit module 2.6 and push. A colleague asks the RAG service about the change, and it answers with the old text. Why, and how would you fix it for good?
2. The off-topic question scored 0.535 and course questions 0.68 to 0.73. How would you use that, and what's the risk?
3. Your company wants to swap `nomic-embed-text` for a better embedding model. What must happen to the data in Qdrant, and why?
4. Step 7 raised `TOP_K` for one question and paid more tokens without a better answer, while an earlier run with less text saw the same change fix it. How would you know, across 200 questions, whether a change to chunking or `TOP_K` made things better or worse?

<details>
<summary>Answers</summary>

1. The ConfigMap and vectors are snapshots. `kubectl create configmap` copies the files once, and `/ingest` embeds them once. Later Git changes update neither. For a quick refresh, recreate the ConfigMap and call `/ingest` again. For a lasting fix, run ingestion from CI after every merge or from a CronJob that pulls from Git. Hashed point ids make repeated ingestion safe. Deleted sections remain in Qdrant unless ingestion also removes points that are gone; this service does so by recreating the collection.
2. Set a similarity threshold, perhaps 0.62, and reply "I don't know" when the best result falls below it, without calling the chat model. This is faster and cheaper, and gives the model less chance to invent an answer. But a real question with unusual wording may also score low and be refused. Choose the threshold using scores from real questions, not a guess, and log refusals so you can review them.
3. Re-embed all the text. Each model places text in its own vector space, and models may use different vector sizes. Vectors from different models cannot be compared, and the collection's vector size may change. The service recreates the collection during ingestion, so re-ingest after changing `EMBED_MODEL`. In production, teams with millions of chunks often build a new collection beside the old one and switch when it is ready.
4. Build an evaluation set. Each entry should include a question, the source section the search should find and the key facts the answer should contain. Before and after each change, measure:
   - whether retrieval puts the expected section in the top k, and at which rank
   - whether the answer contains the expected facts

   Running this set like a test suite replaces "it feels better" with measured results. It can catch a change that fixes one question but breaks ten others.

</details>

## Clean up

**Command**

```bash
kill %1 %2 2>/dev/null
```

**Result**

```text
No output.
```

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

This uninstalls Qdrant and deletes `course-rag` and its volume. The `k8s-lab/rag` image remains in Docker, and both models remain in Ollama. Remove them with `ollama rm nomic-embed-text qwen2.5:3b` if you need the disk space.
