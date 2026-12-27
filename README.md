<p align="center"><img src="plugins/oneclasp/assets/icon.png" width="96" alt="OneClasp"></p>

# OneClasp for AI tools

Ask your AI tool to put a page, a file or a small site online. It makes a draft, shows you the preview, and publishes when you say so. You get one link per project, and you control who can open it.

> OneClasp is about to launch. The server address below starts working on launch day.

Server address, for any tool that supports remote MCP servers:

```
https://app.oneclasp.com/api/mcp
```

You sign in on oneclasp.com, choose a workspace and approve the permissions. Disconnect at any time in Settings, Connected apps.

## Claude

Claude on the web, desktop and phone: Settings, Connectors, Add custom connector, paste the address, then Connect.

Claude Code:

```
/plugin marketplace add oneclasp/plugins
/plugin install oneclasp@oneclasp
```

Or only the server: `claude mcp add --transport http oneclasp https://app.oneclasp.com/api/mcp`

## ChatGPT and Codex

ChatGPT: open [chatgpt.com/plugins](https://chatgpt.com/plugins), press the plus button, Add custom MCP server, and paste the address with OAuth. Whether you see this depends on your plan and workspace.

Codex:

```sh
codex mcp add oneclasp --url https://app.oneclasp.com/api/mcp
codex mcp login oneclasp
```

Your own custom GPT: Configure, Actions, Import from URL, `https://app.oneclasp.com/v1/openapi-actions.json`. Choose API key, Bearer, and paste a key you made in OneClasp under Settings, API keys. Anyone who uses the GPT acts with that key, so keep the GPT private.

## Cursor

Add this to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "oneclasp": { "url": "https://app.oneclasp.com/api/mcp" } } }
```

## Visual Studio Code

```sh
code --add-mcp '{"name":"oneclasp","type":"http","url":"https://app.oneclasp.com/api/mcp"}'
```

## Gemini CLI

```sh
gemini extensions install https://github.com/oneclasp/plugins
```

Then run `/mcp auth oneclasp`.

## Your own code

The TypeScript client, the command line tool and a GitHub Action are in [oneclasp/oneclasp-js](https://github.com/oneclasp/oneclasp-js). The REST API is described at [oneclasp.com/docs/api](https://oneclasp.com/docs/api).

## What a tool can and cannot do

- It works in one workspace, with the permissions you approved, and never with more rights than you have.
- Drafts are private. Publishing is a separate step, and a public page needs a separate yes.
- It cannot upgrade a plan, pay, or see who your visitors are.

OneClasp is not in any vendor's plugin directory yet. Questions: hello@oneclasp.com. Licence: MIT.
