# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
This repository contains a single client-side **Roblox Luau** script:
`i cant take this anymore.lua` (a "script hub" GUI built on the `dawid-scripts/Fluent`
UI library, loaded at runtime via `game:HttpGet(...)`). There is **no** package
manager, build system, test suite, backend, frontend server, or database — it is one
self-contained Luau file.

### How it actually runs (important caveat)
The full script only runs **inside the Roblox client**, injected through a third-party
exploit executor (it depends on Roblox globals like `game`, `game:HttpGet`,
`TeleportService`, and an executor-provided `request`). It **cannot** be run
end-to-end in a cloud VM, and doing so would violate Roblox's Terms of Service. Do
not attempt to run it against Roblox. The realistic dev workflow here is static
analysis plus executing isolated Luau logic on the standalone runtime.

### Dev toolchain (installed by the update script)
The update script installs prebuilt binaries into `/usr/local/bin`:
`luau`, `luau-analyze`, `luau-ast`, `luau-compile` (Roblox Luau CLI), `selene`
(linter), and `stylua` (formatter). All are on `PATH`.

### Commands (run from repo root)
The file name contains spaces, so always quote it.
- Build / syntax check (proxy for "build"): `luau-compile --binary "i cant take this anymore.lua" >/dev/null` — exit 0 means it parsed & compiled.
- Static analysis (type + lint): `luau-analyze "i cant take this anymore.lua"` — currently reports only unused-local / shadowing warnings and **0 parse/type errors**.
- Lint: `selene "i cant take this anymore.lua"`. Selene needs a Roblox std lib; generate it once per fresh checkout with `selene generate-roblox-std` (writes `roblox.yml` to the cwd) and use a `selene.toml` containing `std = "roblox"`. Without it, all Roblox globals are flagged. `request` (executor-provided) will always be flagged as undefined — that is expected.
- Format check: `stylua --check "i cant take this anymore.lua"` (the file is not currently stylua-formatted, so this exits non-zero — that is a style diff, not an error).

Note: `luau` (the runtime) does **not** support `--version` or reading from `-` (stdin); pass it a file path. Luau's `_G` is read-only in the CLI sandbox — inject test values as literals or `local`s, not via `_G`.

### Running real logic on the standalone runtime
To exercise the script's non-Roblox-specific logic (e.g. the top-level blacklist /
admin access gate), prepend a small throwaway harness that defines a `local game`
stub (with `GetService`, `Players.LocalPlayer.UserId`, `Kick`, and a `HttpGet` that
raises to stop before the remote Fluent load), concatenate it with the real file,
and run `luau combined.luau`. Keep such harnesses out of the repo.
