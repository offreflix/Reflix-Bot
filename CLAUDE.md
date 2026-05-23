# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Reflix is a Discord bot built with Node.js, created for studying purposes. The entry point is `index.js`.

## Configuration

Bot secrets (token, client ID, guild IDs, etc.) go in `config.json` at the project root. This file is gitignored and must never be committed. Typical structure:

```json
{
  "token": "YOUR_BOT_TOKEN",
  "clientId": "YOUR_CLIENT_ID"
}
```

## Running the Bot

No npm scripts are defined yet. Run directly with:

```bash
node index.js
```

## Development Setup

Install dependencies (add them as needed):

```bash
npm install discord.js
```

The most common Discord bot dependency is `discord.js`. If a `package-lock.json` or `node_modules/` exist, run `npm install` first.

## Project State

This repository is a bare skeleton — `index.js` is currently empty and `package.json` has no dependencies or scripts defined. When building out the bot, the typical structure for a `discord.js` bot is:

- `index.js` — bot entry point: initializes the client, loads events and commands, logs in
- `commands/` — slash command files, each exporting `data` (SlashCommandBuilder) and `execute(interaction)`
- `events/` — Discord event handler files, each exporting `name`, `once` (bool), and `execute(...args)`
- `config.json` — secrets (gitignored)
