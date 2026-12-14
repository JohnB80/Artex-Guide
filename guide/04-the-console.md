# 4. The console

<!-- nav:start -->
[← 3. How the parts work together](03-how-the-parts-work-together.md) · [Contents](README.md#table-of-contents) · [5. Prepare the engagement →](05-prepare-the-engagement.md)
<!-- nav:end -->

This chapter is a map. Open `http://localhost:8787` (or the host you published port 8787 on), sign in as `ARTEX`, and walk the sidebar once before you create anything. The Northwind work starts in the next chapter.

## 4.1 Signing in

The console shows `ARTEX` in a read-only username field. Enter the password and accept the Terms of Use to enable **Sign in**. A wrong password returns you to the form. After too many attempts from the same address, the response tells you how long to wait.

The session token is kept in the browser under the local storage key `artex_token`. The API accepts it as `Authorization: Bearer`. Chapter 18 uses that header from a shell. Signing out clears the browser copy and revokes the session row, so a copied token from that session stops working.

The account menu at the bottom of the sidebar is where you change the password, switch **Light**, **Dark**, or **System** theme, and sign out.

A **Search** control in the sidebar opens a page list. The button shows ⌘J; Ctrl+J also works on Windows and Linux. It jumps to console pages. It does not search findings or traffic.

## 4.2 The company switcher

At the top of the sidebar, **Switch company** chooses which company’s assets the asset-aware pages show. **All companies** is the default and is the way back out. The choice is remembered in this browser. It does not change what a running worker is allowed to contact. That allowlist is per task, and Chapter 8 is about it.

Create companies on **Assets**, not in the switcher. The switcher only selects among companies that already exist.

## 4.3 Sidebar

The groups match the work, not the source tree.

**Overview**

| Page | Use it to |
| --- | --- |
| **Dashboard** | See active tasks, confirmed findings by severity, asset counts, whether capture is on, and token use |
| **Chat** | Talk to Auto, to the Penetration Testing agent, or to another agent you have enabled |

**Engagements**

| Page | Use it to |
| --- | --- |
| **Tasks** | Create, filter, pause, and open assessments |
| **Findings** | Triage across tasks: status, severity, verification, report stage |
| **Assets** | The shared graph, and the companies that own scope |
| **Asset Sync** | Pull inventory from a ScopeSentry instance |
| **Workspace** | Read and edit the files agents write under the data directory |

**Evidence**

| Page | Use it to |
| --- | --- |
| **Traffic** | Search captured exchanges, open one, replay it |
| **Browser** | Watch the shared browser, when that mode is enabled |
| **Tool Execution** | See commands and other tool calls that already ran |
| **LLM Recording** | Read the request and response of a model call |

**AI & Tools**

| Page | Use it to |
| --- | --- |
| **LLM** | Profiles, the active profile, failover, and the retry policy |
| **Agent** | Prompts, tools bound to a role, and run limits |
| **Skill** | The `SKILL.md` files the agents can load |
| **Tools** | Built-in tools and custom HTTP, command, or script tools |
| **MCP** | Servers whose tools you want the agents to call |

**Guardrails**

| Page | Use it to |
| --- | --- |
| **Interception Rules** | Allow, ask, and deny rules for tool calls, global |
| **Asset Interception** | Global block and allow rules for assets |
| **Approval Records** | What was asked, who decided, and how |

**Administration**

| Page | Use it to |
| --- | --- |
| **Notifications** | Push findings to email, a webhook, or a chat channel |
| **Chat bot** | Inbound Telegram, so you can approve and talk without the console |
| **Logs** | The panel log |
| **System Settings** | Capture, proxies, noise, worker concurrency, web search, experimental switches |

## 4.4 The dashboard, read once

**Active tasks** splits work into exploring, paused, and completed. Despite its label, **Confirmed findings** summarizes up to 500 loaded findings by severity across triage statuses; it does not count only those marked `confirmed`. Use **Findings** to filter by status. **Asset nodes** shows the shared graph. **Traffic exchanges** tells you whether capture is enabled. **Token usage** shows input, output, and cache reads.

If the dashboard is empty, that is a correct first view. Northwind fills it.

A posture banner can appear above the page when the target gate is off on tasks that still have block rules, or when Turbo is on. Read it. It is the console telling you that a safety switch is not in its default position. Chapter 8 explains the switches.

## 4.5 Inside a task

Open a task and the header stays put while you change tabs. The header carries the status, pause and resume, a link to the task’s workspace folder, the LLM chain, archive, and any banner about scope that still needs your approval.

| Tab | What it answers |
| --- | --- |
| **Sessions** | What the planner and each worker are saying and which tools they are calling. Where you write back to a worker |
| **Overview** | Goals, constraints, scope, the target-gate switch, Turbo, and the egress card |
| **Exploration graph** | Goals, intents, facts, and findings as a graph |
| **Broadcast** | The activity stream for this task |
| **Findings** | Findings that belong to this task |
| **Retests** | A second run against one finding |
| **Test assets** | Assets attached to this task |
| **Credentials** | Accounts you declared for authenticated testing |
| **Asset coverage** | Which in-scope assets have been touched |
| **Interception approval** | Approvals waiting on this task |
| **Report** | The rendered deliverable |

You will use **Sessions**, **Overview**, and **Interception approval** during the first run. The others earn their place in Chapters 9 through 11.

## 4.6 Two clocks

The console polls and also listens to a live activity stream. A session transcript grows while you watch it. A setting you save in **System Settings** applies as that page describes: worker concurrency applies to tasks started afterwards, the noise profile applies without a restart, and an environment variable such as the shared-browser flag applies only after the panel process is recreated. When a chapter says “restart,” it means the recreate commands in Chapter 2.

---

<!-- nav:start -->
[← 3. How the parts work together](03-how-the-parts-work-together.md) · [Contents](README.md#table-of-contents) · [5. Prepare the engagement →](05-prepare-the-engagement.md)
<!-- nav:end -->
