# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Reflix is a Discord bot (discord.js v14) built with Node.js 22, created for studying purposes.

## Commands

```bash
npm start          # run the bot (node index.js)
npm run dev        # run with --watch (auto-restart on file change)
npm run deploy     # register slash commands with Discord API
```

## Configuration

Copy `config.example.json` to `config.json` (gitignored) and fill in:

```json
{
  "token": "SEU_TOKEN_AQUI",
  "clientId": "SEU_CLIENT_ID_AQUI",
  "guildId": "ID_DO_SERVIDOR_PARA_TESTES"
}
```

`guildId` is optional — when present, `deploy-commands.js` registers commands to that guild only (instant). When absent, registers globally (up to 1 hour to propagate).

## Architecture

**Entry point: `index.js`**  
Loads all commands from `commands/` and all events from `events/` dynamically via `fs.readdirSync`, then calls `client.login(token)`.

**Commands (`commands/*.js`)**  
Each file exports:
- `data` — a `SlashCommandBuilder` instance (defines the slash command)
- `execute(interaction)` — async handler called by the `interactionCreate` event

**Events (`events/*.js`)**  
Each file exports:
- `name` — a value from `discord.js` `Events` enum
- `once` — boolean; if true, registered with `client.once` instead of `client.on`
- `execute(...args)` — handler; receives the same arguments Discord.js passes to the event

**`deploy-commands.js`**  
Standalone script that reads all commands from `commands/`, serializes them with `.toJSON()`, and PUTs them to the Discord REST API. Run this once after adding or modifying a slash command's `data`.

## Adding a New Command

1. Create `commands/mycommand.js` exporting `data` and `execute`.
2. Run `npm run deploy` to register it with Discord.
3. No changes to `index.js` needed — it auto-discovers all files in `commands/`.
