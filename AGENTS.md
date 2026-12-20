# Obsidian vault workflow

These instructions apply to the main agent and every subagent working in this vault. Include this rule when delegating or resuming vault work, including when a subagent starts in a subfolder or without chat history.

- Use direct filesystem access to read, search, create, edit and validate Obsidian content, including Markdown notes, YAML properties, attachments and `.base` files. Use vault-relative paths for internal links.
- Keep routine vault work out of the Obsidian UI and MCP. Use another method only if the user requests it or the task requires an app-only capability, such as checking a rendered layout. If the files are inaccessible, report the limitation before switching methods. Browser tools remain appropriate for web research.
- Coordinate writes so only one agent edits a given file at a time. Read the latest version before editing and apply targeted changes. If a file changes during the task, reread it and preserve the other edits. If you know the user has unsaved changes, wait for them to be saved before editing that file.
- Preserve existing formatting, properties and links. Leave `.obsidian/` settings and workspace state alone unless the task specifically concerns them.
- Verify changes from disk. Check affected internal links, YAML and Base view fields as applicable. Distinguish file checks from any visual verification.
