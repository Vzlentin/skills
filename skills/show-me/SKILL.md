---
name: show-me
description: Help the user understand the current topic visually with concise diagrams, code-shape sketches, and focused pages. Also renders Mermaid to SVG with Pele, for diagrams in files such as PR bodies and pages.
---

`{baseDir}` is the directory of this `SKILL.md`.

Help the user understand the current topic of conversation visually. Skip the preamble and keep prose brief. Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```tsx
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1)
  return `use the ${skillName} skill`
}
```

- For a visual UI, layout, state comparison, or concept too dense for Mermaid, make one focused page: a diagram, an infographic, or a short slide deck, whichever fits the point. Use real labels and data. Load the `artifacts` skill to build it, color it and open it.

- Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question.

## Diagrams in files

In the chat, Pi draws a ` ```mermaid ` block itself. A diagram for a file (a PR body, a page, an image) needs an SVG:

```sh
{baseDir}/mermaid.mjs /tmp/<name>.mmd /tmp/<name>.svg
{baseDir}/mermaid.mjs --large /tmp/<name>.mmd /tmp/<name>.svg   # for an artifacts page: larger text, the page gives the colors
```

- Pele is in the global npm folder (`npm root -g`). If it is missing, ask the user, and suggest `npm install -g pele`. Do not install it in a project or with `npx`.
- A parse error means the source is wrong. For example, `call`, `end`, `class`, `style`, `click` and `graph` cannot be node IDs.
- Do not wrap parallel lanes that have cross-lane edges in `subgraph` blocks: Pele stacks `subgraph` blocks sequentially into one wide strip (`LR`) or tall tower (`TB`). Write parallel chains as plain nodes so they sit side by side.
- Look at the SVG before you use it: add `--png`, and read the PNG path that it prints after the SVG path. The PNG is the whole SVG at twice its size. It needs Chrome, Chromium or Edge: set `CHROME=<path>` when it does not find one.
  - With no browser: `qlmanage -t -s 1600 -o /tmp /tmp/<name>.svg` on macOS, `rsvg-convert -w 1600 /tmp/<name>.svg -o /tmp/<name>.png` on Linux and WSL.
- Scripts import `renderMermaid(source, { large })` from `{baseDir}/mermaid.mjs`.

For an architecture or state diagram on a page that the user keeps, write the SVG by hand for a cleaner finish than Mermaid. It costs many edits, so do not use it for a quick view.

- Copy `{baseDir}/templates/bands.svg` (1340 px: bands of cards) or `{baseDir}/templates/states.svg` (640 px: a state machine). Keep its `<style>` and `<defs>`, and change the geometry and the labels.
- Give each diagram its own prefix in place of `rs-` or `f1-`: in the class of the `<svg>`, in each CSS variable and in each marker `id`. A page holds each SVG as it is, so two diagrams with one prefix break each other's arrows and colors.
- Take each color from the variables at the top of the `<style>`, so the diagram follows the page theme.
- SVG does not wrap text, and text set by hand overlaps often. Look at the diagram in the tiles of the `artifacts` check, fix it, and look again.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.
