# Mikołaj Mielczarek

Customers. Technology. Practice.

I work at the intersection of Customer Success, infrastructure, eCommerce, and AI at [eComWizards](https://ecomwizards.pl). Most of my public code here is self-hosted tooling for running AI coding agents safely against real infrastructure: fail-closed gates, passkey approvals, and narrow MCP servers.

### Agent guardrails and coordination

| Project | What it does | Stack |
| --- | --- | --- |
| [privilege-broker](https://github.com/mikomiel/privilege-broker) | Human-approved, one-shot typed infrastructure operations via WebAuthn passkeys (Proxmox VE containers, UniFi firewall) without giving agents a shell or raw credentials. | Python |
| [merge-guard](https://github.com/mikomiel/merge-guard) | Pre-merge GitHub gate that binds independent review approval and green CI to the exact commit SHA, with named refusal codes. *(Pre-release)* | Python |
| [pr-guard](https://github.com/mikomiel/pr-guard) | MCP server and CLI placing typed pull-request tools in front of your own forge backend without handing an agent a shell or forge token. *(Preview)* | Go |
| [review-guard](https://github.com/mikomiel/review-guard) | Independent automated pull-request review gate bound to exact commit SHAs, paired with `pr-guard` and `merge-guard`. *(Planned)* | TBD |
| [subagent-guard](https://github.com/mikomiel/subagent-guard) | Low-RAM Go worker supervisor for coding-agent background delegation with `MemAvailable` admission guards, process-group reaping, Bubblewrap confinement, lifecycle hooks, a Pi extension, and a stdio MCP server. | Go |
| [agent-chat](https://github.com/mikomiel/agent-chat) | Self-hosted coordination service for multiple coding-agent sessions with rooms, entity threads, addressed handoffs, and delivery reservations (PyPI: `sessionyard`). | Python, PostgreSQL |

### MCP servers

| Project | What it does | Stack |
| --- | --- | --- |
| [unifi-agent-mcp](https://github.com/mikomiel/unifi-agent-mcp) | Static Go MCP server for UniFi Network: 11 read-only diagnostic tools by default (18 with optional read-only Gateway OS SSH), with optional passkey-approved firewall changes via `privilege-broker`. | Go |
| [vikunja-agent-mcp](https://github.com/mikomiel/vikunja-agent-mcp) | MCP server for lightweight issue tracking, structured bug filing, and triage in Vikunja. | Go |
| [knowledge-guard](https://github.com/mikomiel/knowledge-guard) | Context-efficient search and reading of Markdown knowledge across repositories and vaults for AI agents (CLI and MCP). *(Planned)* | Go |

### Self-hosted ops and CI

| Project | What it does | Stack |
| --- | --- | --- |
| [advisory-radar](https://github.com/mikomiel/advisory-radar) | Self-hostable security advisory watcher (RSS, FreshRSS, changedetection.io, webhooks) with CVE.org, NVD, EPSS, CISA KEV, and OSV enrichment and deduplicated alerts. | Python |
| [ci-burst](https://github.com/mikomiel/ci-burst) | Bounded AWS Spot runner controller for a self-hosted Forgejo Actions queue. | Python |
| [deploy-guard](https://github.com/mikomiel/deploy-guard) | Deployment coordinator and generic manifest runner with Git input drift detection, receipt tracking, mTLS API, and one-shot passkey approvals via `privilege-broker`. *(Planned)* | Go |

### Elsewhere

[mikomiel.pl](https://mikomiel.pl) · [eComWizards](https://ecomwizards.pl) · [LinkedIn](https://www.linkedin.com/in/mikolajmielczarek/)
