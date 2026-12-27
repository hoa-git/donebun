# Donebun for Claude Code

A small pixel pet that lives just above your Windows taskbar. It cheers when Claude Code finishes a task and waves a "!" when Claude is waiting for your answer, so you can work in another window without checking the terminal.

![Donebun walking, typing along, then cheering when Claude is done](media/demo.gif)

**Windows 10 or 11, 64-bit.** The pet is a free app. This repository is the Claude Code plugin that connects to it.

## Install

1. Download **Donebun Lite** (free) from [hoakit.itch.io/donebun-lite](https://hoakit.itch.io/donebun-lite), unzip it and run `Donebun.exe`. The app is not code-signed, so Windows asks the first time: click "More info", then "Run anyway".
2. In Claude Code, run:

```text
/plugin marketplace add hoa-git/donebun
/plugin install donebun@hoakit
/reload-plugins
```

3. Give Claude a short task. When it finishes, the pet cheers "Claude is done!".

Already pasted the hooks from the tray menu into `settings.json`? You do not need the plugin too.

## What the plugin does

It adds three hooks and nothing else: no skills, no commands, no extra tokens in your context. See [hooks/hooks.json](hooks/hooks.json).

| Claude Code event | What the pet does |
|---|---|
| `Stop` | cheers: Claude finished |
| `Notification` | waves "!": Claude needs your answer |
| `StopFailure` | looks worried: the turn ended on an API error |

Each hook is one `curl.exe` call to `127.0.0.1:47321`, on your own computer. If the pet is closed, nothing happens and Claude Code carries on. The lines work in Git Bash and in PowerShell, the two shells Claude Code uses for hooks on Windows.

## Privacy

The app and the plugin send nothing to the internet. The pet keeps only which tool called and whether it was "done", "needs you" or "error". It notices that you are active, never which keys you press.

## Good to know

- The plugin uses the default port, 47321. If you changed the port in the tray menu, use **Tray icon > Port > Copy hook for Claude Code** instead of the plugin.
- The plugin is MIT. The app is free to use but closed source.
- A [paid version](https://hoakit.itch.io/donebun) ($3.99) adds a second pet, Codex and Cursor setup, and a Mac build for Apple Silicon.

Remove it any time with `/plugin uninstall donebun@hoakit`.

Problems or ideas: open an issue here.
