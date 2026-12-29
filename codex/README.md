# Venolio

```sh
codex plugin marketplace add mateuszsury/venolio-plugins
codex plugin add venolio@droydlink
```

Connect your team's self-hosted Venolio server to find project notes, see your tasks and review discussions. Requires an existing Venolio account on a server with MCP enabled.

Enter the MCP URL from Venolio's AI apps settings, such as `https://workspace.example.org/api/mcp`. Replace the example with your own URL.

If your client does not prompt for a URL, connect directly in the CLI with `codex mcp add venolio --url https://workspace.example.org/api/mcp` and `codex mcp login venolio`. Replace the example host first. Never authorize the example server. The URL template in this package uses OpenAI's server-specific extension to the portable MCP format.

Use your own organization's HTTPS server. Sign in in the browser, verify the server and choose read access. Never put a password or token in the URL. The client can read only what your account and the connection permit. Retrieved content goes to the AI client you choose. To disconnect, revoke the connection in Venolio's AI apps settings.

Try asking “Which tasks assigned to me have a due date?” or “Find the launch brief and summarize its open comments.”

[Setup guide](https://venol.io/docs/connect/ai-apps-mcp) · [Support](https://venol.io/contact) · [Privacy](https://venol.io/legal/privacy) · [Terms](https://venol.io/legal/terms)

Venolio by Droydlink.
