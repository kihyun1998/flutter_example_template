## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues (`github.com/kihyun1998/flutter_example_template`), operated via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles, each using its default label string (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and one `docs/adr/` at the repo root. See `docs/agents/domain.md`.

### The map

Territory notes and cross-cutting invariants live in `docs/map/`. Entry point:
[`docs/map/README.md`](docs/map/README.md). Read the territory a change touches before
designing it, and read its blast radius as a checklist.

### Comments

A comment is one of: a license header; behaviour forced by an outside dependency, platform,
vendor or protocol we cannot reshape (Rust's `SAFETY:` on `unsafe` is one); a tool
directive; a doc comment on a public API; an issue or RFC link for a constraint the code
cannot express. Nothing else: a surprise in our own code is fixed, not explained. A
measured value, an outside constraint and the reason behind a design judgement go to the
territory note under `docs/map/`. Where none seems to hold it, search the folder and the
code symbol first; only then start a new note, named for what the system does there, not
for the file. A workaround's reason goes nowhere: the workaround is fixed. History goes to
the commit message. Comments written before this rule may still carry what the map keeps:
never delete one whose content the map does not yet hold — move it there first.

The refactoring standard is `docs/agents/refactoring.md`; `check-it`'s refactoring reviewer
reads it.
