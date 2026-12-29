# Donebun for Claude Code

A small pixel pet that lives just above your Windows taskbar or Mac Dock. It cheers when Claude Code finishes a task and waves a "!" when Claude is waiting for your answer, so you can work in another window without checking the terminal.

![Donebun walking, typing along, then cheering when Claude is done](media/demo.gif)

**Windows 10 or 11 (64-bit), or a Mac with Apple Silicon.** The pet is a free app. This repository holds the Claude Code plugins that connect to it: `donebun` for Windows, `donebun-mac` for Mac.

## Install

1. Download **Donebun Lite** (free) from [hoakit.itch.io/donebun-lite](https://hoakit.itch.io/donebun-lite), unzip it and open it. The app does not carry a paid Microsoft or Apple certificate, so the first time:
   - Windows: click "More info", then "Run anyway".
   - Mac: open it once and close the warning. Then go to System Settings > Privacy & Security, scroll down and click "Open Anyway".
2. In Claude Code on Windows, run:

```text
/plugin marketplace add hoa-git/donebun
/plugin install donebun@hoakit
/reload-plugins
```

On a Mac, the second line is `/plugin install donebun-mac@hoakit`.

3. Give Claude a short task. When it finishes, the pet cheers "Claude is done!".

Already pasted the hooks from the tray menu into `settings.json`? You do not need the plugin too.

## What the plugin does

It adds three hooks and nothing else: no skills, no commands, no extra tokens in your context. See the [Windows hooks](hooks/hooks.json) and the [Mac hooks](mac/hooks/hooks.json).

| Claude Code event | What the pet does |
|---|---|
| `Stop` | cheers: Claude finished |
| `Notification` | waves "!": Claude needs your answer |
| `StopFailure` | looks worried: the turn ended on an API error |

Each hook is one `curl` call to `127.0.0.1:47321`, on your own computer. If the pet is closed, nothing happens and Claude Code carries on. The Windows lines work in Git Bash and in PowerShell, the two shells Claude Code uses for hooks there.

## Privacy

The app and the plugin send nothing to the internet. The pet keeps only which tool called and whether it was "done", "needs you" or "error". It notices that you are active, never which keys you press.

## Good to know

- Install the one for your system, not both.
- The plugin uses the default port, 47321. If you changed the port in the tray menu, use **Tray icon > Port > Copy hook for Claude Code** instead of the plugin.
- The plugins are MIT. The app is free to use but closed source.
- A [paid version](https://hoakit.itch.io/donebun) ($3.99) adds a second pet and ready-made setup for Codex and Cursor.

Remove it any time with `/plugin uninstall donebun@hoakit` (`donebun-mac@hoakit` on a Mac).

Problems or ideas: open an issue here.
