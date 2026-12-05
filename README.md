# Pika plugin

Make and edit images, video, music, sound effects and voice with [Pika](https://pika.art)'s creation apps, from Claude (claude.ai, Claude Desktop and Claude Code), Codex and ChatGPT.

The plugin connects your agent to Pika's MCP server (`https://mcp.pika.art/mcp`) and adds task skills for ads, headshots, multi-shot video, camera moves, podcasts, voiceover, music, upscaling and prompt writing. Generations use the credits on your Pika account.

## Install

### Claude (claude.ai and Claude Desktop)

1. [Open Pika in Claude](https://claude.ai/customize/plugins/new?marketplace=Pika-Labs%2Fpika-create-plugin&plugin=pika). If Claude opens **Add marketplace**, click **Sync**.
2. Select **Pika** from **pika-create-plugin** and click **Add**.
3. Under **Connectors**, click **Connect** and sign in to Pika.

<details>
<summary>Manual setup</summary>

In Claude, open **Plugins → Add → Add marketplace**, choose **Add from a repository**, and enter `Pika-Labs/pika-create-plugin`. Click **Sync**, then follow steps 2 and 3.

</details>

<details>
<summary>Trouble connecting?</summary>

If Claude detects **No sign-in**, choose **Sign in now → Register automatically**. Click **Add**, then approve access in Pika.

</details>

Choose **Check for updates** in the plugin to get new versions.

Plugins need a paid Claude plan. On the Free plan, add a custom connector instead (**Customize > Connectors > Add custom connector**, URL `https://mcp.pika.art/mcp`); that adds Pika's tools but not its skills. Use one path, not both: the plugin already carries its own connector.

### Claude Code

```
/plugin marketplace add Pika-Labs/pika-create-plugin
/plugin install pika@pika
```

Then run `/reload-plugins` (or restart Claude Code) and `/mcp` to sign in to Pika.

### Codex

```sh
codex plugin marketplace add Pika-Labs/pika-create-plugin
```

Then install **Pika** from the plugin list. Installing signs you in to Pika and runs the `onboarding` skill.

### Other agents: MCP server and skills

1. Add `https://mcp.pika.art/mcp` to your agent as a remote (HTTP) MCP server and sign in to Pika when it asks. Most skills call Pika's tools, so do this first.
2. Install the skills with either CLI:

   ```sh
   npx skills add Pika-Labs/pika-create-plugin
   gh skill install Pika-Labs/pika-create-plugin --all --agent <agent>
   ```

   Neither command adds the MCP server.

Setting Pika up with an AI agent? Point it at [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md).

## Contents

```
plugins/pika/.codex-plugin/plugin.json  native Codex plugin manifest
plugins/pika/.claude-plugin/        Claude Code manifest
plugins/pika/.mcp.json              Claude and Codex MCP configuration
plugins/pika/skills/                task skills
.claude-plugin/marketplace.json     Claude Code marketplace
.agents/plugins/marketplace.json    Codex and ChatGPT marketplace
```

Codex and Claude share the same skills, assets and Pika server. The native Codex manifest is separate from Claude’s manifest; neither changes the creation tools or cards.

## Support

Questions and account issues: [pika.art/support](https://pika.art/support). See the [terms of service](https://pika.art/terms-of-service) and [privacy policy](https://pika.art/privacy-policy).

This repository is published automatically from Pika's internal plugin repository, so pull requests here are not merged. Please report problems as issues.

## License

[MIT](LICENSE)
