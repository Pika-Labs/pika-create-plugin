# Pika plugin

Make and edit images, video, music, sound effects and voice with [Pika](https://pika.art)'s creation apps, from Claude (claude.ai, Claude Desktop and Claude Code), Codex and ChatGPT.

The plugin connects your agent to Pika's MCP server (`https://mcp.pika.art/mcp`) and adds task skills for ads, headshots, multi-shot video, camera moves, podcasts, voiceover, music, upscaling and prompt writing. Generations use the credits on your Pika account.

## Install

### Claude (claude.ai and Claude Desktop)

1. Open **Customize > Plugins**, choose **Add**, then **Add marketplace**.
2. Enter `Pika-Labs/pika-create-plugin` and install **Pika**.
3. On the plugin's **Connectors** tab, connect Pika and sign in.

Choose **Check for updates** in the plugin to get new versions.

### Claude Code

```
/plugin marketplace add Pika-Labs/pika-create-plugin
/plugin install pika@pika
```

Then run `/mcp` and sign in to Pika.

### Codex

```sh
codex plugin marketplace add Pika-Labs/pika-create-plugin
```

Then install **Pika** from the plugin list. Installing signs you in to Pika and runs the `onboarding` skill.

## Contents

```
plugins/pika/.codex-plugin/plugin.json  native Codex plugin manifest
plugins/pika/.claude-plugin/        Claude Code manifest
plugins/pika/.mcp.json              Codex MCP configuration
plugins/pika/mcp.json               Claude MCP configuration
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
