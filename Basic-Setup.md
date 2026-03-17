## First Steps (Windows)
1. Download the latest release from: <https://github.com/PsiPab/ED-AFK-Monitor/releases>

### Basic webhook setup
1. Make your own Discord server (if you don't have one yet)
2. Make a new channel (server menu > Create channel)
3. Edit channel > Integrations > Create Webhook
4. Select the new webhook > Copy Webhook URL
5. Paste the full URL into `afk_monitor.toml` in between the quotes in `WebhookURL = ''` in the `Discord` section
6. Save `afk_monitor.toml` and (re)start AFK Monitor

### Getting pings/customising logs
1. Get your Discord ID by sending `\@yourdiscordusername` on Discord
2. Copy the number given into `afk_monitor.toml`, replacing the 0 in `UserID = 0`
3. See the section `LogLevels` in the config to configure what does/doesn't get sent to Discord and which messages will ping you
4. Save `afk_monitor.toml` and (re)start AFK Monitor