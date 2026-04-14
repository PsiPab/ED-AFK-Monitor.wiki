AFK Monitor uses features found in modern terminal emulators such as emojis, formatted text and more. For Windows users it is highly recommended to use the official [Windows Terminal](https://apps.microsoft.com/detail/9n0dx20hk701) by Microsoft which readily supports these features. Windows 11 includes Windows Terminal as standard, while Windows 10 users can install it from the link provided.

## Windows 10 Console Host (Command Prompt)
If for any reason you are on Windows 10 and cannot install Windows Terminal or similar, AFK Monitor does work with the old Windows 10 Console, albeit with these caveats:

* Emojis produce garbled output (cannot be fixed)  
* Formatted text produces garbled output (can be fixed - see below)  
* Live status is spammed to a new line every second (can be fixed - see below)

A fix for the last two issues is available from the [/extras](https://github.com/PsiPab/ED-AFK-Monitor/tree/main/extras). Simply download the .reg file, install it and reboot Windows to enable support for formatted text and the live status feature.

Alternatively if installing the .reg file is also not an option or the live status line is still causing issues, it can be disabled by setting `LiveStatus = false` under `[Settings]` in `afk_monitor.toml`.

### TL;DR
Windows 11? You're set. Windows 10? Install [Windows Terminal](https://apps.microsoft.com/detail/9n0dx20hk701). Linux? Any modern terminal should work.