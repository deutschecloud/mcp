# Deutsche Cloud MCP server

<img src="logo.svg" alt="Deutsche Cloud" width="96" height="96">

[Deutsche Cloud](https://www.deutschecloud.de/) is a cloud platform operated in Germany. Its MCP server lets an AI assistant
(Claude, ChatGPT, Cursor, VS Code, or any MCP client) work in your Deutsche Cloud organization:
list what runs and what it costs, start an app from a template, deploy, read logs, and create
databases, buckets, DNS records and more. This repository is the public listing of that server; the
server itself runs at Deutsche Cloud. It is built from the Deutsche Cloud sources; do not edit it by
hand.

## Connect

Server URL (Streamable HTTP):

```
https://console.platform.deutschecloud.app/api/mcp
```

Give your client that URL and nothing else. It signs you in with OAuth: you choose the
organization and the most the assistant may ever do (read-only, changes, or changes and deletes),
and the assistant acts as your own IAM user, never with more than your policies allow.
`mcp.json` in this repository is the entry for clients that read one.

## Tools

An assistant sees about fifteen tools. Three of them reach every API operation with the same
command line the `dcloud` CLI takes:

| Tool                | What it does                                                                                                          |
| ------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `dcloud_read`       | Runs a command that only reads, e.g. `{"command": "rds instances list --project shop"}`. Never changes anything.      |
| `dcloud_write`      | Runs a command that creates, changes or deletes something. Deletes answer with a plan and a confirmation token first. |
| `dcloud_tools_find` | Finds the command for a task in plain words.                                                                          |

Next to them: the agent session tools, the documentation tools, and a few everyday operations
(projects, what needs attention, templates, repositories, apps, deployments). Every tool has a
title and says whether it reads, writes or can destroy. Every call is written to the
organization's audit log under the agent session.

## Documentation

Website: <https://www.deutschecloud.de/>

How to connect each client, what the assistant may do and how you approve changes:
<https://console.platform.deutschecloud.app/docs/mcp>

## Licence

MIT, see `LICENSE`. This covers the files in this repository, not the Deutsche Cloud service.
