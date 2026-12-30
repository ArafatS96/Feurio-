# Discord Control Bot

A single-server Discord bot with rotating presence, a manager dashboard, welcome DMs, exact announcements and persistent giveaways. Node.js 24 supplies the Discord Gateway WebSocket, REST client, SQLite and HTTP server. There are no third-party runtime dependencies.

**Deployment model** — One dedicated Discord application, one guild, one process and one writable SQLite file. Discord presence is shared across servers for a bot account. Restrict installation to the intended server. For independent server presences, use separate applications and deployments. This bot replaces the application's guild command set at login.

## 1. Set up Discord

1. Open the [Discord Developer Portal](https://discord.com/developers/applications), choose **New Application**, name it and open **Bot**. Create the bot if prompted. Reset or copy the bot token and keep it private. Use the token alone, without a `Bot ` prefix.
2. Under **Bot → Privileged Gateway Intents**, enable **Server Members Intent** and save. Leave **Presence Intent** and **Message Content Intent** off. Enable the members intent for the initial member count and join/leave updates. The bot uses `GUILDS`, `GUILD_MEMBERS` and `GUILD_MESSAGES`. It observes deletion events and reads the selected message through Discord's [message command exception](https://docs.discord.com/developers/events/gateway#message-content-intent).
3. Leave **Interactions Endpoint URL** empty. Commands and buttons arrive over the Gateway. No public interaction webhook or public key is needed.
4. Under **Installation**, enable **Guild Install**, choose **Discord Provided Link** and configure Guild Install with `bot` and `applications.commands`. Alternatively use **OAuth2 → URL Generator** with both scopes. Grant the permissions below, open the install link and authorize it for your server.
5. In the Discord client, enable **User Settings → Advanced → Developer Mode**. Right-click your server icon → **Copy Server ID**. Save that number as `GUILD_ID`. Keep IDs as strings.
6. Create a private staff channel such as `#bot-control`. Allow managers to view it, send messages, attach files and use application commands. Deny access to ordinary members. Give the bot channel-specific access as needed.

| Bot permission | Where and why |
| --- | --- |
| View Channel, Send Messages, Embed Links, Read Message History | Control and giveaway channels. Allow these in all destinations for consistent message handling. |
| Attach Files | Announcement destinations that receive files or images. |
| Mention @everyone, @here, and All Roles | Optional. Grant only in approved destinations for everyone or otherwise unmentionable roles. Mentionable roles work without it. |
| Use External Emojis | Optional for accessible emoji from other servers. Same-server custom emoji require access to those emoji. |

The bot needs neither Administrator nor Manage Server. Human operators need **Manage Server** (Manage Guild) or **Administrator**. Every management interaction checks this at runtime. Entrants only need access to the giveaway message. Managers can direct the bot to any supported channel in the configured guild that the bot can access, so limit the bot's channel permissions accordingly.

## 2. Local run

Install the latest Node.js **24.x** (minimum 24.14) with npm. From the repository root, run:

```sh
npm ci
npm test
```

Copy `.env.example` to `.env` with `Copy-Item .env.example .env` in PowerShell or `cp .env.example .env` on Linux/macOS. Fill in the two required values locally and run `npm start`. The start script loads the optional file with Node's built-in environment loader. Existing environment variables take precedence.

| Variable | Required | Value |
| --- | --- | --- |
| `DISCORD_TOKEN` | Yes | Private bot token from the Bot page |
| `GUILD_ID` | Yes | Server ID, 17–20 decimal digits |
| `PORT` | No | HTTP port. Defaults to `10000`. Render supplies this automatically. |
| `DB_PATH` | No | Local default `./data/bot.sqlite`. On Render with the disk below use `/var/data/bot.sqlite`. |

The equivalent direct commands are `node --test` and `node --env-file-if-exists=.env src/index.js`. Stop with Ctrl+C. Stop the local copy before deploying the same bot. A second session can compete for interactions and overwrite the presence.

## 3. Publish to GitHub

Create a new **empty** repository on GitHub, preferably private. Skip GitHub's initial README, license and ignore file. Open a terminal inside the folder containing `package.json`. If you extracted the ZIP, first run `git init -b main`. The workspace copy already has Git initialized.

```sh
git add --all
git status --short
git diff --cached --check
git commit -m "Add Discord control bot and Render deployment"
git branch -M main
git remote add origin https://github.com/YOUR-ACCOUNT/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the remote URL with your own. Use your normal Git identity and GitHub authentication. Before committing, check that only `.env.example` is listed among environment files and that no database is staged. If a real token is exposed, reset it in the Developer Portal and replace it on Render immediately. The included GitHub Actions workflow runs tests on pushes and pull requests without Discord credentials.

## 4. Deploy a Render Web Service

### Recommended production Blueprint

The included [render.yaml](render.yaml) selects a **paid Starter web service and a paid 1 GB persistent disk**. Review pricing before applying.

1. In the [Render dashboard](https://dashboard.render.com/) choose **New → Blueprint**, connect GitHub and grant access to the repository.
2. Select the repository and `main` branch. Use the root `render.yaml`. Review the proposed web service, disk and charges.
3. Enter `DISCORD_TOKEN` and `GUILD_ID` when prompted. Both are `sync: false`. The Blueprint sets `DB_PATH` and the disk mount. Apply the Blueprint.
4. Watch the service logs for `HTTP listening`, `Configured guild available` and `Server commands registered`. Open the assigned HTTPS URL and append `/healthz`. Verify the Discord bot is online, then run `/setup`.
5. Push updates to the linked branch. Keep the existing disk and mount path. Check logs and the dashboard after each deploy. Disk-backed services can have downtime during a deploy.

### Manual equivalent

Choose **New → Web Service → Git Provider → GitHub**, connect the repo, and enter the following settings. Use this route instead of creating a second service for the same token.

| Setting | Value |
| --- | --- |
| Branch / root | `main` / leave Root Directory blank |
| Runtime | Node, version `24` selected by `.node-version` |
| Build command | `npm ci --omit=dev && npm test` |
| Start command | `npm start` |
| Health check path | `/healthz` |
| Instance | Starter or another disk-compatible paid plan, one instance |
| Disk | Mount `/var/data`, size 1 GB or larger |
| Environment | `DISCORD_TOKEN`, `GUILD_ID`, `DB_PATH=/var/data/bot.sqlite` |
| Port | Leave Render's `PORT` in place. The server binds to `0.0.0.0`. |
| Auto-deploy | On commit, or after CI checks pass |

If the disk option is only available after creating the service, attach the disk from **Disks**, restart and verify the mount **before** running setup or starting giveaways. Never initialize production data during the build. The disk is mounted at runtime.

### Free plan limitations

For a disposable trial, create a manual Free web service with the same commands, omit the disk and use the local default DB path. Free services can spin down after 15 minutes without inbound traffic and can restart periodically. The filesystem is ephemeral. Spin-down, restarts and redeploys can erase the database, leaving old Discord messages without working controls. A sleeping bot cannot process button clicks or deadlines. Monitoring cannot guarantee continuous service or data durability.

For durable operation use the mounted disk above. An external managed database such as PostgreSQL is a good alternative for hosts without persistent disks, but requires replacing the SQLite storage adapter. A PostgreSQL URL cannot be passed to `DB_PATH`. Back up SQLite consistently using its backup tools or stop the service before copying the database and any WAL files. Keep backups private.

Render references: [web services](https://render.com/docs/web-services), [Blueprints](https://render.com/docs/blueprint-spec), [persistent disks](https://render.com/docs/disks), [free instances](https://render.com/docs/free), [Node version](https://render.com/docs/node-version).

## 5. Configure UptimeRobot

1. In [UptimeRobot](https://uptimerobot.com/) select **Add New Monitor** and choose **HTTP(s)**.
2. Name it `Discord bot HTTP`. Enter `https://YOUR-SERVICE.onrender.com/healthz` using your actual Render hostname.
3. Select a five-minute interval if available. Choose GET if method selection is offered. HEAD is supported too. Expect HTTP 200. Enable an alert contact and save.
4. Verify a successful check. Test manually with `curl -i https://YOUR-SERVICE.onrender.com/healthz`.

Both `GET /` and `GET /healthz` return plain `OK` with HTTP 200 while the process is listening. This is a liveness check. It remains available during Discord reconnects and rejected logins. Check the Render logs and Discord itself to confirm the bot session. See the [monitor setup guide](https://help.uptimerobot.com/en/articles/11358364-how-to-create-your-first-monitor-on-uptimerobot-quick-setup-guide).

## 6. Operate the bot

### Dashboard

Run `/setup channel:#bot-control` in the server. Use the dashboard channel selector for the default announcement destination. Repeating setup edits the existing panel. Moving it creates the new panel first, invalidates the old controls and retries cleanup if needed. Deleted panels are restored when the bot detects the deletion or verifies the saved message. Use **Refresh** to force an update. The embed shows the last observed connection and activity, mode, default channel and active giveaway count. A disconnected bot cannot edit a static Discord message.

All other management commands run in the configured control channel. Replies and errors are private. **Giveaways** lists the first ten active posts and their IDs. Each giveaway also has its own ID in the footer.

### Welcome DMs

**Enabled by default, including on upgrade.** New human members receive a clean welcome embed in a direct message. There is no bulk send to existing members. The bot uses the existing Server Members Intent and cached guild data. No additional token, intent or environment variable is needed.

1. Open the control dashboard. The **Welcome DMs** field shows the current style and delivery state. Select **Clean embed**, **Minimal text** or **Community card** from the menu.
2. Choose **Custom template** to edit a multiline message. Saving selects the custom style and keeps the current on/off setting. Switch back to the saved template at any time using the menu.
3. Click **Preview DM** for a private preview using your own account and the current count. This works while delivery is off and sends no DM.
4. Use **Disable welcome DMs** or **Enable welcome DMs** to control future delivery. Only managers and administrators can change settings.

| Placeholder | Value |
| --- | --- |
| `{user}` | The joining member's Discord mention |
| `{username}` | Their account username |
| `{server}` | The server's current name |
| `{member_count}` | Cached total including the new member and bots |

Example template

```text
Welcome to **{server}**, {user}! 👋

We're glad you're here, {username}. You're joining a community of {member_count} members.
Read the rules, then say hello when you're ready.
```

Templates preserve line breaks, emoji and Markdown. The editor reserves room for expanded names within Discord's 2,000-character limit. Mention notifications are suppressed. If a recipient cannot receive DMs, the bot logs a short skip and continues without posting publicly. The bot ignores repeated join timestamps and events older than ten minutes to avoid greeting existing members.

Welcome preferences live in the existing SQLite guild configuration. Older rows use defaults on read and include the settings on their next write. No schema migration or new disk is required. Keep the existing `DB_PATH` and persistent disk.

### Presence

| Command | Effect |
| --- | --- |
| `/presence list` | Show numbered slots, current selection, mode and interval |
| `/presence add type:Watching text:{member_count} members` | Append an activity. Select Playing, Watching, Listening to or Competing in. Supply only the text after the activity verb. |
| `/presence switch slot:2` | Show that slot now, then continue automatic rotation |
| `/presence pin slot:2` | Keep that slot active, including live count updates |
| `/presence resume` | Resume rotation from the selected slot |
| `/presence interval seconds:60` | Set the interval from 15 to 86,400 seconds |
| `/presence remove slot:2` | Remove a slot. Removing the selected slot returns to auto. |

Keep 1–20 activities. The bot initializes the cached total from Guild Create, including bots, and adjusts it from member events. No member-list polling is used. Changes are coalesced with at least 5.5 seconds between sends. Check [Gateway presence limits](https://docs.discord.com/developers/events/gateway-events#update-presence).

### Announcements

1. Post **your own** draft in the private control channel with the exact text and files. To avoid notifying staff in staging, leave notification tags out and use the preview buttons. The bot cannot prevent mentions made by your personal account in the staging message.
2. Right-click or long-press that message → **Apps → Prepare announcement**. The private preview captures a snapshot. Reopen the command after editing the source or restarting the bot. Drafts expire in ten minutes and are held in memory only.
3. Keep the default destination or select another server text or announcement channel. The control channel is excluded from publishing. Choose **No ping** (default), **Notify @everyone**, or one role. Review the preview, file names and destination.
4. Click **Publish silently** or **Publish with ping** once. The bot uploads the original attachment bytes and posts as itself. The private response links to the published message. **Discard** closes the draft. If delivery is uncertain, check the target before starting a new draft.

The bot forwards Discord's raw `content` without trimming, Markdown conversion or emoji replacement. The preview embed is for review only. The destination receives a normal message. An enabled ping adds a single line above the original body unless that literal tag is already present. Use the selector instead of putting tags inside code blocks. Silent delivery disables all mention parsing. Role delivery allows only the selected role. Everyone delivery blocks drafts containing `@here` because Discord groups the two permissions. Discord notification preferences still apply.

Limits are 2,000 UTF-16 code units including any prefix and up to 10 files totaling 20 MiB. Discord may enforce lower per-file limits and normalize unsupported characters. Attachments are fetched from Discord's CDN at confirmation, checked for complete downloads and uploaded together. No partial text-only fallback. Stickers, polls, reply context and generated link previews are outside this flow. Posting to an announcement channel does not automatically crosspost to followers. See [Discord message handling](https://docs.discord.com/developers/resources/message#allowed-mentions-object).

### Giveaways

- `/giveaway start duration:2h winners:3 prize:Game key channel:#giveaways` starts a public entry card. Without a channel, the bot uses the default announcement channel, then the control channel. Use a single duration such as `30s`, `15m`, `6h` or `7d`, between 10 seconds and 365 days. Choose 1–20 winners.
- **Enter giveaway** accepts one entry per non-bot Discord account until the stored deadline. A relative timestamp counts down in Discord. Entrants are eligible based on their recorded entry, even if they later leave.
- `/giveaway end id:MESSAGE_ID` draws immediately. `/giveaway cancel id:MESSAGE_ID` closes an active draw without winners. `/giveaway reroll id:MESSAGE_ID` replaces the winner set of a completed draw with previously undrawn entrants. If nobody new remains, the previous result stands.
- The draw uses Node's cryptographic random integer generator without replacement. If the pool is smaller than the requested count, everyone eligible wins. The bot edits the original card with results, removes the button and does not send a separate ping.
- The scheduler checks every five seconds while connected. Overdue draws are handled on return with the same database. Winners are committed before Discord edits. Failed edits stay pending for retry. Deleting an active post cancels it when detected. Keep completed posts for rerolls.

## Verification and troubleshooting

Run `npm test` or `node --test`. Tests use isolated SQLite stores, fake Discord API/Gateway traffic and real loopback HTTP requests. The simulated 503 and reconnect log lines are expected. No real credentials are needed.

Before a public launch, test in a private server. Set up twice and confirm one panel. Pin and resume an activity. Publish a silent multiline draft with custom emoji and an image to a test channel. Check a non-manager cannot use staff controls. Start a short giveaway with two test entrants, restart using the same database and confirm one draw, then reroll.

| Symptom | Check |
| --- | --- |
| HTTP works but the bot is offline | Check logs. Gateway 4004 means invalid token. 4014 usually means Server Members Intent is disabled. Correct the setting and restart. |
| Commands missing | Check server ID, guild installation, app command permissions, blank Interactions Endpoint URL and command registration logs. |
| 403 or missing panel | Check per-channel overrides, including embed/file permissions. Restore access and use `/setup` again. |
| State disappears after deploy | Verify the paid disk is attached at `/var/data` and `DB_PATH` points inside it. |
| File upload rejected | Check Discord's size limit and Attach Files permission. Prepare a fresh snapshot for expired CDN links. |

## Repository map

| Path | Responsibility |
| --- | --- |
| `src/index.js`, `src/http.js` | Process lifecycle and independent HTTP listener |
| `src/bot.js`, `src/commands.js` | Event routing, command registration, scheduler and authorization |
| `src/discord/` | Gateway heartbeat/resume, REST rate limits, permission calculations |
| `src/services/` | Presence, dashboard, welcome DMs, announcements and giveaways |
| `src/storage.js` | SQLite schema, configuration, entries and atomic draws |
| `test/`, `.github/workflows/test.yml` | Local checks and GitHub CI |
| `render.yaml`, `.env.example` | Hosting and configuration |
