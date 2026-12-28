# jpe-splunk

Splunk apps and configuration for searches, dashboards, alerts, and settings.

Documentation: [docs.jacobpevans.com](https://docs.jacobpevans.com).

<!-- org-index:start -->

## Groups

Every repository, state, deployment, secret, dashboard, alert and page belongs to exactly one of these groups.
The list has [one source](https://github.com/jpe-ansible/homelab-contracts/blob/v5/schemas/groups-v1.json).

| Group | What belongs to it | Here |
| --- | --- | --- |
| [Proxmox](https://github.com/topics/group-proxmox) | Proxmox nodes, their hardware, guest images and templates, and remote consoles | 0 |
| [Networking](https://github.com/topics/group-networking) | Switches, access points, routing, name service, web entrances and mail relay | 0 |
| [Security](https://github.com/topics/group-security) | The secret store, sign-in, certificates, and who may read or change what | 0 |
| [Database](https://github.com/topics/group-database) | Shared database clusters, key-value stores and vector stores | 0 |
| [Storage](https://github.com/topics/group-storage) | Pools and drives, object storage, backup servers and archives | 0 |
| [CI/CD](https://github.com/topics/group-cicd) | GitHub settings, shared workflows, runners, deployment tools, registries and caches | 1 |
| [Observability](https://github.com/topics/group-observability) | Logs, metrics, traces, alerts, status pages and dashboards | 8 |
| [Productivity](https://github.com/topics/group-productivity) | Apps that track work, incidents and things, home pages and notifications | 0 |
| [LLM](https://github.com/topics/group-llm) | What runs a language model or leads to one: serving, router, gateways, chat, evals | 0 |
| [Hermes](https://github.com/topics/group-hermes) | Hermes agents, their web page and their memory | 0 |
| [Agents](https://github.com/topics/group-agents) | Coding agents, their sandboxes, instructions, skills and plugins | 1 |
| [Automation](https://github.com/topics/group-automation) | Workflow builders such as n8n, and what reads documents and web pages for them | 0 |
| [Media](https://github.com/topics/group-media) | Film, music, books and photos | 0 |
| [Smart home](https://github.com/topics/group-smarthome) | Home automation, voice, lights and printing | 0 |
| [Business](https://github.com/topics/group-business) | Apps that run a business, such as customer records and trading | 0 |
| [Workstation](https://github.com/topics/group-workstation) | Macs, Windows desktops and their Nix configuration | 0 |

## Repositories

### CI/CD

- [.github](https://github.com/jpe-splunk/.github): Organization profile and community defaults for Splunk app and observability projects. (topics: ci-cd,
  cicd, community, community-health-files, devops, organization-defaults, splunk, splunk-app)

### Observability

- [Jacobs_Alerts_for_Homelab](https://github.com/jpe-splunk/Jacobs_Alerts_for_Homelab): Splunk app: provides shared alerts and KPI dashboards for homelab
  operations. (topics: alerting, dashboards, homelab, monitoring, observability, splunk, splunk-app)
- [Jacobs_App_for_Dify](https://github.com/jpe-splunk/Jacobs_App_for_Dify): Splunk app: explores Dify activity through dashboards, searches, and alerts.
  (topics: analytics, dashboards, dify, monitoring, observability, splunk, splunk-app)
- [Jacobs_App_for_LiteLLM](https://github.com/jpe-splunk/Jacobs_App_for_LiteLLM): Splunk app for LiteLLM router searches and alerts. (topics: litellm,
  monitoring, observability, splunk, splunk-app)
- [Jacobs_App_for_OpenBao](https://github.com/jpe-splunk/Jacobs_App_for_OpenBao): Splunk app for OpenBao searches and alerts. (topics: monitoring,
  observability, openbao, splunk, splunk-app)
- [Jacobs_App_for_Proxmox](https://github.com/jpe-splunk/Jacobs_App_for_Proxmox): Splunk app for Proxmox searches and alerts. (topics: monitoring,
  observability, proxmox, splunk, splunk-app)
- [Jacobs_App_for_vLLM](https://github.com/jpe-splunk/Jacobs_App_for_vLLM): Splunk app for vLLM serving. (topics: monitoring, observability, splunk,
  splunk-app, vllm)
- [Jacobs_Telemetry_Flow_App](https://github.com/jpe-splunk/Jacobs_Telemetry_Flow_App): Splunk app for the Cribl telemetry flow. (topics: cribl, monitoring,
  observability, splunk, splunk-app)
- [splunk-acs-config](https://github.com/jpe-splunk/splunk-acs-config): Pull, document, compare and push Splunk Cloud ACS settings (indexes, HEC tokens,
  allowlists, roles) as JSON files (topics: azure-pipelines, monitoring, observability, splunk, splunk-cloud)

### Agents

- [agent-skills](https://github.com/jpe-splunk/agent-skills): Agent skills for Splunk apps, SPL search performance and field extraction, for Claude Code and
  Codex. (topics: agent-skills, agents, ai-agents, claude-code, codex, spl, splunk, splunk-app)

## Archived repositories (0)

No archived repositories.

<!-- org-index:end -->
