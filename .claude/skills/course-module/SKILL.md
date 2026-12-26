---
name: course-module
description: Build or extend a module of this repo's course (platform-engineering/<track>/NN-*.md, module id T.N) the way every existing module is built - installed step by step on the live lab, every step and answer tested, verify.sh checks, reset.sh cleanup, glossary and README updates. Use when asked to add a course module, a lab, an exercise, or a new tool to the course, or to bring an existing module up to standard.
---

# Building a course module

A module is finished only when a learner follows it on a fresh lab and sees exactly what the text promises. So do everything below, and run everything on the live cluster before you write it down.

## 1. Before writing anything

- **Read two finished modules** as the reference for structure and tone: `platform-engineering/2-observability/06-gitops-with-argocd.md` (a tool installed and used) and `platform-engineering/2-observability/01-prometheus-and-alerting.md` (concepts plus a measured incident).
- **Pick the track and the place.** The course has six independent tracks, each in its own folder: `0-docker/` (Docker and Compose, no cluster needed), `1-applications/` (Kubernetes application basics, practice cluster, exams 1 to 3), `2-observability/` (telemetry, GitOps, policy, nodes and k3s, on the lab), `3-istio/` (the service mesh, easy to hard, on the lab), `4-security/` (cluster hardening on the practice cluster, kernel tasks on a VM, exams 4 to 6) and `5-ai/` (AI workloads on the lab). The root `README.md` lists them under "The course." Within a track, modules run from easy to hard, and the module id combines the track number and its position, so `3-istio/02-identity-and-mtls.md` is module 3.2. Insert a new module where its difficulty fits and renumber later modules of that track everywhere, including filenames, manifests, diagrams, verification functions, task ids, reset comments, glossary entries, links, and the README mapping; or append it at the end. Every **Before this module** points only to earlier modules in the same track. If a concept from another track matters, recap it briefly and link to it instead of making it a prerequisite. The first module of each track must work from the quick start. Name modules by what they teach, not by an exam. Exam names belong only in the exam mapping in `platform-engineering/timed-tasks.md`. Use the module's own namespace, `course-<topic>`, and stay out of `shop` unless the module is about the mesh.
- **Pick versions at least two weeks old.** Read release dates from the Helm index (`~/Library/Caches/helm/repository/<repo>-index.yaml`, field `created`). If every release shows the same date, the index was regenerated; pick a release line that's clearly older. Pin the exact chart version everywhere.
- **Check memory.** The user's Mac has 24 GB and the lab uses about 5 GB. Give every new pod requests and limits, and say in the module how much it adds.

## 2. Build it on the lab, step by step

Install the tool the way the learner will: `helm install` with a values file in `platform-engineering/manifests/T.N-*.yaml`, or `kubectl apply`. For a new or changed lab, run every command in order and record what it actually returns. For a prose or formatting rewrite, keep the lab behavior unchanged and verify the commands and recorded results against the starting version. Do not refresh sample output or claim a lab test ran unless you ran it.

Things that bit earlier modules, check each:

- **Install back ends before the apps that send to them.** An OpenTelemetry exporter that starts before its Collector backs off for minutes.
- **Read every warning the install prints.** Renamed components, deprecated fields, disabled features (Kyverno's PolicyExceptions are off by default). Fix the values file so the module teaches current names.
- **Memory limits:** watch restarts (`kubectl get pod -o jsonpath='{.status.containerStatuses[0].restartCount}'`). Tempo got OOM-killed at 384 MiB by one query.
- **Things that outlive a namespace delete:** ClusterRoles and bindings from Helm presets, webhooks, CRDs, Grafana data sources and alert rules provisioned into Grafana's database. List them right after the install.
- **Slow propagation:** a new PodMonitor or Alertmanager config reaches Prometheus through a Secret, which took up to four minutes. Tell the learner, and poll in checks.
- **Apps that ignore settings:** the shop's backend image hard-codes `service.name`. Check what really arrives, not what the manifest asks for.

## 3. Write the module

File `platform-engineering/<track>/NN-topic.md`, where NN is the two-digit position in the track, with these sections in this order. The file sits one folder below `platform-engineering/`, so its links start with `../` for the glossary (`../glossary.md`) and `../../` for the repo (`../../docs/diagrams/chapters/NN-slug.svg`), and a link to a module in another track goes through its folder (`../2-observability/06-gitops-with-argocd.md`).

1. `# Module T.N: title`, the glossary pointer line, and **`**Before this module:**`** with the earlier modules of the same track to read first, and whether Istio is needed.
2. An opening paragraph: the real-world problem, then what the module does. Then `Time: about N minutes.` and the memory it adds.
3. `## Concept: ...` sections, usually two, each with a diagram (see **Diagrams** below) and often a table.
4. `## The bigger picture: ...`: why the industry does it this way, where it's heading.
5. `## Why this way`: bold questions with short answers, one per design decision in the module.
6. `## Do it`: numbered `### N. step` sections. Give each shell command its own copyable `bash` fence, with a bold **Command** label above it and a bold **Result** label above its separate output fence. Leave off the `$ ` prompt. Keep `<!-- norun -->` directly before the command fence when needed. If a command prints nothing, say so in its result. Do not put command/result code in tables. After the pairs, explain what the results show in **What this shows.** Use real output and identify measured values as examples from the test run ("in the test run, 228 seconds"). Explain surprises; they're often the most useful part.
7. `## Investigate`: four questions, then the answers inside `<details>`. Check every answer against the cluster.
8. `## Clean up`: `./platform-engineering/reset.sh` and what it removes.

Use this shape for each shell command and its result:

````markdown
**Command**

```bash
docker ps
```

**Result**

```text
CONTAINER ID   IMAGE
```
````

**Language:** Use clear, conversational English for a learner who knows basic computing but may be new to the topic. Prefer active voice when it makes the actor clearer, but do not contort a sentence to avoid passive voice. Use words such as "can" or "could" when they say exactly what you mean. Avoid em dashes, filler, canned transitions, and promotional claims.

**Explain, don't compress, and connect.** Write like a good engineer explaining a system to a colleague. Make the reasoning easy to follow without flattening the concept into a glossary definition or a list of labels.

- Start with the problem or question, explain the mechanism that answers it, then name the technical term.
- Build connected paragraphs. Vary sentence length naturally; join ideas when one causes or explains another. Avoid both dense jargon piles and strings of disconnected fragments.
- Define necessary terms in plain language when they first matter. Introduce only the names the reader needs for the point being explained.
- Carry a concrete example through the concept, then connect it to what the learner will observe in the lab and why that observation matters.
- Explain the trade-off as well as the benefit. For example, say what containers share when you explain why they start quickly.
- Use an everyday comparison only when it makes a hard idea clearer. Explain where the comparison stops matching the technical system.
- Describe what components do; do not give them human thoughts or motives.
- Never describe the page or its styling in the text ("the yellow box", "on a brown card"). Explain the information the reader gets.
- Use numbers when they help explain a measured result or a calculation. Give the intuition first, then walk through the calculation with simple numbers.
- If a paragraph accumulates several technical names, remove the ones the reader does not need yet.
- A process may open with a short numbered overview (3 to 7 steps), but explain the steps in connected prose.
- Pair each command with its own result, then explain the important result in the order the learner saw it.

Before finishing, read the page as a learner. Check that the key idea is explained rather than merely named, every important term has a plain-language definition, commands are easy to copy, results are clearly paired with them, and no explanation repeats a point without adding useful context. Do not use a mechanical word blacklist as a substitute for this review.

Before and after, the target voice:

> Before: "A pod needs a name that other pods trust, and the name must survive restarts. Kubernetes already gives every pod one: its ServiceAccount. A pod uses its ServiceAccount to prove who it is to the API server."
>
> After: "Before the backend serves an order, it should check which workload sent the request. Allowing every caller that reaches port 8000 is too loose for a service that holds customer orders. The pod's IP address is no good as proof of who is calling: pods restart and get new addresses all the time, so the IP the frontend used a minute ago may belong to a different pod now."

**Values differ per run.** Quote real output, but never hard-code an IP or pod name in a command: look it up (`SVCIP=$(kubectl ... -o jsonpath=...)`). Say "in the test run" next to measured numbers.

**Diagrams.** Draw every diagram with the kit in `docs/diagrams/bbg.py`, in a script `docs/diagrams/chapters/make-T.N.py` that writes `T.N-slug.svg` and `.excalidraw`. Copy the patterns in `docs/diagrams/make-life-of-a-request.py` and `docs/diagrams/chapters/make-3.2.py`. No mermaid.

A course diagram is a structure diagram, not a chain of boxes. First draw where things run, then draw the flow on top of it:

- Structure: nest the frames the reader knows from Kubernetes. `c.frame(..., kind)` draws `host` (your Mac), `cluster`, `node`, `ns` (a namespace), `pod` and `group` (a dashed set), and `c.band()` draws a shared layer such as the kernel or ztunnel. Put containers inside their pod, iptables chains and eBPF programs inside the kernel band, controllers in the control plane and agents on the node.
- Flow: draw the request or the data on top of that structure with `c.connect(a, b, ...)`, which starts and ends exactly on box edges and runs straight or with right-angle elbows. Use `fa`/`fb` to line two edges up so the arrow runs straight, `via` for a hand-routed path and `mid` for the x or y of a jog.
- Steps: put `c.step()` circles on the flow where order matters, numbered exactly like the numbered list in the prose next to the image. A second numbered list in the same picture gets its own colour (`c.step(..., col=TEAL, ink=WHITE)`) and a key.
- Decisions and failures: `c.diamond()` for a decision, `c.mark(ok=False)` where a check refuses something, a red box for the error the caller gets back.
- Each picture lets the reader point at it and say "the request is here now". If the diagram reads as a left-to-right row of boxes, add the structure it is missing.

Style, which the kit gives you when you use its primitives:

- Light theme on a white page, no frame or shadow around the figure. Pastel fills with one strong accent per kind of thing, thin strokes, rounded corners.
- Colours mean kinds of things: SLATE apps and clients, BLUE proxies (Envoy, ztunnel, waypoint, gateways), PURPLE control plane, GREEN kernel and networking, ORANGE storage, RED security decisions (PINK for admission and crypto), TEAL node agents and DNS.
- Box label: 1 to 3 words. Sub-line: at most 4 short words (an address, a port). Arrow label: at most 4 words. Captions: one short sentence or none. Detail belongs in the prose.
- Canvas about 1600 wide, text at least 15 px, so it stays readable at page width.

Alignment rules:

- Arrows start and end on an edge, never inside a box or in empty space, and run horizontally or vertically.
- Labels never sit on a line, a frame label or another label. Flow labels carry a white halo, and a frame's label moves to the right corner (`right=`) when an arrow crosses its left side.
- Leave at least 40 px between parallel arrows and between boxes, and keep frames free of large empty areas.

Render and look before you embed it. Pad the SVG to a square so Quick Look shows all of it (`qlmanage -t -s 1100 -o <dir> file.svg`), open the PNG, and fix every overlap and misaligned arrow before you commit.

**Define every term.** Add a glossary entry for each new term to `platform-engineering/glossary.md`, under a section for the topic, ending with "Module T.N."

## 4. verify.sh

Add `module_T_N()` (dots become underscores) to `platform-engineering/verify.sh`, before the `# Module 2.9 upgrades k3s` comment. It replays the module from a clean lab and checks each claim the text makes.

- Start with `section "T.N: title"` and `baseline`; end with `baseline` and one check that the reset removed everything, including the leftovers from step 2.
- `expect "description" "$actual" 'regex'` for values, `between "description" "$n" min max` for counts. Use ranges, never exact counts or timings.
- **Poll, never sleep and hope.** Write a small loop: `for _ in $(seq 1 36); do v=...; [[ $v =~ ok ]] && break; settle 5; done`.
- A poll on "Succeeded" must check the new revision, not the previous operation's status.
- Start background load with `cmd & pid=$!; disown "$pid"` so bash prints no "Terminated" noise.
- **macOS runs bash 3.2:** escaped quotes inside `"$( ... )"` break. Build queries in a variable first.
- Add the module number to the default list (`modules=(0 1 2 ...)`) only if it's safe to repeat and needs nothing outside the lab (no Ollama, no one-way upgrade).

Run `./platform-engineering/verify.sh T.N` until it passes, then run it again from a clean lab.

## 5. reset.sh

Add a cleanup block to `platform-engineering/reset.sh` above the previous module's, commented `# Module T.N: ...`.

- `helm uninstall` before deleting the namespace, guarded by `helm status`.
- Delete cluster-scoped leftovers by name, with `--ignore-not-found`.
- Grafana objects are read-only once provisioned and survive their ConfigMap. Remove a data source by replacing its ConfigMap with a `deleteDatasources` file, waiting until Grafana drops it, then deleting the ConfigMap. Remove alert rules and folders through Grafana's API from inside its pod (see module 2.2's block).
- Every line must succeed when the module was never run.

## 6. Shell traps while building

- The Bash tool runs zsh: a command stored in a variable doesn't word-split. Use a function.
- Text with `${...}` or `$${...}` in a heredoc trips the safety check. Write such files with the Write tool.
- Don't chain `sleep`; poll a condition, or run long jobs in the background.
- The user may run `verify.sh` themselves. Check `ps` for `verify.sh` before touching the cluster.

## 7. Finish

1. `README.md`, the guide: a row in the table of the module's track under "The course" (id, title link, what you learn, what it runs on), and the stop count of its lane in `docs/diagrams/chapters/make-course-readme.py`. Add it to the exam mapping in `platform-engineering/timed-tasks.md` when it covers an exam domain.

A module with timed tasks on the practice cluster, like 1.2 to 1.6 and 4.1 to 4.7, follows the same parts but replaces `verify.sh` with task functions: `setup_D_N`, `check_D_N` and `solve_D_N` in `platform-engineering/practice/apps/tasks/0D.sh` or `practice/security/tasks/0D.sh`, and the module in the `resolve` and `task_id` functions of `platform-engineering/task.sh`, so that `./platform-engineering/task.sh check T.M.N` finds it. A task id is track, module and task, such as `4.1.3`. A task that needs its own kernel goes into module 4.7 and the `KERNEL_TASKS` list of `task.sh`.
2. Module 5.4 loads the README, the glossary, start-here, module 1.1 and every module of the lab tracks 2, 3 and 5 into one ConfigMap, which holds at most 1 MiB, with the glob `platform-engineering/1-applications/01-*.md platform-engineering/[235]-*/[0-9][0-9]-*.md` in its step 3 and in `module_5_4` of `verify.sh`. Check the size after adding a module: `kubectl create configmap x --dry-run=client -o yaml $(printf -- '--from-file=%s ' README.md platform-engineering/{glossary,start-here}.md platform-engineering/1-applications/01-*.md platform-engineering/[235]-*/[0-9][0-9]-*.md) | wc -c`, and update the numbers in module 5.4's step 3.
3. The tables under "Logins and addresses" in `README.md` if the module adds a UI, a port or a credential.
4. **Never push while a test runs:** a push makes ArgoCD resync `istio-config` and wipes the exercise in progress.
5. Rebuild and run the full check: `./lab.sh down --yes && ./lab.sh up && ./lab.sh test all`. Record the total in the commit message.
6. Commit with a message that says what the module teaches and the test result, ending with the co-author line.
7. Leave the lab on the baseline: `./lab.sh reset`, then `./lab.sh ui`.
