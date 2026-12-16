# Todoist Project Notes

A Tampermonkey userscript for the Todoist web app (app.todoist.com). It is a personal project and is not affiliated with or endorsed by Todoist or Doist.

## What it does

- Turns each project's description into an always-visible notes panel under the project title, with tabs (stored in the description as `=== Tab name ===` lines) and an Obsidian-style live-preview markdown editor.
- Adds a Home Notes page, version history for notes, and protection against Todoist's 16,383-character description limit.
- Rearranges the sidebar (Inbox and projects above Views) and adds a button to the add-task box that moves a task into a Gmail draft addressed to your Todoist Inbox, for use with Gmail's Schedule send.
- Every tweak beyond the notes panel can be switched off under "Project Notes settings" in Todoist's account menu. There is also a safe mode.

## Install

1. Install the [Tampermonkey](https://www.tampermonkey.net/) browser extension.
2. Open [todoist-project-notes.user.js](https://raw.githubusercontent.com/brynhopewell/todoist-project-notes/main/todoist-project-notes.user.js) and click Install.
3. Open Todoist and click into a project. The notes panel asks once for your Todoist API token (Todoist: Settings, Integrations, Developer).

Tampermonkey then updates the script automatically when a new version is published here.

## Privacy

Your API token and Todoist Inbox email address are kept in Tampermonkey's storage on your own machine. They are not in this file and are sent only to api.todoist.com. Version history, settings and folded sections are also stored per machine.

## Third-party code

The script bundles a minified copy of [CodeMirror 6](https://codemirror.net/) (MIT licence).
