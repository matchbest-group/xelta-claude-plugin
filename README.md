# Xelta Account for Claude

This plugin connects Claude to the hosted Xelta server at `https://claude-mcp.xelta.ai/mcp`. It checks your Xelta account connection and credit balance.

## What you can ask

- "What is my Xelta credit balance?"
- "Is my Xelta account connected?"

## Requirements

A Xelta account. You can create one at https://xelta.ai.

## Install

In Claude Code:

```
/plugin install xelta --marketplace matchbest-group/xelta-claude-plugin
```

## What it runs

Nothing runs on your machine. The plugin contains only a manifest and a remote MCP connection over HTTPS. It installs no packages, runs no scripts or hooks, and changes no Claude or system settings.

## Sign-in

Claude connects to the server with OAuth. In your browser you sign in to Xelta on xelta.ai, then allow the connection. No API key or token is stored in this plugin.

## What is sent, and where

- Requests to check your connection or balance are sent to `claude-mcp.xelta.ai`.
- Balance and connection checks use your signed-in Xelta account.
- The server stores your OAuth session so you stay signed in. It does not read files from your computer.

## Privacy

How Xelta keeps and uses your data is described in the [privacy policy](https://xelta.ai/privacy-policy). The [terms of service](https://xelta.ai/terms-conditions) and [refund policy](https://xelta.ai/refund-policy) are on the same site.

## Support

- Email: [support@xelta.ai](mailto:support@xelta.ai)
- Contact form: https://xelta.ai/contact
- Help: https://xelta.ai/support and https://xelta.ai/faqs
- Issues and source: https://github.com/matchbest-group/xelta-claude-plugin
