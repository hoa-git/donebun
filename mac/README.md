# Donebun for Claude Code on a Mac

Connects Claude Code to Donebun, a free desktop pet that cheers when Claude finishes a task and waves a "!" when Claude is waiting for your answer. For Macs with Apple Silicon.

1. Download **Donebun Lite** (free) from [hoakit.itch.io/donebun-lite](https://hoakit.itch.io/donebun-lite), unzip it and open it. macOS warns the first time: close the warning, then go to System Settings > Privacy & Security, scroll down and click "Open Anyway".
2. In Claude Code, run:

```text
/plugin marketplace add hoa-git/donebun
/plugin install donebun-mac@hoakit
/reload-plugins
```

It adds three hooks ([hooks/hooks.json](hooks/hooks.json)) and nothing else. Each is one `curl` call to `127.0.0.1:47321`, on your own computer. If the pet is closed, nothing happens. Everything else is in the [main README](https://github.com/hoa-git/donebun).
