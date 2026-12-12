# Changelog

## 1.0.0 (2026-11-18)

First public release of the unofficial Grok Bot plugin for Navide.

- Opens from its tab, with an icon, in the row at the top of the left sidebar; the site shows in its own Navide window.
- Shows https://cursor.com/dashboard/bot in a Navide view; you sign in with your own account.
- Agent tools `grokbot_send`, `grokbot_ask`, `grokbot_status`, `grokbot_deliver` start routine runs through the routine's official webhook (at most 6 a minute, 200 an hour).
- The webhook URL and key are stored with Navide's encrypted per-plugin secrets on this computer.
- Built on `@nt-neil/navide-cloud-agent-kit` 1.1.0.
