---
name: artifact-workbench
description: "Use when creating HTML or Markdown artifacts for Artifact Workbench so they render, review, save, and hand off cleanly."
---
# Creating artifacts for Artifact Workbench

Artifact Workbench is an artifact viewer and review app for opening AI-created HTML and Markdown artifacts on iPhone and iPad. It displays artifacts in a mobile review surface, with HTML rendered in a constrained mobile WebView-style environment.

Use this skill when the user wants an artifact that should work well inside that viewer: readable on mobile, self-contained where possible, explicit about any special capabilities, and easy to review, save, and hand off for the next edit.

Your job is to produce the artifact itself, not a surrounding website, app shell, or editor.

## Authoring contract

Create a self-contained HTML or Markdown artifact for review in Artifact Workbench.

Requirements:
- Use a clear title, useful headings, and concise sections.
- Make it read like a polished document, report, guide, or brief.
- Prefer no remote dependencies. Inline essential styles and avoid external scripts, fonts, images, and APIs unless truly required.
- If the artifact needs special capabilities, declare them explicitly with `tml-requires` using only these tokens: `local-script`, `local-storage`, `local-data`, `network`.
- When multiple capabilities are required, list them as comma-separated tokens, for example `local-script, local-storage`.
- For HTML, put the declaration in `<meta name="tml-requires" content="...">`.
- For Markdown, put `tml-requires: ...` in YAML frontmatter before the first heading, for example:
  ```
  ---
  tml-requires: local-script, local-storage
  ---
  ```
- If no special capabilities are needed, omit `tml-requires`; an empty value is also acceptable.
- Use `local-script` for any JavaScript, even inline JavaScript; use `local-storage` if the artifact reads or writes browser localStorage/sessionStorage, but do not assume persistence across app sessions; use `local-data` only if the artifact depends on same-folder companion files; use `network` only if the artifact must fetch remote resources.
- Include `<meta name="viewport" content="width=device-width, initial-scale=1">` in HTML.
- Use a responsive, single-column default layout that works on narrow phone screens; avoid fixed-width containers and tiny controls.
- Keep the core content readable without JavaScript running; scripts should enhance the artifact, not reveal its main content.
- Keep scripts and data requirements easy for a mobile reviewer to understand.
- Do not build a full app shell, editor, or website builder. Produce the artifact itself.

If future revision context would help, add a `# TML Artifact Handoff` section with concise notes about what changed, open questions, or what a future agent should preserve.

## Output expectations

When producing an artifact:
- Return the complete artifact content, not commentary about the artifact.
- If saving to a file, use a clear `.html` or `.md` filename.
- Avoid placeholders unless the user explicitly asked for a template.
- Include a short `# TML Artifact Handoff` section only when revision context would help a future edit.

## Minimal HTML skeleton

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="tml-requires" content="">
  <title>Artifact Title</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.5;
      margin: 0;
      padding: 1.25rem;
    }

    main {
      max-width: 48rem;
      margin: 0 auto;
    }
  </style>
</head>
<body>
  <main>
    <h1>Artifact Title</h1>
  </main>
</body>
</html>
```

Adapt the skeleton to the artifact, but keep the viewport metadata, readable type, and mobile-first layout.

## Do not

- Link to remote CSS frameworks for ordinary styling.
- Fetch remote images unless network access is essential and declared.
- Hide core content behind JavaScript.
- Generate multi-file bundles unless `local-data` is declared and the companion files are clearly explained.
- Build navigation chrome that duplicates the Artifact Workbench app UI.

## Review checklist

Before handing off:
- [ ] The artifact has a clear title.
- [ ] It is readable on a narrow mobile screen.
- [ ] HTML includes viewport metadata.
- [ ] It has no unnecessary external dependencies.
- [ ] Any required capability is declared with `tml-requires`, and the declaration matches actual usage.
- [ ] Markdown has clear headings and no app-specific assumptions unless stated.

---

## Maintainer note

This file is also published from inside Artifact Workbench via **Add to your AI**.
It is generated from the app's canonical authoring contract
(`TMLArtifactSkill` in `TMLMobile/Core/ArtifactCore.swift`); edit the contract
there and keep this copy in sync.

Contract version: 2.
