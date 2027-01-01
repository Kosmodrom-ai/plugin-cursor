<p align="center"><img src="assets/logo.svg" width="96" alt="Kosmodrom"></p>

# Kosmodrom plugin for Grok Build (formerly Cursor)

Cursor is now called Grok Build; the plugin format and `.cursor-plugin` folder are the same.

Connects Grok Build (formerly Cursor) to [Kosmodrom](https://www.kosmodrom.ai/en/), a task tracker for product teams, through the Kosmodrom MCP server.
The agent can read and update projects, features, tasks and bugs, work with team chats, worklogs and agent memory, and
read the code of the product repositories connected to Kosmodrom - on behalf of the signed-in user and within their
privileges.

## Servers

| Server | Address | Sign-in |
|---|---|---|
| `kosmodrom` | `https://mcp.kosmodrom.ai` | OAuth: the client opens Kosmodrom sign-in and asks to allow access |
| `kosmodrom-token` | `https://mcp-pat.kosmodrom.ai` | Personal access token in the `KOSMODROM_TOKEN` variable |

A personal token is issued in the Kosmodrom profile, **AI agents** tab. Tokens have the `read` scope and, optionally,
`write`; a token can be revoked in the profile at any time.

## Install

Copy this repository into `~/.cursor/plugins/local/kosmodrom`:

```sh
git clone https://github.com/Kosmodrom-ai/plugin-cursor ~/.cursor/plugins/local/kosmodrom
```

Restart Grok Build (formerly Cursor), open **Settings → MCP** and choose one way to sign in:

- **OAuth** - enable `kosmodrom` and allow access on the Kosmodrom page in the browser.
- **Personal token** - set `KOSMODROM_TOKEN` and enable `kosmodrom-token`.

## What the agent gets

- Tools to search and read tasks, features and products, create and update them, move tasks through their stages,
  read and write chat messages, read code of the product repositories.
- Workspace conventions and team notes, delivered by the server in the session and product context; the language of
  tool descriptions and conventions follows the company language (English or Russian).

Deleting data and releasing versions happen only at the user's explicit request.

## Other clients

Kosmodrom plugins for [VS Code and Copilot CLI](https://github.com/Kosmodrom-ai/plugin-vscode), [Google Antigravity](https://github.com/Kosmodrom-ai/plugin-antigravity), [Kimi Code](https://github.com/Kosmodrom-ai/plugin-kimi-code) and [ChatGPT](https://github.com/Kosmodrom-ai/plugin-chatgpt) live in their own repositories.

## License

[MIT](LICENSE)

---

## Кратко по-русски

Плагин Космодрома для Grok Build (бывший Cursor). Установка: склонировать репозиторий в
`~/.cursor/plugins/local/kosmodrom`, перезапустить Grok Build и включить сервер в **Settings → MCP**.
Сервер `kosmodrom` входит через OAuth (`https://mcp.kosmodrom.ai`). Сервер `kosmodrom-token` входит по персональному
токену из профиля Космодрома, вкладка «AI Агенты» (`https://mcp-pat.kosmodrom.ai`, переменная `KOSMODROM_TOKEN`).
