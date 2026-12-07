HOUSEHOLD LEDGER - phone and computer app

What this is
  An app version of the Household Ledger. Once it is on a website, anyone
  can open the link, tap "Add to Home Screen" or "Install", and use it like
  an app: its own icon, full screen, works without internet. No account is
  needed. Each person's data stays on their own device.

Files (keep them together in one folder)
  index.html             the app
  manifest.webmanifest   app name, icon and colours
  sw.js                  lets the app work offline
  icon-*.png, apple-touch-icon.png   app icons

STEP 1 - Put it online once (free, about 5 minutes; only you need an account)
  Option A: GitHub Pages
    1. Sign in at github.com, or create a free account.
    2. New repository -> name it e.g. household-ledger -> Public -> Create.
    3. "uploading an existing file" -> drag in ALL the files from this
       folder (not the folder itself) -> Commit changes.
    4. Settings -> Pages -> Source: "Deploy from a branch" -> Branch: main,
       folder / (root) -> Save.
    5. After a minute your link appears there, like
       https://YOUR-NAME.github.io/household-ledger/
  Option B: Netlify (app.netlify.com/drop), Cloudflare Pages, or any
    website that serves files over https. Upload the same files.

  The link must start with https:// or the app cannot install or work
  offline. The code is public on GitHub, but nobody's ledger data is in it:
  entries are saved only on each person's own device.

STEP 2 - Install on each phone or computer
  iPhone / iPad:  open the link in Safari -> Share button -> "Add to Home
                  Screen" -> Add.
  Android:        open the link in Chrome -> menu (three dots) -> "Install
                  app" or "Add to Home screen".
  Computer:       open the link in Chrome or Edge -> install icon in the
                  address bar -> Install.
  Then open it from the new "Ledger" icon.

Good to know
  - Data is saved on that device only. Phone and laptop do not sync.
  - Back up now and then: Utilities -> Download backup (on phones this opens
    the share sheet: save it to Files, Google Drive or WhatsApp).
    "Restore from file" brings it back on any device.
  - Deleting the app or clearing the browser's site data deletes the ledger,
    so back up first.
  - Updates: upload new files to the same place; apps pick them up the next
    time they open with internet.
