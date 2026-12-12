# Grok Bot for Navide

Unofficial Navide plugin that shows https://cursor.com/dashboard/bot in a Navide view. Display only: no automation and no agent tools.
Grok Bot runs on cursor.com. Not affiliated with or endorsed by xAI or Anysphere. Built on `@nt-neil/navide-cloud-agent-kit`.

## What it does

- Adds a **Grok Bot** tab to the row of tabs at the top of Navide's left sidebar. Click the tab, then
  **Open window**: the site opens in its own Navide window, and loads only after that click.
  **Switch to window** brings the window back; **Close** closes the site. Closing the window closes the site too.
- The tab shows **Please sign in** while the site is on a sign-in page, and **Complete the site check** while a
  bot check is showing. It never claims you are signed in: it cannot read the page.
- You sign in yourself, in that window, with your own account. The plugin never sees, stores or types your credentials.
- The sign-in is kept on this computer in this plugin's own Navide browser partition, separate from every other
  Navide plugin, and is removed when you remove the plugin.
- **Sign out and clear** wipes this plugin's cookies, sign-ins and cached site data.
- It never hands the page to agents, never runs script in the page and never reads the page's content; it only
  shows the page's address and sign-in state, which Navide reports for every view.

## Permissions

- `web` (risk high): open and browse websites in Navide views. Navide shows this permission and its risk before you
  install and asks you to confirm it a second time.

## Terms of service

You use the site with your own account and are responsible for following its terms. The plugin only displays the
site; it does not automate or scrape it.

## Known limitations

- The view is a plugin view, not a CLI pane: it cannot be split or dragged into the pane grid, and `cli_send` cannot target it.
- Some sign-in pages (for example "Continue with Google") may refuse embedded browsers; use another sign-in method if so.
- Bot checks (such as Cloudflare) are left to you to complete in the view.
