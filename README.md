# practico-drill (PUBLIC)

Spanish driving-exam command trainer — hear DGT examiner commands in Castilian
Spanish and drill recognition-to-action. Self-contained `index.html`, no build,
no dependencies.

## Live

Once Pages is enabled (Settings → Pages → Deploy from `main`, `/root`):
`https://<your-user>.github.io/practico-drill/`

Open on any device; "Add to Home Screen" for an app icon. Best Spanish voices
in Chrome or Safari.

## Note

This repo is **public** so GitHub Pages can serve it free. It contains only the
app — nothing personal. Personal notes, trackers, and data live in the private
`ai-workspace` repo.

## Editing the deck

The command set is a single array at the top of `index.html`
(`const COMMANDS = [...]`). Edit there, commit, push — Pages redeploys.
