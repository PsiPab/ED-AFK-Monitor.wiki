## First Steps (Windows)
1. Download `afk_monitor_standalone_vXXXXXX.7z` from <https://github.com/PsiPab/ED-AFK-Monitor/releases>
2. Open the .7z file you downloaded and extract the entire contents of the to a new folder on your PC
3. Run `afk_monitor.exe` and (on first run) it will copy `afk_monitor.example.toml` to `afk_monitor.toml` and attempt to open it (use a text editor e.g. Notepad)
4. Configure any desired options in the config file, then hit enter in the AFK Monitor window to continue and read/monitor your latest journal file
> To monitor a journal other than the most recent, create a shortcut to `afk_monitor.exe` and add `--fileselect` after the target in the shortcut properties. Launching EDAM with this shortcut will present a list of recent journals to chose from.

The next section details setting up logging output to Discord (optional but recommended for alerts).

### Basic Discord (webhook) setup
1. Make your own Discord server (if you don't have one yet)
2. Make a new channel (server menu > Create channel)
3. Edit channel > Integrations > Create Webhook
4. Select the new webhook > Copy Webhook URL
5. Open `afk_monitor.toml` in a text editor (e.g. Notepad) and paste the full Webhook URL in between the quotes in `WebhookURL = ''` in the `Discord` section
6. Save `afk_monitor.toml` and (re)start AFK Monitor

### Getting pings/customising logs
1. Get your Discord ID by sending `\@yourdiscordusername` on Discord
2. Copy _only_ the numbers given into `afk_monitor.toml`, replacing the 0 in `UserID = 0`
3. See the section `LogLevels` in the config to configure what does/doesn't get sent to Discord and which messages will ping you
4. Save `afk_monitor.toml` and (re)start AFK Monitor

### Further configuration
The config file (`afk_monitor.toml`) features many different options that affect the operation and output of EDAM. Every setting is documented in the config itself, so if you're looking to see what else it can do it's worth a look through.