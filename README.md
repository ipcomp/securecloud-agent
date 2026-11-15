# IP Computers agent kit

Official agent resources for **[IP Computers](https://www.sentinelone-edr.co.il/)** (sentinelone-edr.co.il), the online store of IP Computers Ltd. (איי.פי מחשבים בע"מ), authorized SentinelOne distributor in Israel. Buy SentinelOne Singularity EDR (Control, Complete, Complete + SOC 24/7) and complementary IT security and cloud services: NinjaOne RMM, online backup, Microsoft 365 backup, VPS servers, BlueNOC firewall monitoring and managed IT, billed monthly in ILS with an Israeli invoice.

This repository holds what AI agents and coding assistants need to work with the service. It contains no application code and no secrets.

## What is here

| Path | What it is |
|---|---|
| [`skills/`](skills) | Agent Skills (`SKILL.md`): buy SentinelOne, start a free trial, request an IT quote |
| [`AGENTS.md`](AGENTS.md) | Rules and facts for agents acting for a user |
| [`.mcp.json`](.mcp.json) | MCP client config for the remote IP Computers MCP server |
| [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) | Agent plugin manifest (skills + MCP server) |
| [`server.json`](server.json) | Entry in the official MCP Registry |
| [`openapi.json`](openapi.json) | OpenAPI 3.1 description of the public REST API |

## MCP server

Remote, Streamable HTTP, no authentication:

```
https://www.sentinelone-edr.co.il/mcp
```

Tools: `search_site`, `list_products`, `get_product`, `build_quote` (prices a basket and returns the online checkout link), `request_quote` (only with the person's consent), `get_trial_info`, `get_contact_info`. `list_products` and `build_quote` render MCP Apps UI. Listed in the MCP Registry as `il.co.sentinelone-edr/securecloud`.

Claude Code:

```bash
claude mcp add --transport http securecloud https://www.sentinelone-edr.co.il/mcp
```

## Skills

```bash
npx skills add ipcomp/securecloud-agent
```

## REST API

Base URL `https://www.sentinelone-edr.co.il/api/v1` (sandbox: `/api/sandbox/v1`). Reads need no key; sending a quote request uses OAuth 2.0 client credentials with open registration. Guide: https://www.sentinelone-edr.co.il/developers

## Other agent surfaces

- NLWeb: `POST https://www.sentinelone-edr.co.il/ask`
- WebMCP tools on every page of the site
- https://www.sentinelone-edr.co.il/llms.txt and https://www.sentinelone-edr.co.il/agents.md

## Contact

Phone 077-4000179 · sales@ipcomp.co.il · https://www.sentinelone-edr.co.il/contact
