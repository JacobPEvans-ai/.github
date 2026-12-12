# JacobPEvans-ai 🤖

**Promptly getting agents in order.** Tools for coding-agent workflows, from
plugins to permissions and evals.

<p align="center">
  <a href="https://docs.jacobpevans.com"><img src="https://img.shields.io/badge/docs-docs.jacobpevans.com-4FB3A9?style=flat-square" alt="Documentation" /></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/license-Apache--2.0-2F7E78?style=flat-square" alt="Apache-2.0" /></a>
  <a href="https://www.conventionalcommits.org"><img src="https://img.shields.io/badge/commits-Conventional-E06B4A?style=flat-square" alt="Conventional Commits" /></a>
</p>

## What lives here

- Agent setup:
[`plugins`](https://github.com/JacobPEvans-ai/claude-code-plugins),
[`guidance`](https://github.com/JacobPEvans-ai/ai-assistant-instructions), and
[`permissions`](https://github.com/JacobPEvans-ai/ai-cli-permissions).

- Repeatable evaluation:
  [`prompt evals`](https://github.com/JacobPEvans-ai/llm-prompt-evals) and
  [`tau2 bench`](https://github.com/JacobPEvans-ai/tau2-bench).

- Local model benchmarking:
  [`MLX benchmarks`](https://github.com/JacobPEvans-ai/mlx-benchmarks).

The full table below is regenerated every week from each repository's own
description and topics, so it never goes stale. (It also never takes a day
off.)

<!-- org-index:start -->
## Repositories

### ai

| Repository | Description |
| --- | --- |
| [claude-code-plugins](https://github.com/JacobPEvans-ai/claude-code-plugins) | Claude Code plugins for agent skills, automation, and development workflows. |
| [llm-prompt-evals](https://github.com/JacobPEvans-ai/llm-prompt-evals) | Evaluation harness for comparing large language model prompts against repeatable test cases. |
| [tau2-bench](https://github.com/JacobPEvans-ai/tau2-bench) | tau2-bench fork: adds CLI flags for pinning every model role. |

### governance

| Repository | Description |
| --- | --- |
| [merge-flow-fixture](https://github.com/JacobPEvans-ai/merge-flow-fixture) | Tests merge queues, workflow lanes, and post-merge checks. |
| [merge-flow-fixture-consumer](https://github.com/JacobPEvans-ai/merge-flow-fixture-consumer) | Tests commit pins and topic branch use across repositories. |
| [pr-automation-fixture](https://github.com/JacobPEvans-ai/pr-automation-fixture) | A test fixture for pull request automation. |

### mlx

| Repository | Description |
| --- | --- |
| [mlx-benchmarks](https://github.com/JacobPEvans-ai/mlx-benchmarks) | Reproducible benchmarks for MLX and locally hosted language models on Apple Silicon. |

### Other

| Repository | Description |
| --- | --- |
| [ai-agents](https://github.com/JacobPEvans-ai/ai-agents) | Source-of-truth agent skills and instructions, generated for multiple AI coding agents |
| [ai-assistant-instructions](https://github.com/JacobPEvans-ai/ai-assistant-instructions) | A comprehensive, vendor-agnostic framework for consistent AI-assisted development workflows - standardized instructions and commands that work seamlessly across Claude, Gemini, Copilot, and local AI models. |
| [ai-cli-permissions](https://github.com/JacobPEvans-ai/ai-cli-permissions) | Tool-agnostic command permission policy for AI coding CLIs — one dataset, JSON Schema validated, rendered per tool |

### profile

| Repository | Description |
| --- | --- |
| [.agents](https://github.com/JacobPEvans-ai/.agents) | Reusable agent skills and guidance for consistent software work across AI coding tools. |
| [.github](https://github.com/JacobPEvans-ai/.github) | Organization profile and community defaults for AI-assisted software development. |

## Archived repositories (0)

_No archived repositories._ <!-- org-index:end -->

## How to use it

Install plugins or marketplace entries by following the instructions in each
repository’s README. Each project README describes its own setup.

Every repository releases with
[release-please](https://github.com/googleapis/release-please). Pin the moving
major tag `v0` to get fixes and features as they land; pin an exact `vX.Y.Z`
tag when you need the same bytes forever.

## Contributing

Issues and pull requests are welcome. Use
[Conventional Commits](https://www.conventionalcommits.org), sign your
commits, and let CI finish before asking for review: every pull request is
linted, tested and reviewed by more than one model before a human signs off.
Found a security problem? Follow
[`SECURITY.md`](https://github.com/JacobPEvans/.github/blob/main/SECURITY.md)
instead of opening an issue.

## The family 👪

| Organization | What it holds |
| --- | --- |
| [JacobPEvans](https://github.com/JacobPEvans) | The front door: shared workflows, org defaults, docs. Commit on in. |
| [JacobPEvans-ai](https://github.com/JacobPEvans-ai) | AI coding-agent tooling, plugins and evals. The robots' workshop. |
| [jpe-ansible](https://github.com/jpe-ansible) | Ansible collections. Playbooks, not play-by-ear. |
| [jpe-opentofu](https://github.com/jpe-opentofu) | OpenTofu and Terraform modules and stacks. Plan twice, apply once. |
| [jpe-nix](https://github.com/jpe-nix) | Composable Nix flakes. Upstream defaults, your choices. |
| [jpe-splunk](https://github.com/jpe-splunk) | Splunk apps and configuration. A well-organized dump. |
| [jpe-cribl](https://github.com/jpe-cribl) | Cribl Stream and Edge packs. Nobody gets Cribl'd. |
| [jpe-siem-observability](https://github.com/jpe-siem-observability) | Dashboards, alert rules and wall displays. We watch the watchers. |
| [jpe-openbao-plugin-secrets](https://github.com/jpe-openbao-plugin-secrets) | OpenBao secrets-engine plugins. Keeping secrets is our Bao-nus. |

Architecture, decisions and how the pieces connect:
[docs.jacobpevans.com](https://docs.jacobpevans.com).

## License

[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) unless a repository
says otherwise.
