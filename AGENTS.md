# OpenWysiwyg

- Keep the default interface to the name, detected format, view switch, and Settings.
- Search and help content lives on its own pages (`markdown-to-html/`, `html-to-markdown/`,
  `html-viewer/`, `guide/`), linked from Settings. Each converter page must work as a tool
  and state its real limits. The editor itself stays free of this text.
- New controls and features belong behind opt-in settings. Do not add onboarding,
  subtitles, sample documents, advertisements, AI features, or promotional copy.
- Keep raw HTML, Markdown or plain text as the source of truth. Merely switching
  views must not rewrite it. Generated HTML is a separate read-only view.
- Copy HTML code writes actual markup as plain text. Copy formatted text is a
  separate action. Preserve the format and extension of downloaded source files.
- Never execute document scripts in the rendered editor. Keep sanitization and the
  isolated iframe's restrictive CSP and sandbox.
- Drafts stay in this browser. Do not add document uploads or analytics. The public
  host's gateway counts page visits; the guide says so.
- Embedding is for pages on the same computer only: keep that server on loopback.
- When embedded, preserve its iframe across host
  refreshes and navigation; full HTML documents keep their authored layout and styles.
- All editing dependencies are self-hosted. Keep GPL source downloads and license
  notices with every build; update the exact upstream source manifest on upgrades.
- Run `npm run check`, `npm run build`, and `npm test` for editor changes. Check the
  actual interaction at 1280×800 and 390×844. Preserve unrelated work.
