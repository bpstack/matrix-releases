# Matrix — Downloads

> A free desktop app for developers: what is pending in each project, encrypted passwords,
> documentation and system cleanup.

**Website:** [matrix-app.stackbp.es](https://matrix-app.stackbp.es)

This repository hosts the **downloadable installers** for Matrix Desktop.
The application source code lives in a separate private repository — only release binaries
are published here.

---

## 📥 Download

Get the latest version from the **[Releases](https://github.com/bpstack/matrix-releases/releases/latest)** page.

| Platform                 | File                 | How to install                                                                                          |
| ------------------------ | -------------------- | ------------------------------------------------------------------------------------------------------ |
| 🪟 **Windows**           | `Matrix-*.Setup.exe` | Double-click to install. SmartScreen may warn _"unknown publisher"_ — click **More info → Run anyway**. |
| 🐧 **Linux** (Debian/Ubuntu) | `matrix_*.deb`   | `sudo dpkg -i matrix_*.deb`, then launch **Matrix** from your app menu or run `matrix`.                 |

> 🍎 There is no macOS version.

### ⚠️ About the Windows SmartScreen warning

The Windows installer is not code-signed yet, so SmartScreen shows an _"unknown publisher"_
notice. This is expected and does not mean the app is unsafe. To proceed: **More info → Run anyway**.

---

## ✨ What is Matrix?

- 📁 **Projects** — what each repository has uncommitted or unpushed, read from git, plus its roadmap
  phases and open tasks. Each computer shows only the projects it has.
- 🔐 **Passwords** — a local vault behind a master password, with import from other managers and an
  encrypted Excel export.
- 📝 **Documentation** — Markdown notes in folders, with search.
- 🖥️ **System** — finds what takes up space on your development machine. What you remove goes to a
  quarantine, and you can restore it until you empty it.

No account and no Matrix server. It works offline. It goes online only for specific things: checking a
remote when you ask, looking for updates, checking dependencies and your services, and developer news.

> Ideas, tasks and planning were removed in v2.0.0.

---

## 🔒 Privacy

Your data lives in a SQLite database on your computer. Passwords and their notes are encrypted with
AES-256-GCM; account names, domains, usernames, documents and projects are not.

To use several computers, Matrix can copy its database to a folder that your own cloud client syncs.
It is optional, and it only runs when you ask.

---

## 📦 Releases

Each release includes the Windows installer (`.exe`), the files Windows needs to update from the app
(`.nupkg` and `RELEASES`), and the Linux `.deb`. Matrix tells you when there is a new version. See the
[Releases page](https://github.com/bpstack/matrix-releases/releases) for version history.
