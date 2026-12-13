<!-- wrangle template: 14-dependencies → docs/wrangle/14-dependencies.md
What this teaches: every external library, SDK, tool and service the project
uses, with versions, purposes and official doc URLs. Built by parsing every
manifest in the repo — package.json, Package.swift, Podfile.lock,
requirements*.txt, pyproject.toml, build.gradle*, Gemfile.lock, go.mod,
Cargo.lock, composer.json, pubspec.yaml, *.csproj — not by recall.
This file is where a session looks up the current official docs before
writing code against a library — including when a task's expansion reads the
current authority (`task/expanding-a-task.md` Step 6). So a doc URL is a real
URL you are confident of, or `unknown — Q<n>`. Never an invented one.
Fill every {{…}} field. Delete every wrangle comment, this one included. -->

# Dependencies & external services

> **For future work.** Before writing code against a library or service
> below, fetch its current docs from here instead of working from memory.
> Keep it current — re-run `/wrangle` after major dependency changes.

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Manifests read.** {{EVERY MANIFEST PATH PARSED}}

## Libraries & frameworks

<!-- Load-bearing dependencies only; skip the standard library and trivial
helpers. Version is the RESOLVED one from the lockfile when there is one. -->

| Library | Version | Used for here | Docs |
|---|---|---|---|
| `{{NAME}}` | `{{VERSION}}` | {{one line — its job in THIS project}} | {{URL}} |

## Third-party services & APIs

<!-- What the running app calls. Often paired with an SDK above. -->

| Service | Used for | Called from | Docs |
|---|---|---|---|
| {{NAME}} | {{auth \| storage \| payments \| analytics \| …}} | {{path:line}} | {{URL}} |

## Dev, build & CI tools

| Tool | Version | Purpose | Docs |
|---|---|---|---|
| {{NAME}} | {{VERSION}} | {{test runner \| bundler \| linter \| formatter \| CI action}} | {{URL}} |

## Notes

<!-- Only what is true and worth acting on. Delete the section if empty. -->

- {{deprecated dependency, known advisory, a version held back on purpose
  (and why), an in-house library with no docs — link its source}}
