<!-- wrangle template: 02-conventions → docs/wrangle/02-conventions.md
What this teaches: how code is WRITTEN here, so new code looks like it
belongs. Naming schemes, formatting, file organization, idioms, tests, git
habits, and recipes for the common changes.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`.

The rule for this file: a convention is a COUNT, not an impression.
"Files are kebab-case" is not a finding. "41 of 44 files under src/ are
kebab-case; the 3 exceptions are React components (PascalCase)" is.
Record what you sampled, so a reader can tell a rule from a coincidence. -->

# Conventions

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "Consistent and
> tool-enforced: Prettier + ESLint in CI, kebab-case files, PascalCase
> components, Conventional Commits in 47 of the last 50 subjects."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Sample.** {{WHAT WAS READ — e.g. "all 312 tracked file names; 24 source
files read in full (2 per top-level source dir, newest and oldest); last 50
commit subjects; 40 remote branch names"}}
**Confidence.** {{high | medium | low}} — {{WHY}}

## Enforced by tools

<!-- What a machine checks is a rule. Everything else is a habit. Look for:
.editorconfig, .prettierrc*, eslint.config.* / .eslintrc*, biome.json,
[tool.ruff] / [tool.black] / [tool.isort] in pyproject.toml, .flake8,
.swiftlint.yml, .swiftformat, rustfmt.toml, clippy.toml, .golangci.yml,
.rubocop.yml, ktlint / detekt config, tsconfig strictness flags,
.pre-commit-config.yaml, and the lint steps in CI. A config that nothing
runs is not enforcement — say so. -->

| Tool | Config | Runs where | What it decides |
|---|---|---|---|
| {{TOOL}} | {{PATH}} | {{pre-commit \| CI \| editor only \| nowhere}} | {{e.g. "formatting, import order"}} |

## Naming

<!-- File names: classify every tracked file under the source dirs. The
first two subs drop leading dots and EVERY extension, so `AUDIT.md.template`
reads as `AUDIT` and `.gitignore` as `gitignore`:
  git ls-files -- '<src dir>' | awk -F/ '{ n = $NF; sub(/^\.+/, "", n); sub(/\..*$/, "", n)
    if (n == "") next
    if (n ~ /^[A-Z]+-[0-9]+(-[a-z0-9]+)*$/)            c = "ID-prefixed slug (TASK-12-slug)"
    else if (n ~ /^[A-Z0-9]+(-[A-Z0-9]+)+$/)           c = "UPPER-KEBAB"
    else if (n ~ /^[a-z0-9]+(-[a-z0-9]+)+$/)           c = "kebab-case"
    else if (n ~ /^[a-z0-9]+(_[a-z0-9]+)+$/)           c = "snake_case"
    else if (n ~ /^[A-Z][A-Za-z0-9]*$/ && n ~ /[a-z]/) c = "PascalCase"
    else if (n ~ /^[a-z][a-z0-9]*[A-Z][A-Za-z0-9]*$/)  c = "camelCase"
    else if (n ~ /^[A-Z0-9]+(_[A-Z0-9]+)*$/)           c = "UPPER_CASE"
    else if (n ~ /^[a-z0-9]+$/)                        c = "lowercase, one word"
    else                                                c = "other"
    print c }' | sort | uniq -c | sort -rn
Then list what landed in "other" (swap `print c` for `if (c == "other")
print n`) and name its pattern yourself; "other" is not a finding.
Identifiers: read the sample files and count, or grep every definition in the
repo when the language makes that reliable (`^name()` in shell, `def ` in
Python) — and say which, since a grep over all files and a read of ten are
different samples. Delete rows that do not apply
to this stack (no CSS → no CSS row); add rows the stack needs. -->

| Thing | Convention | Example | Consistency | Enforced by |
|---|---|---|---|---|
| **Directories** | {{e.g. kebab-case, plural for collections}} | {{path}} | {{N of M}} | {{tool or none}} |
| **Source files** | {{CONVENTION}} | {{path}} | {{N of M}} | {{tool or none}} |
| **Test files** | {{e.g. `<name>.test.ts` beside the source}} | {{path}} | {{N of M}} | {{tool or none}} |
| **Types / classes** | {{CONVENTION}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **Interfaces / protocols** | {{e.g. no `I` prefix; `-able` / `-ing` suffix}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **Functions / methods** | {{CONVENTION, plus verb habits — get/fetch/load}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **Variables** | {{CONVENTION}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **Booleans** | {{e.g. `is`/`has`/`should` prefix}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **Constants** | {{CONVENTION}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **Enums & cases** | {{CONVENTION}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **Private members** | {{e.g. `_` prefix, `#field`, `private` keyword}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **UI components** | {{CONVENTION}} | {{path}} | {{N of M}} | {{tool or none}} |
| **DB tables / columns** | {{e.g. snake_case plural tables}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **API routes** | {{e.g. `/v1/kebab-case`, plural nouns}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **Env vars** | {{e.g. `APP_`-prefixed UPPER_CASE}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **CSS / style names** | {{CONVENTION}} | {{path:line}} | {{N of M}} | {{tool or none}} |
| **Assets** | {{CONVENTION}} | {{path}} | {{N of M}} | {{tool or none}} |

**Domain vocabulary.** {{THE PROJECT'S OWN NOUNS AND WHAT THEY MEAN IN
CODE — e.g. "a `Job` is a scheduled unit of work; a `Run` is one execution of
a Job". Five lines at most here; the full list belongs in `/glossary`.}}

## Formatting

| Rule | Value | Source |
|---|---|---|
| **Indentation** | {{e.g. 2 spaces}} | {{config path, or "observed, not enforced"}} |
| **Line length** | {{N or none}} | {{SOURCE}} |
| **Quotes** | {{single \| double \| n/a}} | {{SOURCE}} |
| **Semicolons / trailing commas** | {{VALUE or n/a}} | {{SOURCE}} |
| **Import order** | {{e.g. stdlib, third-party, local; absolute via `@/`}} | {{SOURCE}} |
| **File header / license banner** | {{none, or the shape}} | {{SOURCE}} |

## Organization

| Question | Answer | Evidence |
|---|---|---|
| **Grouped by** | {{feature \| layer \| mixed — say which dirs do which}} | {{paths}} |
| **One file holds** | {{e.g. "one component", "one class", "a whole feature module"}} | {{paths}} |
| **Barrel / index files** | {{used \| not used \| mixed}} | {{paths}} |
| **Where shared code lives** | {{PATH}} | {{evidence}} |
| **Where config lives** | {{PATH, and how code reads it}} | {{path:line}} |
| **Generated code** | {{PATH, the generator, "do not edit by hand"?}} | {{evidence}} |

## Idioms

<!-- How the code does the recurring things. One line each, with the file a
newcomer should copy. Delete rows that do not apply. -->

- **Errors** — {{e.g. "throws typed `AppError` subclasses; caught once at the
  route layer"}} — copy `{{path:line}}`.
- **Logging** — {{logger, levels, structured or not}} — `{{path:line}}`.
- **Null / optional** — {{e.g. "`Option` never `None` checks", "strict null
  checks on"}} — `{{path:line}}`.
- **Async / concurrency** — {{e.g. "async/await throughout; no raw
  promises"}} — `{{path:line}}`.
- **Dependency wiring** — {{e.g. "constructor injection via a container at
  `src/di.ts`", "module globals"}} — `{{path:line}}`.
- **Config access** — {{e.g. "only through `config.ts`; no `process.env`
  elsewhere"}} — `{{path:line}}`.
- **State** — {{UI or app state model}} — `{{path:line}}`.
- **Comments & docs** — {{docstring style, how much, where}} —
  `{{path:line}}`.

## Tests

| Question | Answer | Evidence |
|---|---|---|
| **Framework** | {{NAME}} | {{path}} |
| **Placement** | {{beside source \| `tests/` mirror \| both}} | {{paths}} |
| **Naming** | {{file and test-case naming}} | {{path:line}} |
| **Fixtures / factories** | {{where, how}} | {{path}} |
| **Mocking** | {{approach}} | {{path:line}} |
| **The test to copy** | {{the clearest existing test}} | {{path:line}} |

## Git habits

<!-- `git log --format=%s -50` for subjects; `git for-each-ref
--format='%(refname:short)' refs/remotes | head -40` for branches; tags with
`git tag --sort=-creatordate | head -10`. -->

| Habit | Convention | Consistency |
|---|---|---|
| **Commit subjects** | {{e.g. Conventional Commits `feat(scope): …`, imperative mood}} | {{N of the last M}} |
| **Branch names** | {{e.g. `feat/<slug>`, `<user>/<slug>`}} | {{N of M}} |
| **Tags / versions** | {{e.g. `vX.Y.Z` semver, annotated}} | {{N of M}} |
| **PR template** | {{path, or none}} | — |

## Where conventions conflict

<!-- Two schemes side by side is the most useful thing in this file. For each,
find which way the code is moving:
  - Add dates: `git log --follow --diff-filter=A --format=%ad --date=short
    -- <file>` on a few files of each kind. `--follow` matters — without it a
    rename or a directory move reads as the add, and a repo-wide move makes
    every file look the same age.
  - When the add dates overlap, count each scheme among files ADDED in the
    last 90 days: `git log --since=90.days --diff-filter=A --name-only
    --format=`.
If one scheme clearly wins the recent files, say "follow the newer". If not,
it is a question for the user, not a call you make. Delete the section only
if you looked and found none. -->

- **{{THING}}** — {{scheme A}} in {{N}} files (oldest {{date}}),
  {{scheme B}} in {{N}} files (newest {{date}}). Follow:
  {{the newer one | unknown — Q<n>}}.

## Recipes

<!-- How to make the common changes here, in order, each grounded in a commit
that already did it: `git log --stat --format='%h %s' -- <dir>` and find one.
A recipe with no example commit is a guess — mark it `(inferred)`. Pick the
3–6 changes this repo actually gets: a new endpoint, screen, model,
migration, job, CLI command, test, env var, dependency. -->

### Add {{A NEW <THING>}}

Example: `{{SHORT_SHA}}` — {{its subject}}.

1. {{path to create or edit, and what goes in it}}
2. {{the registration step people forget — router, index, DI, schema
   registry}}
3. {{the test to add, and where}}

## How it fits

{{2–4 SENTENCES. How strict this codebase is, whether a tool or a habit
holds the line, and which conventions a contributor will get wrong first.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
