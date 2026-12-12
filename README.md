# education-artifacts

Guides that explain to AI agents how to construct education artifacts — tutorials
now, and other kinds of teaching material as the collection grows. They are shared
publicly so others can read, borrow, and adapt them.

The guides are plain Markdown and are not tied to any one AI tool. To use one, point
your agent at it from whatever instruction file that agent reads (`AGENTS.md`,
`CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, …), or paste it in
directly.

The repo is organized **by artifact type**: each kind of artifact gets its own
top-level folder, holding a `README.md` that routes to the right guide and the
guide itself.

## Contents

### `tutorials/` — learnr2 data science tutorials

These are working guides, not idealized examples written for show: they are the
actual files in use. They contain project-specific references (package names,
dated decisions, on-the-record overrides) precisely because that's what a real
working instruction file looks like.

The guides are **layered**: [`tutorials/guide.md`](tutorials/guide.md) is the
general guide for authoring "normal" data science tutorials, and the project guides
build on it rather than repeating it. [`tutorials/README.md`](tutorials/README.md)
is the **overview/map** that explains which of the three guides applies to which
package — start there.

| File | Scope | What it covers |
|------|-------|----------------|
| [`tutorials/guide.md`](tutorials/guide.md) | General — any learnr2 data science tutorial | The base authoring guide for "normal" (post-infrastructure) tutorials: the AI-era philosophy, tutorial structure, the render + Live Server workflow, exercise rhythm, question types, knowledge drops, code-chunk conventions, the setup chunk, data handling, and formatting. Originated in [vscode.tutorials](https://github.com/PPBDS/vscode.tutorials); not specific to it. It is the default contract for every tutorial: `misc.tutorials`, the Primer, and any future package follow it outright, and the infrastructure packages (`vscode.tutorials`, `tutorial.helpers`) follow it with two recorded departures (no analysis arc; an early-tutorials mechanics exception). |

**The other two guides live in their own repos, not here** — each is specific to one project and builds on the base guide above:

- **`vscode.tutorials`** — the infrastructure / mechanics tutorials that teach the tools the base guide *assumes*; its guide reads in the base guide and records its two departures: <https://github.com/PPBDS/vscode.tutorials/blob/main/CLAUDE.md>
- **Preceptor's Primer** — its chapters (`book/`) and tutorials (`primer.tutorials/`), as a root index plus `guide/` parts read on demand: <https://github.com/PPBDS/primer/blob/main/CLAUDE.md>

Only the shared **base tutorial guide** lives in this repo; the [overview map](tutorials/README.md) routes to all three.

These guides come from projects under the [PPBDS](https://github.com/PPBDS)
GitHub organization:

- **vscode.tutorials** — package site: <https://ppbds.github.io/vscode.tutorials/>
- **Preceptor's Primer** — book: <https://ppbds.github.io/primer/> · tutorials: <https://ppbds.github.io/primer/tutorials/>

## License

[MIT](LICENSE).
