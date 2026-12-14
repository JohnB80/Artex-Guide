# 22. Where to read more

<!-- nav:start -->
[← 21. Glossary](21-glossary.md) · [Contents](README.md#table-of-contents)
<!-- nav:end -->

Use this chapter when a topic in the guide names a system and you want the document that goes further. Paths are from the repository root.

## 22.1 Operate the installation

| Topic | Document |
| --- | --- |
| Install, first password, images | [INSTALL.md](../INSTALL.md), [README.md](../ARTEX-README.md) |
| Podman Compose, socket, SELinux, and known gaps | [podman/README.md](../podman/README.md) |
| Startup, config precedence, backup, restore, key rotation | [docs/OPS.md](../docs/OPS.md) |
| What changed, including unreleased work | [CHANGELOG.md](../CHANGELOG.md) |
| Reporting a bug in ARTEX | [CONTRIBUTING.md](../CONTRIBUTING.md) |
| Reporting a vulnerability in ARTEX | [SECURITY.md](../SECURITY.md) |

## 22.2 How the program is put together

| Topic | Document |
| --- | --- |
| How a tool call crosses the panel, the sandbox, and the two proxies | Chapter 3 |
| Sandbox components, the egress allowlist, and which tools the worker image contains | [docs/SANDBOX.md](../docs/SANDBOX.md) |
| Package map, trust boundaries, the path from goal to finding | [docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md) |
| Why the bubblewrap note is not a backend you select | [docs/bubblewrap-backend-plan.md](../docs/bubblewrap-backend-plan.md) |
| Managed-execution scope and audit | [docs/managed-execution-scope-and-audit.md](../docs/managed-execution-scope-and-audit.md) |
| Lessons from the execution-scope work | [docs/rsi-lessons.md](../docs/rsi-lessons.md), [RSI.md](../RSI.md) |

## 22.3 Evidence and traffic

| Topic | Document |
| --- | --- |
| How a finding keeps a request and a response, and what `artex-evidence-verify` checks | [docs/vulnerability-traffic-evidence.md](../docs/vulnerability-traffic-evidence.md) |
| Rewrite rules | [docs/traffic-rewrite-rules.md](../docs/traffic-rewrite-rules.md) |
| HAR import and export | [docs/traffic-har.md](../docs/traffic-har.md) |
| SOCKS5, UDP, transparent proxy | [docs/traffic-socks5.md](../docs/traffic-socks5.md), [docs/traffic-socks5-udp.md](../docs/traffic-socks5-udp.md), [docs/traffic-transparent.md](../docs/traffic-transparent.md) |
| Tamper hooks | [docs/traffic-tamper-hooks.md](../docs/traffic-tamper-hooks.md) |
| Prompt size and context | [docs/context-telemetry.md](../docs/context-telemetry.md) |
| Stable User-Agent for defenders | [docs/scanner-user-agent.md](../docs/scanner-user-agent.md) |

## 22.4 Optional services

| Topic | Document |
| --- | --- |
| MCP servers inside task containers, including the rea image | [docs/MCP-CONTAINERS.md](../docs/MCP-CONTAINERS.md) |
| ARTEX as an MCP server for an external client | [docs/MCP_SERVER.md](../docs/MCP_SERVER.md) |
| Protocol the servers speak | The Model Context Protocol specification at modelcontextprotocol.io |
| Ghidra sidecar | [docs/ghidra.md](../docs/ghidra.md) |
| Host egress firewall (rootful, opt-in) | [egress-guard/README.md](../egress-guard/README.md) |
| Cold archives in S3 | [docs/task-archive-storage.md](../docs/task-archive-storage.md) |
| Telegram bot commands and approval buttons | [docs/chat-bridge.md](../docs/chat-bridge.md) |
| Wordlists baked into the image | [wordlists/README.md](../wordlists/README.md) |
| ATT&CK, WSTG, and CWE identifiers baked into the binary | [knowledge/README.md](../knowledge/README.md) |
| ScopeSentry, the external scanner the sync page talks to | The ScopeSentry project documentation |

Container engines: Docker’s documentation for Compose, and Podman’s documentation for `podman compose`, sockets, and rootless port mapping. PostgreSQL’s documentation for users, SSL modes, and backups if you run a database outside the bundled container. Your model provider’s documentation for base URLs, keys, and content-policy refusals.

## 22.5 Skills

Each skill’s procedure stays in its file. Chapter 13 is the index.

| Skill | File |
| --- | --- |
| `api-recon` | [skills/api-recon/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/api-recon/SKILL.md) |
| `api-security` | [skills/api-security/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/api-security/SKILL.md) |
| `bbot-recon` | [skills/bbot-recon/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/bbot-recon/SKILL.md) |
| `codeaudit` | [skills/codeaudit/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/codeaudit/SKILL.md) |
| `edr-bypass-re` | [skills/edr-bypass-re/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/edr-bypass-re/SKILL.md) |
| `finding-evidence` | [skills/finding-evidence/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/finding-evidence/SKILL.md) |
| `ghidra` | [skills/ghidra/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/ghidra/SKILL.md) |
| `gsc-sast` | [skills/gsc-sast/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/gsc-sast/SKILL.md) |
| `nuclei-scan` | [skills/nuclei-scan/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/nuclei-scan/SKILL.md) |
| `patch-diff` | [skills/patch-diff/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/patch-diff/SKILL.md) |
| `playwright-cli` | [skills/playwright-cli/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/playwright-cli/SKILL.md) |
| `rea` | [skills/rea/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/rea/SKILL.md) |
| `scopesentry` | [skills/scopesentry/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/scopesentry/SKILL.md) |
| `third-party-code-review` | [skills/third-party-code-review/SKILL.md](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/skills/third-party-code-review/SKILL.md) |

## 22.6 Other documents, and who they are for

For install steps, use the deployment documents in section 22.1. Benchmark notes in `docs/XBOW_BENCHMARK.md` and the audit writeups under `docs/` are for people changing the product. The operator path is the [guide’s table of contents](README.md#table-of-contents).

---

<!-- nav:start -->
[← 21. Glossary](21-glossary.md) · [Contents](README.md#table-of-contents)
<!-- nav:end -->
