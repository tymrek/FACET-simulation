# CLAUDE.md: FACET simulator

Workflow: `~/Rust/dev-workflow/WORKFLOW.md`. `design/` = plans and parking lot (tracked), `docs/` = what exists, `.prompts/` = never tracked.

## Doc map

| File | Authoritative for |
|---|---|
| `STATUS.md` | current state, open questions, next steps; read it first |
| `README.md` | the model, usage, results |
| `CHANGELOG.md` | release history |
| `design/TODO.md` | planned work, validation work, open simulation items |
| `design/parking-lot.md` | ideas and scope creep, timestamped |
| `presentations/` | presentation scripts and audio notes |

## Build and test

`cargo build --release`, `cargo test`, `cargo clippy --all-targets`.
