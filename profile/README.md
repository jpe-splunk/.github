# jpe-splunk 📊

**A well-organized dump.** Splunk apps and configuration for useful workflows.

<p align="center">
  <a href="https://docs.jacobpevans.com"><img src="https://img.shields.io/badge/docs-docs.jacobpevans.com-4FB3A9?style=flat-square" alt="Documentation" /></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/license-Apache--2.0-2F7E78?style=flat-square" alt="Apache-2.0" /></a>
  <a href="https://www.conventionalcommits.org"><img src="https://img.shields.io/badge/commits-Conventional-E06B4A?style=flat-square" alt="Conventional Commits" /></a>
</p>

## What lives here

- Apps for AI services: [Dify](https://github.com/jpe-splunk/Jacobs_App_for_Dify), [LiteLLM](https://github.com/jpe-splunk/Jacobs_App_for_LiteLLM), and [vLLM](https://github.com/jpe-splunk/Jacobs_App_for_vLLM).
- Operational dashboards and alerts: [Proxmox](https://github.com/jpe-splunk/Jacobs_App_for_Proxmox), [OpenBao](https://github.com/jpe-splunk/Jacobs_App_for_OpenBao), and [shared alerts](https://github.com/jpe-splunk/Jacobs_Alerts_for_Homelab).
- Configuration and telemetry tools: [Splunk Cloud settings](https://github.com/jpe-splunk/splunk-acs-config) and [telemetry flow](https://github.com/jpe-splunk/Jacobs_Telemetry_Flow_App).

The full table below is regenerated every week from each repository's own
description and topics, so it never goes stale. (It also never takes a day off.)

<!-- org-index:start -->
## Repositories

### ai

| Repository | Description |
| --- | --- |
| [Jacobs_App_for_Dify](https://github.com/jpe-splunk/Jacobs_App_for_Dify) | Splunk app: explores Dify activity through dashboards, searches, and alerts. |

### homelab

| Repository | Description |
| --- | --- |
| [Jacobs_Alerts_for_Homelab](https://github.com/jpe-splunk/Jacobs_Alerts_for_Homelab) | Splunk app: provides shared alerts and KPI dashboards for homelab operations. |

### Other

| Repository | Description |
| --- | --- |
| [Jacobs_App_for_LiteLLM](https://github.com/jpe-splunk/Jacobs_App_for_LiteLLM) | Splunk app for LiteLLM router searches and alerts. |
| [Jacobs_App_for_OpenBao](https://github.com/jpe-splunk/Jacobs_App_for_OpenBao) | Splunk app for OpenBao searches and alerts. |
| [Jacobs_App_for_Proxmox](https://github.com/jpe-splunk/Jacobs_App_for_Proxmox) | Splunk app for Proxmox searches and alerts. |
| [Jacobs_App_for_vLLM](https://github.com/jpe-splunk/Jacobs_App_for_vLLM) | Splunk app for vLLM serving. |
| [Jacobs_Telemetry_Flow_App](https://github.com/jpe-splunk/Jacobs_Telemetry_Flow_App) | Splunk app for the Cribl telemetry flow. |
| [splunk-acs-config](https://github.com/jpe-splunk/splunk-acs-config) | Pull, document, compare and push Splunk Cloud ACS settings (indexes, HEC tokens, allowlists, roles) as JSON files |

### profile

| Repository | Description |
| --- | --- |
| [.agents](https://github.com/jpe-splunk/.agents) | Reusable agent skills for authoring and maintaining Splunk apps and workflows. |
| [.github](https://github.com/jpe-splunk/.github) | Organization profile and community defaults for Splunk app and observability projects. |

## Archived repositories (0)

_No archived repositories._
<!-- org-index:end -->

## How to use it

Download a release package from the repo's Releases and install it like any Splunk app.

Every repository releases with [release-please](https://github.com/googleapis/release-please).
Pin the moving major tag `v0` to get fixes and features as they land; pin an exact
`vX.Y.Z` tag when you need the same bytes forever.

## Contributing

Issues and pull requests are welcome. Use [Conventional Commits](https://www.conventionalcommits.org),
sign your commits, and let CI finish before asking for review: every pull request is
linted, tested and reviewed by more than one model before a human signs off.
Found a security problem? Follow [`SECURITY.md`](https://github.com/JacobPEvans/.github/blob/main/SECURITY.md)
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

Architecture, decisions and how the pieces connect: [docs.jacobpevans.com](https://docs.jacobpevans.com).

## License

[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) unless a repository says otherwise.
