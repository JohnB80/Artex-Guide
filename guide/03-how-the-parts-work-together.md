# 3. How the parts work together

<!-- nav:start -->
[← 2. The running system](02-the-running-system.md) · [Contents](README.md#table-of-contents) · [4. The console →](04-the-console.md)
<!-- nav:end -->

Chapter 2 names the processes. This chapter is how they cooperate on one task: who holds the keys, who runs a command, which network the packets cross, and which screen records the result. Read it before you interpret an empty **Traffic** page or a connection the egress card denied.

The default throughout is `ARTEX_SANDBOX=required`. Section 3.7 covers the Kubernetes runner; section 3.8 explains what changes when the sandbox is off.

## 3.1 The roles on one task

```mermaid
flowchart TB
  you["Browser and API"] --> panel["Panel"]
  panel --> db["PostgreSQL"]
  panel --> model["Model provider"]
  panel -->|"runner token, internal network"| runner["Runner"]
  runner --> worker["Worker for this task"]
  runner --> proxy["Egress proxy for this task"]
  worker -->|"only path off its network"| proxy
  proxy --> target["Hosts on the approved allowlist"]
  panel --> rec["Recording proxy"]
  proxy -.->|"eligible exchanges when capture is active"| rec
  rec --> store["Traffic store"]
```

| Role | Holds | Does | Does not |
| --- | --- | --- | --- |
| Panel | Session key, secret key, database credentials, model keys, the console | Talk to you, call the model, run the planner and worker *conversations*, write the graphs, decide approvals | Run task shell commands, or hold the engine socket |
| PostgreSQL | Both graphs, findings, rules, sealed secrets | Survive a panel restart | Execute anything |
| Model provider | Your prompts and the tool results sent to it | Return the next turn | Open a connection to the target. That happens after the turn, inside ARTEX |
| Runner | The engine socket, and a bearer token the panel must present | Create and remove the worker, the egress proxy, and their networks. Exec a command into the worker | Read the database or the model key |
| Worker | The writable task workspace and any read-only mounts | Run the command as uid 10001 | See `keys/`, the database, another task’s files, or the egress audit log |
| Egress proxy | The allowlist and the never-list for this task | Enforce network policy and record decisions and errors | Run the agent’s shell |

The panel and the runner talk on an internal Compose network. The runner listens for the panel only, and every call needs `ARTEX_RUNNER_TOKEN`. A task’s worker and its egress proxy share a second network that has no route to the host’s general network. The worker has no default route. The only way its packets leave is through its own proxy. The proxy also sits on a shared egress network, so it can reach approved public addresses. Other tasks’ workers are not on that network.

The source-build Compose stack also has an internal `capture-net` for recording. The panel belongs to that network. A task’s proxy joins it while recording worker exchanges. The worker remains on its own task network.

## 3.2 The per-task sandbox

When you create a task and the sandbox is required, the runner builds three things and labels them with the task id:

1. A network that only this task uses.
2. An egress-proxy container on that network and on the egress network, with a conditional connection to the capture network.
3. A worker container on the task network only.

The worker is disposable. Its root filesystem is read-only. It drops all capabilities, sets no-new-privileges, and runs as uid 10001. Memory, CPU, and process count are capped. Its writable host mount is the task’s folder at `/workspace`. The standard source-build stack also mounts a read-only directory for capture certificates, even while capture is off. Other read-only mounts may be present. `/tmp` and `/home/exec` are temporary filesystems and disappear with the container. The prompts name `/workspace`. A path under `/app/data` is the panel’s view of the same files, and a shell in this mode cannot write it.

What a command in that container can reach:

| It can | It cannot |
| --- | --- |
| Read and write `/workspace` | Read `keys/`, the database, or another task’s directory |
| Open a connection to its egress proxy | Open a direct connection to the internet, to the panel, or to the recording proxy |
| Run the programs installed in the worker image | See the engine socket, or start a container |
| Leave background processes until the worker container is removed | Edit the egress audit log. That file is mounted into the proxy, not the worker |

The proxy’s allowlist is the operator-approved scope described in Chapter 8: company grants you approved, task scope you approved, and task allow rules. An empty allowlist denies every connection. The proxy also keeps a never-list the runner builds when the proxy is created: loopback, link-local, the metadata addresses, the sandbox networks themselves, the host’s bridge gateways, and the NAT64 form of those denied IPv4 ranges. A scope that says “everything” still does not open those. If the runner cannot read the networks to build that list, it does not start the proxy.

The sandbox also protects the management-network ranges listed in [SECURITY.md](../SECURITY.md#management-network-destinations). Those restrictions apply even when an approved scope includes the range.

Each decision is a JSON line in `data/egress-audit/<task id>/egress.jsonl`. The **Task egress** card on **Overview** is that file, plus the allowlist the proxy was given. That card is the record of worker connections. The worker cannot trim it.

DNS for target names is the proxy’s job. The worker does not resolve them itself. `ARTEX_TASK_DNS` pins the resolvers the proxy uses. Unset, the proxy uses the engine’s resolver.

A command that times out, is cancelled, or loses its execution stream removes that task’s worker container. The next command creates a new one. `/workspace` survives. Other commands and background processes in the same task stop with the container. Successful commands keep the worker, so a background process you intended can keep running until pause, delete, or a later failed command tears the container down.

Pause cancels the task’s in-flight work and kills the processes the task started in its worker, and it removes the task’s MCP containers. The worker container, its network, and the proxy stay in place. If the kill itself fails, the runner force-removes the worker instead, and the next command creates a new one. Delete removes the worker, then the proxy, then the network. Another task’s containers carry a different task label and stay up.

## 3.3 Two proxies

People meet the word “proxy” in three places. They are three different programs.

**The egress proxy** is per task, private to the sandbox, and is the security boundary for worker connections. You do not point a browser at it. You read its decisions on **Task egress**.

**The recording proxy** runs on the panel. Compose publishes it at `127.0.0.1:8788` on the host and uses a separate network inside the stack. **Traffic capture** controls recording for eligible clients. WebFetch, HTTP tools configured for recording, and the shared browser can contribute exchanges to **Traffic**. Scope-checked HTTP enrichment uses a separate path.

For workers, **Task egress** records the connection decision. On builds that support worker capture (Chapter 2), **Traffic** can also hold the allowed HTTP or HTTPS exchange. An audit entry alone cannot serve as a copy of the request and response.

**Global proxy** on **System Settings** applies to eligible panel traffic. Recorded worker exchanges still use the task’s own egress proxy for the outbound connection. Web search and model providers have separate proxy settings.

For Northwind, the egress card tells you whether the worker connection was allowed. Check **Traffic** for the actual exchange (Chapter 10) and the finding for its bound snapshot (Chapter 9).

[docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md) is the package map and the path from a goal to a finding, at code level. [docs/SANDBOX.md](../docs/SANDBOX.md) describes the sandbox components in more detail than this chapter.

## 3.4 The life of one tool call

The model turn runs in the panel. The dangerous part is the tool call that follows.

```mermaid
sequenceDiagram
  participant P as Panel
  participant M as Model
  participant R as Runner
  participant W as Worker
  participant X as Egress proxy
  participant T as Target
  P->>M: Planner or worker turn
  M-->>P: Tool call
  Note over P: Interception rules and target gate
  P->>R: Exec, with the runner token
  R->>W: Command in /workspace
  W->>X: Outbound connection
  Note over X: Eligible HTTP exchanges may also appear in Traffic
  X->>T: Only if the allowlist and never-list agree
  X-->>W: Response or a denial
  W-->>P: Tool result, framed as data
  P->>P: Facts, assets, findings, activity
```

For a shell command the steps are:

1. The worker role, inside the panel, asks the model what to do next. The model returns a tool call. The call has not run.
2. A hook inspects it before execution. Interception rules allow, ask, or deny the command. The target gate inspects targets the command text declares. A scope grant you already approved can pass the gate without a new prompt. Anything else waits on **Interception approval**, or is refused. Turbo accepts the waits it is allowed to accept. It does not turn off a deny rule, and it does not add a host to the egress allowlist. Allowing a target clears the tool-call gate. The worker still connects only if that host is on the allowlist. A denial from the proxy says so.
3. The panel asks the runner to exec the command in this task’s worker. The runner refuses an environment that would change the proxy, `PATH`, or the interpreter’s startup files.
4. The command runs as uid 10001, with `/workspace` as the work directory. Programs on its `PATH` are the worker image’s programs.
5. An outbound connection is made to the egress proxy. The proxy checks the name and the address against the allowlist and the never-list, writes the audit line, and either connects or returns a denial.
6. The output comes back to the panel and is wrapped as untrusted tool output, so the next model turn is told to treat it as data. Chapter 1 names that boundary. Chapter 17 has the switch.
7. The worker role writes facts, assets, and findings into PostgreSQL. A graph change wakes the planner for another round. A wake-up can add no intent. That is the planner deciding the open goals have no new direction.

A panel-side HTTP tool skips steps 3 and 4. The panel’s own client connects. With the sandbox required, that client still uses the task’s egress policy: every URL, every redirect, and the address it actually dials. When capture is on, the exchange can be stored. A connection the panel dials itself is pinned to the addresses it compared. A connection that only travels through a proxy is checked by name, because the proxy is the thing that connects.

Asset enrichment runs on the panel and stores metadata on the asset. In required mode, it checks the task’s egress scope and its HTTP probe connects directly through a scope-checked client. Look for its results on **Assets** and for skips or failures in **Logs**, rather than assuming a request will appear in **Traffic**. Chapter 11 covers enrichment.

## 3.5 Where each byte is stored

| You want the record of | Look at |
| --- | --- |
| What the model was asked and what it answered | **LLM Recording**, and the session transcript |
| Which command ran, and the text it returned | **Sessions**, **Tool Execution** |
| Whether a worker connection was allowed, and to which address | **Task egress**, backed by `data/egress-audit/<id>/egress.jsonl` |
| An HTTP exchange the panel captured | **Traffic**, bodies under `data/traffic` |
| Files the command wrote | **Workspace** at `tasks/<id>`, which is `/workspace` inside the worker |
| Goals, intents, facts, findings | The exploration graph in PostgreSQL, drawn on the task |
| What exists on the target, shared across tasks | The asset graph in PostgreSQL, on **Assets** |

Prompts and tool results are sent to the configured model endpoint and can contain sensitive material. Provider retention depends on the provider and your agreement. Deleting a local ARTEX recording does not delete anything retained by the provider.

## 3.6 The loop that keeps the task moving

Creating the task writes the row, the scope, and an exploration graph, then starts an engine loop for that task: a planner and a pool of workers, under a context that pause and delete can cancel. The loops exist even before a model answers. They wait.

A graph change can wake the planner. The planner reads goals, coverage, and scope, and emits zero or more intents. A worker claims one intent, runs, and writes back. The planner also checks on a periodic heartbeat, with a default and minimum interval of 10 minutes. A wake-up need not result in a new intent.

Quiet mode, on by default, skips a planning round when the open goals have not changed and work is still in flight. Turn it off only when you want a round on every wake-up. The field is `plan_quiet_mode` on the task.

The goal decomposer runs at the start and turns your description into sub-goals. The main agent is the conversation you have with the task. It can add a hint or an intent, but it does not have the worker’s shell or WebFetch tools. Auto and the Penetration Testing agent on the **Chat** page are outside this loop. In required mode, a standalone conversation has no task worker and does not fall back to a shell on the panel. Chapter 12 covers the separate chat surface.

In **Goal** mode, a task can finish once all goals are met or waived and no work remains active. A timeout or a budget forces a wrap-up instead. Chapter 7 is how you steer a live loop. Chapter 9 is what “proved” requires.

## 3.7 Other boundaries on the same panel

**A retest** gets its own worker, proxy, and workspace, and it inherits the source task’s operator-approved egress scope. Evidence and old approval pins do not grant egress. When the retest finishes, the containers go away and the files stay. A chat about a finished retest does not keep that worker.

**A stdio MCP server** in required mode is not a process in the panel. The runner can start it as its own container for that task, with the same workspace and the same egress scope, and with its own process and memory limit. The image and the command come from an administrator profile, not from the model. HTTP and SSE MCP servers stay remote clients of the panel. Chapter 14. Kubernetes is not a backend for this container path.

**The shared browser** runs in the panel, not in the worker. It is off until you set `ARTEX_SHARED_BROWSER`. In required mode it is attached when the target gate is on, or when an explicit egress proxy is configured. Each navigation URL is checked against the task’s egress policy. It is a view and a take-over channel for the operator. Pages it loads can open further connections; containing those requires the egress guard in enforce mode. On Linux it runs Chromium with `--no-sandbox`, as Chapter 10 explains.

**Ghidra** is an optional container on an internal network with no host port and no egress of its own. The panel calls it. The binary is analyzed there and is not executed. Without the overlay, the tools report that the service is not configured.

**The egress guard** is an optional host firewall in front of the panel’s Compose network. It is Linux-only and rootful. The per-task proxy remains the boundary for worker traffic. The guard is an extra constraint on what the panel’s network may open. [egress-guard/README.md](../egress-guard/README.md).

**Kubernetes.** `ARTEX_RUNNER_BACKEND=kubernetes` replaces the engine socket with the Kubernetes API. Each task gets a worker pod and an egress-proxy pod. NetworkPolicies enforce the pod-level network boundary; the proxy still checks individual connections against approved task scope. `ARTEX_KUBE_CLUSTER_CIDRS` identifies cluster ranges to exclude from target egress. The Helm chart is in `deploy/helm/artex`; Chapter 19 records its unfinished work. The recreate commands in Chapter 2 are for Compose.

## 3.8 Sandbox off, and the two images

`ARTEX_SANDBOX=off` is the degraded mode. The panel logs it, and each task event records `sandbox=off`. Shell commands then run through the panel’s local executor instead of a per-task worker. There is no per-task egress proxy on that path. Leave the sandbox required on any panel that tests systems you do not want a prompt to have host access to.

The panel and worker have separate images. A program installed in the panel may be absent from the worker, and the worker toolset can vary by build. If a session reports a missing program, check the worker image your runner is configured to use. For checkout builds, compare [Dockerfile.worker](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/Dockerfile.worker) for Docker and `podman/Containerfile.worker` (in the Podman-enabled application checkout) for Podman. [docs/SANDBOX.md](../docs/SANDBOX.md) describes the worker’s constraints.

## 3.9 Northwind on this picture

You link an approved company, so the lab host is on the allowlist the proxy will enforce. You leave Turbo off, so a command the rules will not pass waits where you can see it. On the source build described in Chapter 2, eligible worker and panel HTTP exchanges can appear in **Traffic** while capture is on. The egress card still shows whether the proxy allowed the worker connection. When a connection fails, the egress card tells you whether the proxy denied it. When a finding has no bound body, Chapter 9 is the next page.

---

<!-- nav:start -->
[← 2. The running system](02-the-running-system.md) · [Contents](README.md#table-of-contents) · [4. The console →](04-the-console.md)
<!-- nav:end -->
