# Xelta plugin for Claude

This plugin connects Claude to the hosted Xelta MCP server at `https://mcp.xelta.ai/mcp`. It lets Claude create images, video, music, voice, ads, reels, comics and websites with Xelta's creative tools, and check your Xelta credit balance.

## What it runs

Nothing runs on your machine. The plugin contains only a manifest and a remote MCP connection over HTTPS. It installs no packages, runs no scripts or hooks, and changes no Claude or system settings.

## Sign-in

You sign in to your Xelta account through OAuth in the browser. No API key or token is stored in this plugin.

## What is sent, and where

- Your prompts, parameters, and any image or video URLs you give a tool are sent to `mcp.xelta.ai`, which forwards them to Xelta's generation services on `*.xelta.ai` subdomains (for example `api.xelta.ai`, `pmt.xelta.ai`, `music.xelta.ai`, `motionshift.xelta.ai`).
- Images you upload through the upload panel are sent to Xelta for processing.
- The server stores your OAuth session so you stay signed in. It does not read files from your computer when used through this hosted connection; local file paths are refused.
- Tools that spend credits show a quote or ask first. Generated files are returned as links.

## Support

Issues and source: https://github.com/matchbest-group/xelta-claude-plugin
