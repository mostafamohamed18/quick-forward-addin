# Quick Forward – Outlook add-in

Team panel on the right of an email in the **new Outlook for Windows** (and Outlook on the web).

- **Reading an email:** click a name (or tick several / "Forward to whole team") → a ready
  `FW:` email opens with them in To, the original quoted, and the original email attached
  (with its files). Press **Send**.
- **After pressing Outlook's own Forward:** click names → they're added to To (or Cc). Press **Send**.
- Team list and options are in the ⚙ (saved to your mailbox).

## 1. Put it on GitHub Pages (once)
1. github.com → **New repository** → name it exactly **`quick-forward-addin`** → Public → Create.
2. **Add file → Upload files** → drag in everything from this folder
   (`taskpane.html`, `index.html`, `manifest.xml`, `.nojekyll`, `README.md` and the `assets` folder) → Commit.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch **main** / **(root)** → Save.
4. After ~1 minute, check https://mostafamohamed18.github.io/quick-forward-addin/taskpane.html opens.

## 2. Install in Outlook (once)
1. In new Outlook: **Apps** (left bar) → **Add apps**, or open https://aka.ms/olksideload in your browser.
2. **My add-ins** → **Custom Addins** → **Add a custom add-in** → **Add from File…** → pick `manifest.xml` → Install.
3. Open an email → **Quick Forward** button in the ribbon (or under **Apps** / the "…" menu) → panel opens on the right → click the **pin** so it stays.

It can take a few minutes (up to 24 h in some cases) before the button shows in the desktop app;
Outlook on the web shows it right away.

## Updating
Change files in the GitHub repo – Outlook picks up the new panel automatically.
Only re-install `manifest.xml` if the manifest itself changed.
