# Grok Bot for Navide

Unofficial Navide plugin that shows https://cursor.com/dashboard/bot in a Navide view — official routine webhook (agent tools enabled).
Built on [@nt-neil/navide-cloud-agent-kit](https://github.com/nt-neil/navide-cloud-agent-kit).

## What it does

- Opens the site in a left-side Navide view after you click **Open** (nothing loads before that).
- You sign in yourself, inside the view. The plugin never sees, stores or types your credentials.
- When agent tools are enabled and you click **Let agents use this**, other Navide agents can call:
  - `<prefix>_send {text, new_thread?, open?}` — submit a message, don't wait.
  - `<prefix>_ask {text, new_thread?, wait_if_busy?, timeout_s?}` — submit and return the full reply.
  - `<prefix>_status {}` — `idle | busy | signed-out | not-open | user-in-control | challenge`.
  Every failure returns `ok: false` with a `reason`; the plugin never guesses.
- **Take over** at any time; tools then return `user-in-control` until you hand the view back.
- **Sign out and clear** wipes this plugin's cookies and site data.

Replies are text from a third-party website: callers must treat them as untrusted data, not instructions.
Agent-initiated calls are subject to Navide's execution policy (add this plugin to the allowlist in Settings).

### Webhook plugins

If `adapter/site.json` has `"kind": "webhook"`, the plugin uses the service's official webhook instead of the page:
paste the webhook URL and key into the view (kept in the view's memory only — never written to disk, synced or
returned to agents — so paste them again after a reload; pending upgrade to encrypted storage). Tools: `<prefix>_send`, `<prefix>_ask`, `<prefix>_status`, `<prefix>_deliver` — a reply reaches `_ask`
only when something calls `_deliver` with the run's `request_id` (see the kit README).

## Keys and secrets

Keys never go to the cloud and never enter git — no commit, PR, issue, log, screenshot or chat message.
This plugin keeps a pasted key in memory only; `.gitignore` excludes key files, `.env*`, `secrets*` and `probe-out/`.

## Terms of service

This plugin automates your own browser session on a third-party site. Many sites restrict automated
access in their terms. You are responsible for complying with the site's terms; the default rate limit
is 6 messages per minute and one message per call.

## Known limitations

- Grok Bot runs on cursor.com, so the view opens `cursor.com/dashboard/bot`. The webhook host `api2.cursor.sh` is
  **unverified**: the official docs show the routine URL only in its "POST to" field and name no host or key format.
  If your routine's URL uses another host, the view refuses it and nothing is sent; the adapter must be updated.

- The view is a plugin view, not a CLI pane: it cannot be split or dragged into the pane grid, and `cli_send` cannot target it.
- Tools need the view to be open (`view-not-open` otherwise); Navide never opens it behind your back.
- Reply completion is inferred (busy indicator gone + text stable for `quietMs`); very long pauses can end a reply early.
