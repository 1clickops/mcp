# 1ClickOps for AI apps (MCP)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-1clickops-mcp-9f8f7cf4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-1clickops-mcp-9f8f7cf4)

Let Claude, ChatGPT, Cursor or another AI app put apps online and look after them, on servers you rent yourself.

[1ClickOps](https://www.1clickops.com) installs and runs apps on your own server: 188 ready-made ones such as WordPress, n8n and Nextcloud, or your own code from Git. This is its address for AI apps:

```
https://www.1clickops.com/api/mcp
```

It speaks MCP over Streamable HTTP. It is in the official [MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.1clickops/1clickops`.

## What you can ask

- "Is my shop all right? Show me what happened last night."
- "Install Uptime Kuma on my second server."
- "Deploy this repository, and give it a PostgreSQL database."
- "Back up n8n, then update it."
- "The last version is broken. Go back to the one before."

There are 103 tools: servers, deploys, staging, databases, backups, domains, health, logs and alerts. The full list is in [TOOLS.md](TOOLS.md).

## Connect

You need a 1ClickOps account with a connected server. The first 14 days are free and need no card.

**Claude:** [open the form with our address already filled in](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=1ClickOps&connectorUrl=https%3A%2F%2Fwww.1clickops.com%2Fapi%2Fmcp), check it and add it.

**ChatGPT and other apps that ask for an address:** add a connector with the address above.

Both ask you to sign in to 1ClickOps. Then choose the workspace, and choose **Everything your role in that workspace allows** or **Only look**.

**Claude Code** (2.1.275 or later), without a key. Type this, then `/mcp`, and sign in:

```
/plugin install 1clickops --marketplace 1clickops/mcp
```

**Gemini CLI**, without a key. Type this in your terminal, then `/mcp auth 1clickops` in Gemini CLI, and sign in:

```sh
gemini extensions install https://github.com/1clickops/mcp
```

**Apps that take a key:** in 1ClickOps open **Workspace**, then **AI apps (MCP)**, and press **Connect an app**. It shows the lines for your app with your key already in them. They look like this:

<details>
<summary>Claude Code, with a key</summary>

```sh
claude mcp add --transport http 1clickops https://www.1clickops.com/api/mcp --header "Authorization: Bearer YOUR_KEY"
```

</details>

<details>
<summary>OpenAI Codex</summary>

```sh
export ONECLICKOPS_API_KEY="YOUR_KEY"
codex mcp add 1clickops --url https://www.1clickops.com/api/mcp --bearer-token-env-var ONECLICKOPS_API_KEY
```

</details>

<details>
<summary>Gemini CLI</summary>

```sh
gemini mcp add --transport http 1clickops https://www.1clickops.com/api/mcp -H "Authorization: Bearer YOUR_KEY"
```

</details>

<details>
<summary>Cursor (~/.cursor/mcp.json)</summary>

```json
{
  "mcpServers": {
    "1clickops": {
      "url": "https://www.1clickops.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

</details>

<details>
<summary>VS Code (.vscode/mcp.json)</summary>

```json
{
  "servers": {
    "1clickops": {
      "type": "http",
      "url": "https://www.1clickops.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

</details>

<details>
<summary>Windsurf (~/.codeium/windsurf/mcp_config.json)</summary>

```json
{
  "mcpServers": {
    "1clickops": {
      "serverUrl": "https://www.1clickops.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

</details>

A key is like a password. Don't put it in a file you share.

## What it can and cannot do

- It can do no more than your own role allows. The role is checked again on every action.
- An **Only look** connection is given only the tools that read. Every other call is refused.
- It never shows the passwords and secrets saved in 1ClickOps, and it cannot manage API keys, billing or members. With full access it can run a command inside an app, though, and such a command can print that app's own settings.
- Reading an app's logs also needs full access.
- Most actions that delete, replace or could lock you out need the exact name of the app or server. A few, such as stopping an app or running a command in it, do not, so read what the app plans before you agree.
- Each connection makes at most 30 changes an hour.
- Every action is recorded: who, through which connection, what, and how it ended.
- **Disconnect** stops a connection straight away, on every computer.

More in the [help page](https://www.1clickops.com/docs/connect-an-ai-app) and in [how 1ClickOps protects your server](https://www.1clickops.com/docs/how-your-server-is-protected).

## About this project

This project holds the instructions and the registry entry. You may use what is in this project under the [MIT licence](LICENSE), except our name and logo. The service itself is hosted by us and is not open source. Plans start at $5 a month for each server, plus the server you rent.

Something wrong or missing? Open an issue here, or write to support@1clickops.com.
