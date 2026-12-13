<!-- wrangle template: 01-platform → docs/wrangle/01-platform.md
What this teaches: what the code IS. Platform, languages, frameworks,
toolchain, every runnable thing, and the commands that drive the dev loop.
Every later area is read through this one, so it is filled first.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo. -->

# Platform & language

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "A TypeScript monorepo:
> a Next.js 14 web app and a Node 20 worker sharing one Postgres schema,
> built with pnpm workspaces."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Platform

<!-- The value goes into CLAUDE.md's `**Platform:**` line in the Ready phase,
so use its vocabulary: ios | web | python | android | backend | universal.
More than one is written `web + python`. When nothing else fits — a shell
toolkit, a docs site, a stack the Element has no platform files for — the
answer is `universal` (only the unprefixed rule files apply), not `unknown`.
Say in Evidence why nothing narrower fits. -->

| Field | Value | Evidence |
|---|---|---|
| **Declared platform** | {{ios \| web \| python \| android \| backend \| universal, or a `+` list}} | {{path:line or manifest that proves it}} |
| **Repo kind** | {{app \| service \| library \| CLI \| monorepo \| infra \| docs}} | {{evidence}} |
| **Deploys as** | {{e.g. container image, static site, App Store build, PyPI package, nothing}} | {{evidence}} |
| **Monorepo / workspaces** | {{none, or the tool + the workspace globs}} | {{e.g. `pnpm-workspace.yaml:1`}} |

## Languages

<!-- From `git ls-files`, not from guessing. Count files per extension, then
lines for the top few:
  git ls-files | awk -F/ '{ n = $NF
    if (n ~ /^\.[^.]*$/) e = "(dotfile)"; else if (n !~ /\./) e = "(no extension)"
    else { e = n; sub(/^.*\./, "", e) }
    print e }' | sort | uniq -c | sort -rn | head -20
  git ls-files -z -- '*.<ext>' | xargs -0 wc -l | tail -1
Files with no extension are often scripts; their language is in the shebang:
  git ls-files | awk -F/ '$NF !~ /\./' | while IFS= read -r f; do head -1 "$f"; done | sort | uniq -c | sort -rn
Drop generated, vendored and lock files from the role column's reasoning,
and say you did. -->

| Language | Files | Lines (approx.) | Role in this repo |
|---|---|---|---|
| {{LANGUAGE}} | {{N}} | {{N}} | {{e.g. "all application code", "build scripts only", "generated client"}} |

**Generated / vendored code excluded.** {{paths, or "none found"}}

## Frameworks & runtimes

<!-- Only load-bearing ones — the ones that change how a reader reads the
code. The full inventory with doc URLs goes in 14-dependencies.md. -->

<!-- A language with no framework (plain bash, stdlib Python) is one row:
the runtime itself, its minimum version, and its reference manual as Docs. -->

| Framework / runtime | Version | Pinned where | Docs |
|---|---|---|---|
| {{NAME}} | {{VERSION}} | {{e.g. `package.json:12`}} | {{URL}} |

## Toolchain pins

<!-- Look for: .nvmrc .node-version .tool-versions .python-version
runtime.txt .ruby-version .java-version rust-toolchain(.toml) global.json,
`engines` in package.json, `requires-python`, the `go` directive in go.mod,
swift-tools-version in Package.swift, the Xcode version CI selects. A version
that only CI pins is still a pin — say so. -->

| Tool | Required version | Pinned in | Enforced? |
|---|---|---|---|
| {{TOOL}} | {{VERSION}} | {{FILE:LINE}} | {{yes — how \| no — advisory only}} |

**Package manager.** {{NAME + VERSION}} — lockfile `{{PATH}}`.
{{One line if more than one lockfile exists, and which one is live.}}

## Runnable things

<!-- Every process this repo can start: servers, apps, workers, CLIs, cron
jobs. Each one becomes a runtime stamp in the Ready phase, built from the
matching `.claude/runtimes/_template-<kind>.md`. Kind is one of:
dev-server (has a port) | mobile-app (build-and-run) | worker (long-running,
no port) | script (one-shot).
A family of one-shot scripts in one directory with one calling convention
(`bin/check-*`, `scripts/*.py`) is ONE row named for the family, with the
member count — not twenty rows. Only things a developer runs while working
get a runtime stamp in Ready; a script that IS the product (an installer the
project ships) is listed here and marked "product, not dev loop". -->

| Name | Kind | Entry point | Started by | Port |
|---|---|---|---|---|
| {{kebab-case-name}} | {{dev-server \| mobile-app \| worker \| script}} | {{path:line}} | {{command}} | {{port or n/a}} |

## Dev-loop commands

<!-- Where each command came from: package.json scripts, Makefile, justfile,
Taskfile.yml, pyproject/tox/nox, Procfile, docker-compose, the README, and
the CI workflow. CI is usually the most truthful record of how this repo is
built and tested; when CI and the README disagree, say so here.
"Verified" stays `not run` in Learn. Ready fills it with the exit code. -->

| Step | Command | Source | Verified |
|---|---|---|---|
| **Install** | {{COMMAND}} | {{FILE:LINE}} | not run |
| **Build** | {{COMMAND or n/a}} | {{FILE:LINE}} | not run |
| **Dev / run** | {{COMMAND}} | {{FILE:LINE}} | not run |
| **Test** | {{COMMAND}} | {{FILE:LINE}} | not run |
| **Lint** | {{COMMAND or n/a}} | {{FILE:LINE}} | not run |
| **Format** | {{COMMAND or n/a}} | {{FILE:LINE}} | not run |
| **Type-check** | {{COMMAND or n/a}} | {{FILE:LINE}} | not run |

**Where CI disagrees with local.** {{the differences, or "CI runs the same commands"}}

## How it fits

{{2–4 SENTENCES. What this profile means for everything else: which
platform rules apply (`.claude/<platform>-*.md`), which runtime templates the
Ready phase will use, anything about the stack that will surprise a reader.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
