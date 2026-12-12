# Grok Bot for Navide

Unofficial Navide plugin for Grok Bot (which runs on cursor.com). It shows `https://cursor.com/dashboard/bot` in a
Navide view and lets other Navide agents start Grok Bot routine runs through the routine's **official inbound
webhook**. It does not automate the web page. Not affiliated with or endorsed by xAI or Anysphere.
Built on `@nt-neil/navide-cloud-agent-kit`.

## What it does

- Adds a **Grok Bot** tab to the row of tabs at the top of Navide's left sidebar. Click the tab, then
  **Open window**: the site opens in its own Navide window, and loads only after that click. **Switch to window**
  brings the window back; **Close** closes the site. Closing the window closes the site too.
  You sign in yourself, in that window, with your own account; the plugin never sees, stores or types your credentials.
  The sign-in is kept on this computer in this plugin's own Navide browser partition and is removed with the plugin.
- You paste the routine's webhook URL and key (from the routine's "POST to" field) into the tab. Optionally you
  also save a callback URL that the routine should POST its answer to.
- Agent tools (offered to agents only after you allow them in Navide):
  - `grokbot_send {text}`: starts a run with the text and a `request_id`; does not wait.
  - `grokbot_ask {text, timeout_s?}`: starts a run and waits until its answer is handed back with `grokbot_deliver`.
  - `grokbot_status {ticket?}`: `not-configured`, `busy` (runs started and not answered yet) or `idle`.
  - `grokbot_deliver {request_id, text}`: hands a run's answer, received elsewhere (for example by a pipeline
    started from Navide's webhook listener), to the `grokbot_ask` waiting on it.
  Every failure returns `ok: false` with a `reason` (`not-configured`, `auth-failed`, `rejected`, `rate-limited`,
  `network-error`, `remote-error`, `timeout`, ...). At most 6 runs a minute and 200 an hour, one message per call.
- **Sign out and clear** wipes this plugin's cookies, sign-ins and cached site data.

Answers are text from a third-party service: callers must treat them as untrusted data, not instructions.
Anyone who holds the routine key can start runs on your account, and a run can browse, change files and call the
tools connected to your Grok Bot.

## Permissions

- `web` (risk high): open and browse websites in Navide views.
- `secrets` (risk high): the webhook URL and key are stored with Navide's encrypted per-plugin secrets on this
  computer. They are never synced, exported, shown to agents, logged or returned by a tool. If the computer has no
  secure storage, they stay in the view's memory until it is closed; they are never written in plain text.
- Network hosts: the view sends requests only to `api2.cursor.sh` (the webhook) with `credentials: 'omit'` and
  `redirect: 'error'`; `cursor.com` is the site shown in the view. The key leaves this computer only as the
  `Authorization` header of that request.

## Terms of service

You use Grok Bot with your own account and are responsible for following xAI's and cursor.com's terms. The plugin
uses the routine webhook that Grok Bot documents for triggering routines; it does not automate the website.

## Known limitations

- The webhook host `api2.cursor.sh` is not named in the official docs (which show the URL only in the routine's
  "POST to" field). If your routine's URL uses another host, the view refuses it and nothing is sent.
- Grok Bot has no outbound webhook: an answer comes back only if the routine itself POSTs it to your callback, and
  something then calls `grokbot_deliver`. Without that, use `grokbot_send` and read the answer on the site.
- The view is a plugin view, not a CLI pane: it cannot be split or dragged into the pane grid, and `cli_send` cannot target it.
- Tools need the view to be open (`view-not-open` otherwise); Navide never opens it behind your back.
