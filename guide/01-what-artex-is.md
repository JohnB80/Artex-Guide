# 1. What ARTEX is

<!-- nav:start -->
[Contents](README.md#table-of-contents) · [2. The running system →](02-the-running-system.md)
<!-- nav:end -->

This chapter explains the product you are about to operate: the loop that runs a task, the two graphs that store the result, and the brakes on that loop. By the end you should be able to say what a planner, a worker, a fact, and a finding each are, before you open a screen.

## 1.1 The job of the product

ARTEX is a self-hosted penetration-testing platform. You give it an authorized goal. A planner breaks that goal into intents. Workers carry out one intent each, with real tools, and write the result back. The loop continues until the goals are met or waived, you stop it, a budget or a timeout ends it, or the planner has no new direction left.

It is a closed loop with an operator in it. You set scope, you approve or refuse what the brakes hold, you read the evidence, and you decide what a finding means for the engagement. The model does not get a private channel around those controls.

Three ideas carry the rest of this guide.

**The asset graph says what exists.** Domains, addresses, services, applications, and endpoints live here, owned by companies. The graph is shared across tasks. The program computes parent and child links and deduplicates. Agents submit observations. They do not get to invent the structure of the graph.

**The exploration graph says what this task tried.** Goals, intents, facts, findings, and hints live here, one graph per task. Edges record that an intent spawned from a goal, that a fact came from an intent, or that a finding proves a goal.

**Anchors join the two.** An intent, a fact, or a finding can point at the assets it touched. That link is what the coverage view uses when it shows an asset as tested or still open.

```mermaid
flowchart LR
  subgraph Task["This task"]
    G["Goal"]
    I["Intent"]
    F["Fact"]
    FD["Finding"]
    G --> I --> F --> FD
  end
  subgraph World["Shared assets"]
    D["Domain"]
    S["Service"]
    E["Endpoint"]
    D --> S --> E
  end
  I -.-> S
  FD -.-> E
```

## 1.2 Who does the work

These roles are built in. You meet them by name in **AI & Tools → Agent** and, while a task runs, on the task’s **Sessions** tab.

| Role | What it does during a task |
| --- | --- |
| Goal Decomposer | Turns the description and goal you typed into sub-goals the planner can judge |
| Planner | Reads the graphs, judges open goals, and adds an intent only when it sees a direction that is still uncovered |
| Worker | Claims one intent, runs tools, writes facts, assets, and findings, then stops |
| Main | The conversation on the task. You talk to it. It can turn what you say into a hint or a high-priority intent |
| Retester | Re-runs one finding under conditions you set, and records whether it still reproduces |

Two further agents live on the **Chat** page and stay outside the per-task loop:

| Agent | What it is for |
| --- | --- |
| Auto | Operates the platform: tasks, assets, skills, custom tools, and MCP servers |
| Penetration Testing | A single conversation built to plan and execute an assessment on its own. In the default sandbox a chat has no worker, so it cannot run commands there (Chapter 12) |

Chapter 12 and Chapter 13 go into both.

A worker can search other workers’ traces from the same task. An error string or a response fragment that never became a formal fact is still available to the next worker. Each worker remains bound to the intent it claimed.

## 1.3 What “done” means

A goal is met when the proof rules accept it. The last met goal can complete the task. A fact has to quote real tool output. A finding that is allowed to count as verified has to carry a bound request and response and evidence quotes that appear in that body. Chapter 9 is the operator’s view of those rules. The agent-facing detail is in [docs/vulnerability-traffic-evidence.md](../docs/vulnerability-traffic-evidence.md).

**Done** means the task finished. An operator can waive an open goal and record why. That goal appears as **Abandoned** and counts toward the total, but only proved goals count as met. Check **Overview** before drawing conclusions from the final status. Chapter 7 explains the counts.

## 1.4 The brakes

Autonomy here is a set of switches you can see.

**Scope** is the list of names and addresses the engagement covers. In the default sandbox, a worker can open a connection only to scope an operator has approved. Rows an agent adds are inventory until you approve them.

**The target gate** reviews targets a tool call declares. With a company or an asset rule on the task, it is on unless you turn it off. A target already covered by an operator-approved grant can pass without a fresh prompt. Anything outside that grant waits. Allowing the call does not add a host to the egress allowlist. Chapter 3 follows both checks.

**Interception rules** review tool calls, especially shell commands. A rule can allow, ask, or deny. Built-in deny rules cover a set of destructive commands. An approval records who decided: a person, a rule, the model judge, the system, or Turbo mode.

**Turbo mode** is a per-task switch, off by default. While it is on, that task’s ordinary approval requests are accepted and recorded as Turbo decisions. Deny rules, and approvals of persistent changes such as a new tool, MCP server, or skill, still wait for you.

**Budgets and a timeout** cap spend and wall time. Near a token or turn budget the task is forced to wrap up. A timeout starts a wind-down and then marks the task timed out.

**The noise profile** paces requests ARTEX itself sends, when you turn a profile on. It is a courtesy to the target. It is not a security boundary, and raw scanners are not paced by it.

**Tool output is framed** as data. A per-run marker surrounds tool results so the model is told to treat them as untrusted content. That boundary is on unless you disable it. Chapter 17 shows the switch.

## 1.5 What you will operate, in one pass

The Northwind chapters use one order, and it is the order that keeps a first task inside its authorization:

1. Tell ARTEX which model to call.
2. Record the company and the names you are allowed to test.
3. Turn traffic capture on, so a finding can keep the request that justifies it.
4. Create a task linked to that company, with a goal and a constraint.
5. Confirm the task’s egress list contains the lab, and answer any approval that appears.
6. Watch sessions, steer when the work drifts, and triage what comes back.
7. Export a report whose findings still point at their evidence.

Everything else in the console is a way to see, extend, or tighten that loop.

## 1.6 What this guide will not try to teach

Chapter 3 follows one tool call through the panel, the runner, the worker, and the egress proxy. Model providers, PostgreSQL, Docker, and Podman each have their own documentation. Chapter 2 says what ARTEX uses them for and where to continue. MCP is the same: Chapter 14 covers the servers you attach to ARTEX, and the short server ARTEX can expose to an external client.

The built-in skills are instructions for the agents. Chapter 13 tells you when to leave each one enabled. The steps inside a skill stay in that skill’s file.

---

<!-- nav:start -->
[Contents](README.md#table-of-contents) · [2. The running system →](02-the-running-system.md)
<!-- nav:end -->
