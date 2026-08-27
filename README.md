# Interview Prep

A set of Markdown study guides — one per job description — plus a single local
HTML viewer that renders whichever one you pick, lets you narrow it down to the
topics relevant to that interview, and remembers your progress.

## Files

| File | What it is |
|---|---|
| `interview-prep-fullstack-js.html` | The viewer. Open this in a browser. |
| `docs-manifest.json` | The list of prep files the viewer's "Job description" dropdown shows. |
| `interview-prep-source.md` | Prep content — Fullstack JS / GraphQL / TypeScript / Next.js. |
| `driveway-backstage-prep.md` | Prep content — Backstage.io / Cotality Driveway. |
| `*.md` (any new one you add) | One prep file per job description — see below. |

Each `.md` file is fully self-contained (its own numbered sections 1, 2, 3…).
Nothing gets merged — the viewer loads exactly one file at a time, and you
switch between them from the dropdown.

## Running it

Browsers block a local HTML file from `fetch()`-ing another local file for
security reasons, so this needs a tiny local server — it does **not** work by
just double-clicking the HTML file.

```bash
cd /path/to/this/folder
npx serve .
# or: python3 -m http.server 8000
```

Then open the URL it prints (e.g. `http://localhost:3000`) and pick a job
description from the dropdown.

## Adding a new JD prep file

1. **Create the `.md` file** in this folder, following the format rules below.
2. **Add one line to `docs-manifest.json`**:

   ```json
   { "file": "acme-platform-engineer-prep.md", "label": "Platform Engineer — Acme Corp" }
   ```

   That's the only change required to make it selectable in the dropdown —
   restart your local server (or just refresh the page) and it appears.

3. *(Optional, cosmetic)* Give its sections curated icons/pills instead of the
   generic 📌 fallback: open `interview-prep-fullstack-js.html`, find the
   `DOC_META` object near the top of the `<script>` block, and add an entry
   keyed by the filename:

   ```js
   "acme-platform-engineer-prep.md": {
     "1": {icon:"🚀", pill:"Core", sub:"Whatever section 1 covers"},
     "2": {icon:"🔧", pill:"Must Have", sub:"..."},
     // one entry per top-level section number
   },
   ```

   Skipping this step is fine — sections just render with a plain pin icon
   until you get around to it.

## Adding new topics to an existing file

Just add a new `## N. Title` section (or a new `### N.M Subtopic` inside an
existing one) at the end, or wherever makes sense, following the format below.
No changes to the HTML or manifest are needed — the viewer parses whatever
sections/subsections it finds in the file each time it loads it.

## Markdown format the viewer understands

The viewer has its own small Markdown parser (`parseMD` / `renderBlocks` in
the HTML's `<script>`), not a general-purpose one — content has to follow
these conventions to render correctly:

- **Top-level sections** — a line matching `## N. Title` (a literal number,
  period, space, then the title). This is what shows up as a topic in the
  sidebar. Numbers should be sequential starting at 1, but the parser doesn't
  actually enforce that — it just uses whatever number you give it as the id.

  ```markdown
  ## 5. Kubernetes Basics
  ```

- **Subsections** — a line matching `### N.M Subtopic Title` *inside* a
  section (`N` must match the enclosing section's number). These become the
  jump links under that topic in the sidebar nav.

  ```markdown
  ### 5.1 Pods, Deployments, Services
  ```

- **Mini-headings** inside a subsection — `#### Some Heading` (no numbering).
- **Code blocks** — standard triple-backtick fences, with or without a
  language tag (` ```ts `, ` ```bash `, ` ```yaml `, plain ` ``` `, etc.).
  Each one gets a "Copy" button automatically.
- **Tables** — standard GitHub-flavored Markdown tables (`| a | b |` rows with
  a `|---|---|` separator).
- **Blockquotes** — lines starting with `> `. The existing docs use this for
  a short "how to say this out loud in an interview" callout at the end of a
  subtopic — worth keeping as a convention, not required by the parser.
- **Checklists** — `- [ ] Not done yet` / `- [x] Done`. These render as
  clickable checkboxes and your checked/unchecked state is remembered
  per-document in the browser (`localStorage`).
- **Bulleted / numbered lists** — `- item` / `1. item`.
- **Inline formatting** — `` `code` ``, `**bold**`, `*italic*`,
  `[link text](url)`.
- **Q&A pattern** — the existing docs end most sections with a
  `### N.M Interview Q&A` subsection made of bold questions followed by a
  plain-paragraph answer:

  ```markdown
  **What is X and why does it matter?**
  Because...
  ```

  This is just a convention (bold paragraph + following paragraph), not a
  special syntax the parser treats differently — but it's a good pattern to
  copy for consistency across files.

Anything outside these patterns (a bare `### Some Heading` that isn't
`N.M`, a raw HTML tag, etc.) will either be silently dropped or rendered as
a plain paragraph rather than crash the page — so it's always safe to
experiment, just check the rendered result if you use something unusual.

## Choosing which topics to study for a given interview

Within whichever `.md` file is loaded, the sidebar has a **"Choose sections
for this job"** panel — checkboxes for every top-level section, plus
**All**/**None** shortcuts. Uncheck anything irrelevant to the interview
you're prepping for, then optionally name and **Save** that selection as a
reusable profile from the dropdown above it. Profiles, the active selection,
and checklist progress are all saved per-document, so switching to a
different JD's file never mixes up an unrelated job's selections.

## Troubleshooting

**"Could not load the content" error on open** — you're opening the HTML
file directly (`file://...`) instead of through a local server. See
[Running it](#running-it) above.

**A newly added `.md` file doesn't show up in the dropdown** — check it was
added to `docs-manifest.json` and that the JSON is still valid (a missing
comma between entries is the usual culprit).
