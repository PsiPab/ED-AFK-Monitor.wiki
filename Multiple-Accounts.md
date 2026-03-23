# Multiple Accounts/Commanders
AFK Monitor offers a range of features to support running with multiple accounts on one PC. Pick your preferred option below.

> ⚠️ Fdev have explicitly stated that winging up with alt accounts is not permitted and is a bannable offense. If you don't want to risk your accounts it's strongly recommended to not have them interact together in any way.

## 1. Commander name in logs
Edit `afk_monitor.toml` and set `Discord` > `PrependCmdrName` to `true` to add the current commander name to the start of all messages logged to Discord. This option is suitable if you want a simple setup with a single channel and to differentiate between multiple accounts with no further effort.

## 2. Forum channel with commander names
To use a forum channel and start a new thread for each session, setup a forum channel on your Discord server, copy the webhook into the EDAM config as usual and then set `ForumChannel` to `true` in `afk_monitor.toml`. Finally, set `ThreadCmdrNames` to `true` to add the current commander name to the start of every thread title.

## 3. Separate channels/config
For complete flexibility with multiple accounts, AFK Monitor supports loading different configuration settings depending on the current commander name. This allows you to, for example, configure a different webhook, log levels and other features for each account.

Example usage in config:
```
["MY OTHER COMMANDER"]
Discord.WebhookURL = "https://your_webhook_url"
LogLevels.ScanHard = 1
```
Adding the above section to `afk_monitor.toml` would send logs for a commander named `MY OTHER COMMANDER` to the specified webhook, and also set log level for hard scans to 1. Almost every setting in the config can be configured per-commander this way.

> **Note:** Commander names are case-sensitive and the profile name must match the commander name exactly. Names with spaces must be encased in double quotes as per the example above.

## Running the game & AFK Monitor

By default AFK Monitor locks on to the most recent journal file it finds. So to run multiple accounts the standard procedure would be to run the game, then run the monitor and repeat for each account (note: loading into the game at least once is required for auto profile selection, main menu is not enough).

Alternatively, passing the `--fileselect` argument will present a list of recent journals on starting the monitor, so you can choose a different journal if desired. The easiest way to do this is to create a shortcut or batch file and add the argument to the end.