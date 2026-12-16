# Notes for whoever edits this repository

- `todoist-project-notes.user.js` is the whole userscript and is what Tampermonkey installs. Machines update from the raw `main` copy of that file, so **anything pushed to `main` goes live** on every machine within about a day (or at once via Tampermonkey's "Check for userscript updates").
- **Bump `@version` on every change**, or Tampermonkey will not pick it up.
- **Never change `@name` or `@namespace`.** Together they identify the script; changing either makes Tampermonkey treat it as a new script and the stored API token, version history and settings are orphaned.
- **No secrets or personal data in the file.** The Todoist API token and Inbox email address live in Tampermonkey storage only.
- The file starts with a minified CodeMirror 6 bundle (the `var TPNCM=...` statement, which contains real newlines inside template literals). The readable script proper follows it, in one IIFE. Edit the readable part directly. The un-minified source of the editor bundle is not in this repository yet.
- Run `node --check todoist-project-notes.user.js` before committing.
- The owner wants British English, whole files (never snippets to paste), and a plain statement of what was tested live versus not.
