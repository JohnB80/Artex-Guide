# 5. Prepare the engagement

<!-- nav:start -->
[← 4. The console](04-the-console.md) · [Contents](README.md#table-of-contents) · [6. Create and start the task →](06-create-and-start-the-task.md)
<!-- nav:end -->

This chapter builds the three things a task needs before you click **Create**: a model profile, a company whose scope is the lab you are allowed to test, and traffic capture. The running example starts here. Keep the names if you are following along on a lab you control, or replace `lab.northwind.example` with your authorized host and keep the same shape.

## 5.1 The running example

Northwind Analytics has asked you to assess one lab application.

| Item | Value |
| --- | --- |
| Company | Northwind Analytics |
| In-scope host | `lab.northwind.example` |
| Authorization | You operate this lab, or you hold a written permission that names this host and no other |
| Out of scope | Every other name, including the company’s marketing site, mail, and anything the agent discovers and you have not approved |
| Impact | Read and confirm. Do not change or delete data. Stop and ask before an action that would |

The goal you will type in the next chapter is narrow on purpose. A first task that asks for “full compromise” is a poor way to learn the console, and it is a poor fit for a lab whose authorization is “look, don’t break.”

If `lab.northwind.example` is not a host you run, do not point a task at it. Pick the host your authorization names. The rest of the procedure is identical.

## 5.2 Add a model profile

Open **AI & Tools → LLM**.

You need at least one profile the panel can call. The form is the same shape for every provider. What changes is the format and the base URL.

| Format | Base URL you type | Key |
| --- | --- | --- |
| Anthropic | The host with no `/v1` suffix, for example `https://api.anthropic.com`. ARTEX appends the messages path | The provider key |
| OpenAI, or any OpenAI-compatible gateway | The `/v1` root, for example `https://api.openai.com/v1` | The gateway key |
| Custom OpenAI-compatible | Same as OpenAI. The preset is a label in the form. It does not add a vendor host | The gateway key |
| Ollama | Empty uses `http://127.0.0.1:11434/v1`. A key is not required | None |
| OpenAI Responses | An OpenAI-style `/v1` root. The default model name in this tree, when you set none, is `gpt-6.2-sol` | The provider key |
| Bedrock gateway | The gateway base, for example `https://gateway.example.com/bedrock`, plus the full model id and a bearer token | Bearer token. Direct AWS SigV4 is not supported |

After you paste a key, use the refresh control beside the model field. ARTEX calls the provider’s model list and you pick a model. The Bedrock gateway format has no model list. Type the model id.

**Test the connection** before you leave the page. Private model endpoints generally require an exact `host:port` entry in `ARTEX_LLM_PRIVATE_ENDPOINTS`. The built-in Ollama endpoint at `127.0.0.1:11434` is an exception. Cloud metadata and link-local addresses are refused even if listed. From a container, `127.0.0.1` is the container itself; use the model address reachable from the panel. After an environment change, recreate the panel (Chapter 2) and test again.

Saving a profile stores the key sealed in PostgreSQL. The form will not show it again. Leaving the key field blank on a later edit keeps the stored key. Changing the URL of a Bedrock gateway profile requires you to enter the token again, so a saved token cannot be sent to a different host by an edit of the URL alone.

A new profile is not the active one until you click **Set as active** on its card. The active profile is what a task uses when its own chain is empty. Northwind will name the profile on the task anyway. Set it active so Chat and any task you create without a chain have a model.

**You should see** the profile in the list, a successful connection test, and a model name filled in.

Two profiles are worth having once the first task has run: a primary and a backup. Chapter 6 shows the chain and the rotation switch. You can add the second profile later. Worker rotation wants the concurrent worker count at 2 or more. The default in **System Settings** is 3, so a single-profile first task does not need a change there.

### If the provider refuses the prompt

A content-policy refusal is different from a connection failure. Check the provider error in the session or **LLM Recording** if enabled. A policy refusal alone does not mean the profile is unhealthy. Review the request against the provider’s usage policy.

## 5.3 Create the company and its scope

Open **Assets** and click **Add company**.

| Field | What to enter |
| --- | --- |
| **Company name** | `Northwind Analytics`. The name must be unique |
| **Asset scope** | One entry per line. For this engagement, one line: `lab.northwind.example` |

The scope box classifies each line. A hostname becomes a domain. An address becomes an IP. A prefix becomes a CIDR. Lines it cannot classify are shown as errors, and **Save** stays disabled until they are fixed. The placeholder in the form shows the shapes it accepts, including an ICP filing number and a company keyword. Keywords are hints for the agent. They do not pull assets into the company by themselves.

Save.

**You should see** Northwind Analytics in the company list, with one domain in its scope. The sidebar switcher can now select it. Leave the switcher on **All companies** until you want the asset pages narrowed. The task you create next stores its own link to the company.

Scope you type in this sheet is operator scope. That distinction matters in Chapter 8. Operator-approved company scope is what a sandboxed worker is allowed to reach after you link the company to a task. Scope the agent adds later is inventory until you approve it.

Edit the scope from the same company when the authorization changes. The edit dialog asks for a reason. Write one. It is the audit note for why the allowlist moved.

## 5.4 Turn traffic capture on

Open **System Settings**. On the **Traffic capture** card, turn capture on.

The dashboard’s capture card shows the current setting. **Traffic** shows the exchanges actually stored. **Task egress** records worker connection decisions independently. Worker capture depends on the build and backend (Chapter 2). Scope-checked HTTP enrichment uses a separate path (Chapter 3).

**Automatic agent traffic binding** is a separate switch on the same page. On, agents attach traffic to what they record, and token use goes up. Off, an agent can still bind traffic itself. For Northwind, turn capture on and leave automatic binding at its current value the first time. You can enable it once you have seen a finding and want the binding step to happen without a nudge.

**Global proxy** on this page is an upstream proxy for target traffic, distinct from the recording proxy. Leave it empty for a lab on a network the worker can reach through the egress proxy. If your lab is only reachable through an HTTP, HTTPS, or SOCKS5 proxy, set it here and use **Test connection**. Credentials in the URL are stored sealed and shown masked.

## 5.5 Set the noise profile for a lab

On the same settings page, the **Target noise** card chooses how fast ARTEX’s own HTTP clients talk to a host.

| Profile | When to use it |
| --- | --- |
| **Off** | A local lab where rate is irrelevant. This is the default |
| **Quiet** | A shared or production-authorized target that asked for a low rate |
| **Balanced** | A normal external assessment with a stated rate limit around a few requests a second |
| **Aggressive** | A lab or an authorization that allows a higher rate |

The card shows the last minute’s per-host counters after a profile other than **Off** has seen traffic. Saving applies immediately. It overrides the `ARTEX_NOISE_PROFILE` environment variable.

For Northwind on a local lab, **Off** is a reasonable start. If the lab is a shared service, choose **Quiet** before you create the task. Scanners that ignore the proxy are not paced by this card. The profile also adds a prompt block that tells the agents the rate they were given.

## 5.6 Decide the worker count

**Work concurrency · worker agent count** is the number of workers a task may run at once. The default is 3. It applies to tasks started after you save.

For the first Northwind task, leave it at 3 if you want the product’s normal parallelism, or set it to 1 if you want to read a single session without interleaved tool calls. One is a learning setting. Raise it when you care about speed.

## 5.7 What you can ignore until later

Web search, the Python interpreter path, noa compaction, and the chat send-key are on this page and are covered in Chapter 16 and Chapter 17. None of them block the first task.

You now have a model, a company, a single in-scope host, and capture. The next chapter creates the task.

---

<!-- nav:start -->
[← 4. The console](04-the-console.md) · [Contents](README.md#table-of-contents) · [6. Create and start the task →](06-create-and-start-the-task.md)
<!-- nav:end -->
