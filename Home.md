# WindowsGSM Wiki

Welcome to the WindowsGSM wiki for the Shenniko WindowsGSM fork.

WindowsGSM is a Windows desktop app for installing, configuring, running, updating, backing up, and automating dedicated game servers.

This wiki is a friendly navigation page. The detailed documentation lives in the main repository so the docs stay versioned with the code.

## Quick Links

- [Repository](https://github.com/shenniko/WindowsGSM)
- [Releases](https://github.com/shenniko/WindowsGSM/releases)
- [Changes From Base](https://github.com/shenniko/WindowsGSM/blob/master/ChangesFromBase.md)
- [ToDo / Ideas](https://github.com/shenniko/WindowsGSM/blob/master/ToDo.md)
- [License](https://github.com/shenniko/WindowsGSM/blob/master/LICENSE)

## Getting Started

Use these pages if you are running or publishing WindowsGSM:

- [Publishing WindowsGSM](https://github.com/shenniko/WindowsGSM/blob/master/docs/Publishing.md)
- [Readiness Checks](https://github.com/shenniko/WindowsGSM/blob/master/docs/ReadinessChecks.md)
- [Steam Branches And Versions](https://github.com/shenniko/WindowsGSM/blob/master/docs/SteamBranches.md)
- [Backups](https://github.com/shenniko/WindowsGSM/blob/master/docs/Backups.md)
- [Crontab](https://github.com/shenniko/WindowsGSM/blob/master/docs/Crontab.md)

## Main Workflows

### Install A Server

Open:

```text
Servers > Install GameServer
```

Choose a game, enter a server name, optionally select a Steam branch/version for SteamCMD-backed games, then click Install.

Steam branch selection supports:

- public/default branch
- visible beta branches from Steam app info
- manual branch entry
- private branch password

More details:

[Steam Branches And Versions](https://github.com/shenniko/WindowsGSM/blob/master/docs/SteamBranches.md)

### Edit Server Config

Select a server and click:

```text
Edit Config
```

or double-click the server row.

This opens `Edit WindowsGSM.cfg`.

For plugins using `CustomServerSetting`, the edit window can show plugin-defined settings, dropdowns, backup fields, and built-in WindowsGSM config fields in a wider schema layout.

More details:

[CustomServerSetting](https://github.com/shenniko/WindowsGSM/blob/master/docs/CustomServerSetting.md)

### Update A Server

Click:

```text
Actions > Update
```

or enable:

```text
Update on Start
Auto Update
```

For Steam servers with a configured branch, WindowsGSM checks and updates the selected branch rather than always using the public branch.

Example log:

```text
Action: Update | Steam branch v2.4
Checking: Steam branch v2.4 build (20371871) => (22422094)
Server: Updated Steam branch v2.4 to build 22422094
```

### Back Up A Server

WindowsGSM supports backup folders, individual backup files, and retention through `maximumbackups`.

More details:

[Backups](https://github.com/shenniko/WindowsGSM/blob/master/docs/Backups.md)

### Schedule Tasks

Crontab CSV files can run Windows commands, server console commands, and RCON commands.

More details:

[Crontab](https://github.com/shenniko/WindowsGSM/blob/master/docs/Crontab.md)

## Plugin Authors

Plugin author docs:

- [Plugin Development](https://github.com/shenniko/WindowsGSM/blob/master/docs/PluginDevelopment.md)
- [CustomServerSetting](https://github.com/shenniko/WindowsGSM/blob/master/docs/CustomServerSetting.md)

Plugins are loaded from:

```text
plugins\<PluginName>.cs\<PluginName>.cs
```

Loaded plugins appear in the install/import game server lists with the plugin filename appended, for example:

```text
Windrose Dedicated Server [Windrose.cs]
```

## Troubleshooting

### Install says SteamCMD succeeded but WindowsGSM failed

SteamCMD can install files successfully while WindowsGSM still rejects the install because the plugin's expected server executable is missing.

For failed installs, check:

```text
servers\<serverId>\configs\InstallFailure.txt
```

This file records the selected game, branch, SteamCMD exit code, and validation error.

### First launch or setup issues

Run:

```text
Tools > Readiness Check
```

More details:

[Readiness Checks](https://github.com/shenniko/WindowsGSM/blob/master/docs/ReadinessChecks.md)

### Plugin failed to load

Check:

```text
logs\plugins
```

Then verify the plugin folder and file names match:

```text
plugins\Example.cs\Example.cs
```

## Documentation Source

The repository docs are the source of truth:

[Documentation Index](https://github.com/shenniko/WindowsGSM/blob/master/docs/Documentation.md)

If a wiki page and repo doc disagree, trust the repo doc for the branch/version you are using.
