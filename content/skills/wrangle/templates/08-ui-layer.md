<!-- wrangle template: 08-ui-layer → docs/wrangle/08-ui-layer.md
What this teaches: the component tree, state, styling and routing — and where business logic leaks into views.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo.
If this area does not exist in the repo, do not write this file: say so in
README.md's "What I couldn't audit" instead. -->

# UI layer

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "SwiftUI with one ObservableObject per screen; navigation is a single enum router."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Shape

| Concern | Approach | Anchored at |
|---|---|---|
| **Component model** | {{e.g. React function components, SwiftUI views, Compose}} | {{path}} |
| **State** | {{local \| store \| server-cache — which library}} | {{path:line}} |
| **Styling** | {{e.g. Tailwind, CSS modules, design-system package}} | {{path}} |
| **Routing / navigation** | {{approach}} | {{path:line}} |
| **Design system / shared components** | {{path, or none}} | {{path}} |

**Logic in views.** {{where business logic lives in UI code, with path:line, or "none found"}}

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. Where a new screen or component goes, and what it must be wired into.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
