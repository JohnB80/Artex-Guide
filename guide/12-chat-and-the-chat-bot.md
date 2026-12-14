# 12. Chat and the chat bot

<!-- nav:start -->
[← 11. Assets, coverage, and sync](11-assets-coverage-and-sync.md) · [Contents](README.md#table-of-contents) · [13. Agents, skills, and tools →](13-agents-skills-and-tools.md)
<!-- nav:end -->

This chapter covers the two ways to talk to ARTEX besides a task’s **Sessions** tab: the **Chat** page, and the Telegram bot. Notifications, which push findings outward, are Chapter 16. They work without the bot.

## 12.1 The Chat page

**Chat** is a list of conversations. Each conversation has an agent and, optionally, a model profile. Create a conversation, pick the agent, and type. Enter sends, unless you changed **Chat input send key binding** under **System Settings**.

`@` mentions records the product knows about (a task, a finding, and the other mention types the picker offers) so the message points at them instead of describing them.

**Upload** on a conversation stores files under that conversation’s work directory and the agent can read them.

**Stop** cancels the reply in progress.

Two built-in agents are meant to be driven from this page.

**Auto** manages the platform. It can create and inspect tasks, pause them, work with assets, and create or modify skills, custom tools, and MCP servers. Those persistent changes still wait for your approval (Chapter 8), including when the task you are discussing has Turbo on. Auto is the right agent when you want a sentence to do what you would otherwise click, and you are willing to approve the tool call.

**Penetration Testing** is built to walk an assessment alone in one conversation: plan, execute, verify, wrap up. It is a different shape from the Northwind task, which has a planner, workers, and a graph you can open.

**Still in development — execution from Chat.** In the default required sandbox, a standalone chat has no task worker, so there is nowhere for this agent’s shell to run. Its Bash calls are refused with a message that says so, and ARTEX does not fall back to running them on the panel. The changelog and [docs/SANDBOX.md](../docs/SANDBOX.md) record this (#805). The only exception in the sandbox is a finding retest, which gets its own worker (Chapter 9). With `ARTEX_SANDBOX=off` the agent runs commands with the panel’s local executor, which is the degraded mode Chapter 3 describes.

By default this agent is not bound to the task-creation tool. **Auto** is. For work that needs a worker, ask Auto to create a task, or create the task yourself as in Chapter 6, and run the engagement there. Egress for that task comes from operator-approved scope on the task itself (Chapter 8). A task that Auto creates does not inherit company approval just because Auto could see the company.

You can create further agents (Chapter 13) and select them here. Visibility controls which agents appear in the picker.

The conversation list can be renamed, given a different profile, or deleted. Deleting a conversation removes its transcript from the console. It does not delete a task that conversation created. Delete the task on **Tasks** if that is what you intend.

## 12.2 Side questions and task chat

A running task also has a chat channel: status at `GET /api/tasks/{id}/chat/status`, stop at `POST /api/tasks/{id}/chat/stop`. In the console this is the Main agent surface on the task, described in Chapter 7. Side questions are the worker’s “I need a human” pause. Answer them. The intent does not continue while the question is open, until the hold expires.

## 12.3 The chat bot

**Administration → Chat bot** connects Telegram so a chat can run a short command set and can carry approval buttons.

The chat bridge and notification channels block protected management-network destinations by default. Their policy is separate from task scope. See [SECURITY.md](../SECURITY.md#management-network-destinations).

The page in [docs/chat-bridge.md](../docs/chat-bridge.md) is the full reference. The operator sequence is:

1. Create a bot with BotFather and copy the token. Use a bot ARTEX alone will poll. A token already used by another poller fails with a conflict.
2. Open **Administration → Chat bot**, paste the token, turn the bot on, and save. **Test connection** asks Telegram which bot the token belongs to. It does not send a chat message. The status card shows **Online** and the username once polling starts.
3. With the allowlist empty, the bot serves nobody. From the chat you want, send any message. The refusal names the chat id.
4. Add that chat id to **Allowed chat IDs** and save.
5. In a group, also add each person’s user id to **Allowed user IDs**. Someone who is not listed is refused, and the refusal names their user id. The user list belongs to the bot, not to one group.
6. Send `/help`, then `/tasks`, then `/task <id>` to pin the task that chat works on.

| Command | What it does |
| --- | --- |
| `/tasks` | The ten most recent tasks, pinned first, with status and finding counts |
| `/task <id>` | Select the task this chat works on. Without an id, show the current selection |
| `/pause [id]` | Pause, the same action as the header button |
| `/resume [id]` | Resume. The task may queue if worker concurrency is full |
| `/findings [id]` | Counts and the ten most severe findings: title, severity, status |
| `/whoami` | This chat’s id and your user id |
| `/help` | The command list |

Approval buttons on a message are one-time. A double tap cannot approve twice. A group sees the approvals of its own bridge. If a member is removed, the chat is unlisted, or the bridge is disabled while a batch is queued, the button stops working. The handler re-reads the bridge before it spends the button.

**Still in development.** The route comment and the bridge document describe Telegram as the first transport. Other inbound chat products are not a console choice in this tree. Outbound Slack and the other notification channels are Chapter 16. They do not accept commands.

The bot is an operator surface with the same power as the account you connected. Keep the allowlists tight. A chat id you add can pause tasks and decide approvals for the tasks that bridge is allowed to see.

---

<!-- nav:start -->
[← 11. Assets, coverage, and sync](11-assets-coverage-and-sync.md) · [Contents](README.md#table-of-contents) · [13. Agents, skills, and tools →](13-agents-skills-and-tools.md)
<!-- nav:end -->
