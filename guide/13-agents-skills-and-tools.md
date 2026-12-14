# 13. Agents, skills, and tools

<!-- nav:start -->
[← 12. Chat and the chat bot](12-chat-and-the-chat-bot.md) · [Contents](README.md#table-of-contents) · [14. MCP →](14-mcp.md)
<!-- nav:end -->

This chapter is how you change the way agents behave: prompts, the skill files they may load, and the tools they may call. Northwind ran on the defaults. Change a default when you have seen it mis-fire, and keep the previous prompt version so you can return.

## 13.1 Agents

Open **AI & Tools → Agent**. The built-in rows are Goal Decomposer, Planner, Main, Worker, Auto, and Penetration Testing. Retester is created for retest runs. Built-in agents stay in the product. You can edit their prompts. You can add your own agents for **Chat**.

Open an agent for:

| Section | What you change |
| --- | --- |
| Prompt | The instructions for that role. Saving creates a version. **Reset** restores the built-in text. History keeps the previous text |
| Wrap-up | The text used when a run must finish early, including the task-timeout wrap-up. Each has its own reset |
| Config | Model behavior for that agent, including whether it follows the task profile. A fixed Worker model overrides task-level rotation. Leave Worker following the task if you use rotation |
| Tools | Which catalog tools this agent may call |
| Triggers | Conditions that start work. Read the existing rows before you add one |
| Variables | Names the prompt may interpolate, with an example. The preview control renders a prompt against sample values |
| Visibility | Whether the agent appears in the chat picker |
| Run limits | How long a run may last. The seed default for a new agent is 1200 seconds unless the row says otherwise |

Interactive shell is a per-agent switch. The stored default is on for the planner, the worker, and Penetration Testing, and off for the other built-in agents. The toggle sticks if you turn it off. A later upgrade does not force it back on.

In the default sandbox the stored switch is not enough. The interactive shell tools (`shell_open`, `shell_send`, and the rest of that family) attach to an agent only when the process has `ARTEX_SANDBOX_INTERACTIVE_SHELL` set to `1`, `true`, `on`, or `yes`, and they never attach to the planner. The variable is off by default. With it on, the session runs in the task’s worker under the same egress limits. Bash-only argv rules and the built-in “Pipe into a shell” rule do not inspect what `shell_send` types, so leave the variable unset unless you need interactive sessions and have reviewed Chapter 15. With the sandbox off, the per-agent switch alone decides. Chapter 17 lists the variable.

Edit the worker prompt when you have an engagement-wide rule the goal text is the wrong place for (a required evidence standard, a naming scheme for facts). Edit the planner prompt when it is systematically emitting intents you then cancel. Prefer a task constraint (Chapter 7) when the rule is one engagement. A prompt change affects every later task.

Prompt versions are the rollback. If a change makes runs worse, select the previous version. There is no separate “undo” beyond that history.

**Still in development — harness self-modification.** Nothing in the console rewrites prompts from task results on its own. The contract for a future loop that would propose prompt edits, and the reasons it is not built, are in [RSI.md](../RSI.md). Lesson extraction from closed tasks can run in shadow or inject mode. Chapter 19. Leave it off while you are learning the defaults.

## 13.2 Skills

Open **AI & Tools → Skill**. A skill is a directory with a `SKILL.md`. The panel loads them from the skill directory (`ARTEX_SKILL_DIR`, or `skills/` beside the installation). You can create a skill, upload one, edit its files, and delete one. Visibility per agent decides which roles may load it. A missing-skill list shows names a run tried to invoke that are not on disk. Usage shows recent invocations of one skill.

Enabling a skill gives the agent a procedure. It does not waive scope, the target gate, or interception. Skills that tell the agent to fetch or run code it did not write still hit the third-party-code approval.

The table is the purpose of each skill shipped in this tree, when to leave it available, and the file to open when you want the agent’s procedure. This guide does not copy those procedures.

| Skill | Enable it when | File |
| --- | --- | --- |
| `api-recon` | The engagement needs a map of a site’s API paths, methods, parameters, and the UI that calls them, and the authorization stops short of attacking those endpoints | [skills/api-recon/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/api-recon/SKILL.md) |
| `api-security` | The engagement authorizes testing a mapped API (access control, tokens, GraphQL, input handling, business rules) and you want findings held to a reproducible request | [skills/api-security/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/api-security/SKILL.md) |
| `bbot-recon` | You want breadth-first discovery (names, archived URLs, parameters) under the program’s rules for passive versus active scanning | [skills/bbot-recon/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/bbot-recon/SKILL.md) |
| `codeaudit` | You have source you are allowed to review, and the task is a white-box pass over that source | [skills/codeaudit/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/codeaudit/SKILL.md) |
| `edr-bypass-re` | The authorization is an isolated lab evaluation of what an endpoint product monitors. The task container is Linux. The skill’s own file says the work needs a Windows lab you are allowed to use, and to stop if that lab is not there | [skills/edr-bypass-re/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/edr-bypass-re/SKILL.md) |
| `finding-evidence` | Almost every assessment. It tells the agent how to record facts and how to bind a finding to captured traffic | [skills/finding-evidence/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/finding-evidence/SKILL.md) |
| `ghidra` | A task has a native binary and the Ghidra sidecar is configured. Analysis only. The file is not executed | [skills/ghidra/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/ghidra/SKILL.md) |
| `gsc-sast` | A GSC scanner is deployed and connected over MCP, and the task may scan source it is allowed to read | [skills/gsc-sast/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/gsc-sast/SKILL.md) |
| `nuclei-scan` | The authorization allows template detection. Treat matches as leads until they are reproduced and bound to traffic | [skills/nuclei-scan/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/nuclei-scan/SKILL.md) |
| `patch-diff` | You are comparing a vendor fix with the unpatched build in a lab you control, to explain the bug the fix closed | [skills/patch-diff/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/patch-diff/SKILL.md) |
| `playwright-cli` | An agent should drive a browser from the command line. Subject to scope and to the shared-browser limits in Chapter 10 | [skills/playwright-cli/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/playwright-cli/SKILL.md) |
| `rea` | An agent should do static analysis of a compiled or packaged file through the rea MCP server. The server runs on the host. Paths in the skill have to be the host path of the bind mount | [skills/rea/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/rea/SKILL.md) |
| `scopesentry` | An agent should operate a ScopeSentry instance through MCP. Distinct from the **Asset Sync** page, which only imports inventory | [skills/scopesentry/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/scopesentry/SKILL.md) |
| `third-party-code-review` | Always leave this available. It is the instruction that matches the approval gate on code the agent did not write | [skills/third-party-code-review/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/third-party-code-review/SKILL.md) |

`GET /api/skill-gaps` lists skills runs have missed. That list is a backlog, not an automatic install. Read it when workers keep naming a skill you do not ship.

A skill you add is a directory the panel will trust as instructions. Review it the way you review any other procedure you give an operator, then save it. Uploading a skill does not execute it. A later run loads it if the agent is allowed to see it.

## 13.3 Tools

Open **AI & Tools → Tools**.

Built-in tools have a key and a handler in code. You can edit the description and the parameter text the model sees, and you can reset a tool to the shipped text. You cannot swap the handler from the console.

Custom tools are yours. Kinds include HTTP, command, and script. An agent’s request to create or change one requires operator approval even in Turbo. Your own console edits take effect when you save them.

For an HTTP custom tool, a saved header or body is treated as a secret-bearing value. The URL template then needs a fixed scheme, host, and port, and a redirect to another origin is refused. A Python custom tool runs with the working directory kept off the module search path, so a file the agent wrote cannot impersonate a standard library module. The interpreter is the one **System Settings** detected under **Custom scripts · Python interpreter**. Use **Re-detect** after you change the image.

The **Test** action on a custom tool runs it under the same class of checks as a real call where those checks apply. A test that fails is the tool’s configuration. Fix it before you bind the tool to an agent.

Per-agent binding is on the agent page. A tool that is unbound is not offered to that role. The worker is the role that should hold execution tools. The planner should hold the tools that add intents and read the graph. If a planner session starts running commands you meant for workers, look at its tool list before you rewrite the prompt.

## 13.4 Web search

Web search is off until **System Settings** turns the master switch on. Sources on that card include DuckDuckGo, Brave, Tavily, Keenable, and DeepSeek’s official search. Brave and Tavily need keys, stored sealed. Keenable can be used without a key. An optional egress proxy on the card is for search traffic only.

With the master switch on, each agent config can still leave search disabled. Turn it on for the planner when an engagement depends on vendor advisories. Leave it off when the authorization forbids third-party queries about the target. A search query leaves the host. It is not covered by the task’s egress proxy.

The test button on the card runs one query and reports the count. Use it after you save a key.

---

<!-- nav:start -->
[← 12. Chat and the chat bot](12-chat-and-the-chat-bot.md) · [Contents](README.md#table-of-contents) · [14. MCP →](14-mcp.md)
<!-- nav:end -->
