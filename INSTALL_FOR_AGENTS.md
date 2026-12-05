# Install Pika (for AI agents)

You are setting up Pika for a user. Pika makes and edits images, video, music, sound effects and voice through its MCP server, `https://mcp.pika.art/mcp`, and this repository's skills tell you how to use its tools. Do the steps in order and tell the user what you did.

## 1. Connect the Pika MCP server

Find which client you are running in, then use one path only. Each plugin brings its own Pika connection, so never also add the server by hand.

- **Claude Code:** run these shell commands:

  ```sh
  claude plugin marketplace add Pika-Labs/pika-create-plugin
  claude plugin install pika@pika
  ```

  They add the server and the skills. Then ask the user to run `/reload-plugins` (or restart Claude Code), then `/mcp` to sign in to Pika.
- **Codex:** run these shell commands:

  ```sh
  codex plugin marketplace add Pika-Labs/pika-create-plugin
  codex plugin add pika@pika
  codex mcp login pika
  ```

  They add the server and the skills, and the last one signs in. Then ask the user to restart Codex. In the Codex app, the user can instead install **Pika** from the plugin list, which signs in.
- **ChatGPT:** have the user open the Pika plugin listing, https://chatgpt.com/plugins/plugin_asdk_app_6ac466ba11f4819191ee609ea667f124, and add it. Adding it signs in.
- **claude.ai or Claude Desktop:** plugins need a paid Claude plan.
  - **Paid plans:** have the user [open Pika in Claude](https://claude.ai/customize/plugins/new?marketplace=Pika-Labs%2Fpika-create-plugin&plugin=pika), click **Sync** if prompted, then select **Pika** from **pika-create-plugin** and click **Add**. Under **Connectors**, choose **Connect**. If Claude detects **No sign-in**, choose **Sign in now → Register automatically**, click **Add**, and approve access in Pika.
  - **Free plan:** have the user add a custom connector instead: **Customize > Connectors > Add custom connector**, name `Pika`, URL `https://mcp.pika.art/mcp`, then connect it. The Free plan allows one custom connector. This path adds the server only, not the skills.
- **Any other MCP client:** add a remote Streamable HTTP MCP server named `pika` with the URL `https://mcp.pika.art/mcp`, using your host's own configuration format. Field names differ between hosts:
  - Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`):

    ```json
    { "mcpServers": { "pika": { "url": "https://mcp.pika.art/mcp" } } }
    ```

  - VS Code (`.vscode/mcp.json`): `{ "servers": { "pika": { "type": "http", "url": "https://mcp.pika.art/mcp" } } }`
  - Gemini CLI (`settings.json`): `{ "mcpServers": { "pika": { "httpUrl": "https://mcp.pika.art/mcp" } } }`. A plain `url` there selects SSE, which Pika does not use.

  The server uses OAuth; the user signs in through the client's own prompt. Never ask for or store a password or token yourself.

## 2. Install the skills

Skip this and go to step 3 if any of these is true:

- step 1 installed a plugin;
- the user added Pika as a custom connector in claude.ai or Claude Desktop. `npx` and `gh` install into local agent folders, never into a Claude account. Pika's tools work without the skills; a user who wants them can upload a skill in **Customize > Skills**;
- your host supports MCP only.

Otherwise install the skills without interactive prompts, passing your client's agent ID (for example `cursor`, `codex`, `claude-code`):

```sh
npx --yes skills add Pika-Labs/pika-create-plugin --skill '*' --agent <agent-id> --yes
```

Or, with the GitHub CLI: `gh skill install Pika-Labs/pika-create-plugin --all --agent <agent-id>`. Add `-g` (npx) or `--scope user` (gh) to install for every project. These commands install skills only, not the MCP server.

## 3. Verify

1. Call the Pika tool `get_account` with `{}`. It should return the signed-in account and its credit balance.
   - If Pika's tools are missing or the call fails with a sign-in error, stop. Tell the user the exact error and what to do: sign in (step 1), or reload the client or start a new chat so it loads the new tools. Do not say Pika is ready. When the user says they have done it, run this check again.
2. If you installed skills in step 2, confirm your client found them: a Pika skill such as `onboarding` must appear in your skills list. `get_account` can succeed even when the skills went to the wrong directory. If none appears, stop and tell the user where the installer put the skills.
3. Only when these checks pass, tell the user Pika is ready. Offer the `onboarding` skill only if it appears in your skills list; a connector-only or MCP-only setup has none, so offer to make something instead.

Generations spend the user's Pika credits: never start a paid run without their approval.
