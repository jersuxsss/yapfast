## Why

A copy of Yapfast run from a portable ZIP, a USB stick or its own folder had no way to keep its data there: without `--data-dir`, `default_directory()` always chose the platform's application-data folder (`%LOCALAPPDATA%\Yapfast\Yapfast\data` on Windows), so settings, sessions, plugins, themes and logs stayed on the machine instead of beside the executable.

Closes #715.

## Review notes

- `crates/yapfast-core/src/lib.rs`: `default_directory()` first asks `portable_directory(current_exe, |path| path.is_file())`, which returns `data` in the executable's folder when a file named `portable.txt` sits beside it; otherwise it falls through to `ProjectDirs` as before. `--data-dir` is parsed and chosen before `default_directory()` is consulted, so an explicit folder still wins.
- Everything that stores app data already goes through `default_directory()` or an explicit `--data-dir`: the launch root in `src/main.rs`, the Discord-protocol command builder in `src/protocol.rs`, the theme CLI in `crates/yapfast-iced/src/theme_cli.rs`, and the session CLI in `crates/yapfast-core/src/cli.rs`. Logging and the single-instance claim use that resolved root, so the portable copy keeps `yapfast.log`, `layout.json`, caches, themes, plugins and sessions in its own `data` folder. Session secrets still use Windows Credential Manager, which is outside the data folder by design.
- The marker is checked beside whichever executable is running, so the installer's copy is unaffected and other platforms can use the same marker; it is looked for on every platform.
- Docs: `docs/windows-beta.md` gains a "Portable copy" section; `docs/client/window.md` and `docs/sessions.md` mention the marker where they describe the default data folder.

## Verification

Ran on Windows 11 (x64, Rust 1.100.1, `fast` profile, native Cargo with MSVC, LLVM 23.1.7, NASM 2.16.03, Bun 1.5.0, Python 3.12):

- `cargo test --locked --profile fast -p yapfast-core --lib portable`: passed (new test `portable_tests::a_portable_marker_beside_the_executable_keeps_data_there`).
- `cargo fmt --all -- --check`: passed.
- `cargo clippy --locked --profile fast -p yapfast-core --all-targets`: no warnings.
- `scripts/check-doc-links` (Python 3.12): "Every link resolves."
- End-to-end check with the built `target\fast\yapfast.exe` and `yapfast theme export nope .local\export-check` (which names the data folder it read and fails without writing): with an empty `portable.txt` beside the executable it reported `C:\Users\jersuxs\yapfast\target\fast\data`; with the marker removed it reported `C:\Users\jersuxs\AppData\Local\yapfast\Yapfast\data`.

Skipped (not available here):

- The full workspace test suite and Linux `scripts/check --fast`; CI runs them.
- A manual run from a real portable ZIP: the end-to-end check used the locally built `yapfast.exe` with a marker file in its folder, which exercises the same `current_exe()`/`default_directory()` path.

## Performance and resource costs

No measurable cost: `default_directory()` does at most two `is_file` checks beside the executable when it runs (once per process start or CLI command). No new cache, file or background work is added; the portable folder is created on first use by the existing code that creates the data folder.

## Dependencies

None: no manifest, `Cargo.lock` or CI changes.

## Risks / blockers

- The marker name is a convention this PR introduces (`portable.txt`, empty, beside the executable); it is documented in `docs/windows-beta.md` and `docs/client/window.md`.
- On Windows, running from a read-only folder (such as a program-files directory) with `portable.txt` present would resolve to a data folder that cannot be created; the existing startup error path applies. The installer's folder has no marker, so normal installs are unaffected.
- Linux/macOS behave the same way when the marker file is present, though the issue was filed for Windows and the docs describe the Windows package.
