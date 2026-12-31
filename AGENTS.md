# AGENTS.md

Agent guidance for this repository lives in [`CLAUDE.md`](./CLAUDE.md) — it is
tool-agnostic (build/test commands, the interpreter pipeline, conventions, and the
tri-platform CI). Read that file, and `src/awklib.ads` for the crate's own rationale.

## Ada automation

Use Ada 2022 for automation, including builds, tests, fixture generators,
benchmarks, release checks and CI helpers. Do not create, generate, restore
or run scripts. This includes temporary wrappers and inline interpreter
commands. Use the existing compiled tools and pass arguments directly.
If a tool is missing, implement it in Ada and document how to build and
test it. Keep test inputs as data and use compiled helpers for executable
fixtures.

Run `alr test` from the repository root. Keep the build and test commands
as separate Alire actions in `alire.toml`.
