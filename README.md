# Xelta Video Tools for Claude

This plugin connects Claude to the hosted Xelta server at `https://claude-mcp.xelta.ai/mcp`. It joins your own videos into one and checks your Xelta account and credit balance.

## What you can ask

- "Join these two videos into one."
- "What is my Xelta credit balance?"
- "Is my Xelta account connected?"

To add a video from your device, Claude gives you a one-time upload link. MP4, MOV and WEBM are accepted, up to 100 MB each.

## Install

In Claude Code:

```
/plugin install xelta --marketplace matchbest-group/xelta-claude-plugin
```

## What it runs

Nothing runs on your machine. The plugin contains only a manifest and a remote MCP connection over HTTPS. It installs no packages, runs no scripts or hooks, and changes no Claude or system settings.

## Sign-in

You sign in to your Xelta account through OAuth in the browser. No API key or token is stored in this plugin.

## What is sent, and where

- Videos you upload through the one-time link, and video URLs you give for joining, are sent to `claude-mcp.xelta.ai` and Xelta's services for upload and joining.
- Balance and connection checks use your signed-in Xelta account.
- The server stores your OAuth session so you stay signed in. It does not read files from your computer.

## Privacy

How Xelta keeps and uses your data is described in the [privacy policy](https://xelta.ai/privacy-policy). The [terms of service](https://xelta.ai/terms-conditions) and [refund policy](https://xelta.ai/refund-policy) are on the same site.

## Support

- Email: [support@xelta.ai](mailto:support@xelta.ai)
- Contact form: https://xelta.ai/contact
- Help: https://xelta.ai/support and https://xelta.ai/faqs
- Issues and source: https://github.com/matchbest-group/xelta-claude-plugin
