---
name: pika-reconnect
description: Use when Pika asks for sign-in or reconnect, a previously working Pika connection fails authorization, or Pika tools repeatedly return a generic Internal error. Recover the connection without losing the task or retrying a paid operation.
---

# Reconnect Pika

1. **Identify the failure.** `SIGN_IN_REQUIRED`, `invalid_token`, or an explicit expired/revoked-session error means sign-in is needed. Say: "Your Pika connection needs to be refreshed. Reconnect your account to continue."
   A generic `Internal error` is not proof of expired authorization. Check with the read-only `get_account` once, unless it already failed in this attempt. If it succeeds, the connection works: troubleshoot the original tool instead. If it also fails, say: "I couldn't check your Pika connection. Try reconnecting Pika, then I'll check it again." Do not diagnose expiration from a 403, quota refusal, provider error, or a single generic error.
2. **Use the host's sign-in action.** Point to its Connect or Reconnect prompt when shown. Otherwise:
   - Codex desktop or ChatGPT: open Pika's plugin settings, choose the affected connected account, then **Reconnect**. Keep the existing installation and account; do not uninstall or connect a different account as a workaround.
   - claude.ai or Claude Desktop: with the Pika plugin, open **Customize > Plugins > Pika**, and reconnect the existing account under **Connectors**. If you installed Pika as a standalone connector, reconnect it from connector settings.
   - Claude Code: open `/mcp`, choose Pika, and authenticate.
   - Codex CLI with a directly configured MCP server: use `codex mcp login <server-name>`. Use the name from `codex mcp list`; do not assume the official store connection is a CLI MCP server.
   The user completes sign-in and any consent. Do not ask for tokens, passwords or OAuth URLs in chat. Do not change approval preferences.
3. **Keep the task.** Keep the prompt, media references, settings, selected workspace, and existing card. Do not open a new gallery, overwrite drafts, or tell the user their account data was deleted. Do not promise an unsaved draft will survive closing or reinstalling the app.
4. **Check after reconnect.** Once the user confirms completion, call `get_account` once. If it still fails, stop the reconnect loop and report the error for investigation. Do not keep making production calls or suggest another reinstall.
5. **Resume with review.** Reconnection is not consent to generate or spend credits. Do not replay a failed create/export call or a cached `max_credits` approval automatically. If a job ID was returned earlier, read its status first to avoid a duplicate. Otherwise show the retained inputs, check the approval mode and workspace, obtain an updated quote and a fresh approval before generation. With `autopilot`, do not call a generation tool merely to fetch a quote: it may run immediately; ask the user before proceeding. Resume a harmless read directly when the connection works.
