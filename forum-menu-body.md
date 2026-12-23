## Why

`docs/discord/servers.md` describes Discord's forum "Sort & View" menu and ended with: "Discord's menu also lets a member switch the tag setting and reset all three; Yapfast doesn't yet." Yapfast's menu only offered SORT BY (`Recently Active` / `Date Posted`) and VIEW AS (`List View` / `Gallery View`), so a member couldn't switch between matching some or all picked tags, and couldn't reset sort, view, tag setting and picked tags to the forum's defaults.

## Review notes

- Core (`application.rs`, `application/forum.rs`, `application/threads.rs`, `chat.rs`, `discord_text/account.rs`):
  - `Action::SetForumMatchAll(bool)` switches the local per-open tag setting (`ThreadList::match_all`), re-requesting archived posts (and the tag search that shows) with the new setting when tags are picked or a title search is showing, and doing nothing when there is nothing to re-query or the setting is unchanged. It stays local to the open forum (forgotten on leave) and sends no Discord channel PATCH, like sort and view.
  - `Action::ResetForumView` restores the forum's defaults: `default_sort_order`, `default_forum_layout` (gallery for media channels), `default_tag_setting` (`match_some` unless `match_all`), and clears picked tag filters; if tags were picked it reloads archived posts and any showing search with no tags, mirroring clearing tags manually. Sort/view/match-only changes send no request.
  - `ForumInfo.match_all` is documented as the forum's default; `Event::Threads` now carries the `match_all` the page was requested with and `ThreadPage` drops pages answered for an old tag setting (as well as old tags), so a stale in-flight page can't refill a list just switched to Match Some/All.
- Iced (`crates/yapfast-iced/src/forum.rs`): `sort_view_menu` gets the current `match_all` and the forum's `ForumInfo`. It adds a `MATCH TAGS` section (`Match Some` / `Match All`, checked according to the local setting) when the channel has tags — for both forums and media channels — and a separator plus a `Reset` entry. Selecting closes the menu like sort/view options do. New events `SetMatchAll(bool)` and `Reset` dispatch the core actions.
- Tests: `crates/yapfast-core/src/application/tests/threads.rs` (new test covering switching with picked tags/title search, request/response flow, stale response rejection, Reset defaults and clearing, forget on leaving, media channels, missing/unknown forum info) and `crates/yapfast-iced/src/tests/threads.rs` (extended forum menu test: labels, checks, filtering, Reset, media channel behavior).
- Docs: `docs/discord/servers.md` and `docs/client/threads.md` describe the menu and its defaults/local-only behavior.
- No dependencies, `Cargo.lock` or CI changes.

## Verification

Ran on Windows 11 (x64, Rust 1.100.1, `fast` profile, native Cargo with MSVC, LLVM 23.1.7, NASM 2.16.03, Bun 1.5.0, Python 3.12):

- `cargo test --locked --profile fast -p yapfast-core --lib application::tests::threads::`: 12 passed, 0 failed.
- `cargo test --locked --profile fast -p yapfast-iced --lib a_forum_sorts_filters_by_tag_and_renders_gallery_layout`: 1 passed, 0 failed.
- `cargo clippy --locked --profile fast -p yapfast-core --lib --tests -- -D warnings`: passed with no warnings.
- `cargo clippy --locked --profile fast -p yapfast-iced --lib --tests`: no warnings in changed files; the same four pre-existing Windows-only warnings remain in untouched files (`app/layers.rs`, `sync.rs`, `sidebar/mod.rs`, `timeline/mod.rs`).
- `cargo fmt --all -- --check`: passed; `git diff --check`: clean.
- `python scripts/check-doc-links`: "Every link resolves."
- Before/after screenshots of the Sort & View menu drawn with the software renderer through `iced_test` (below).

Skipped (not available here):

- Discord service / fake Discord tests and the full workspace test suite; Linux `scripts/check --fast` and `scripts/test-fake-discord` (CI runs them).
- Iced tests assert the menu labels, selected state, filtering and Reset behavior; they don't compare the painted check-glyph pixels directly.

## Performance and resource costs

No measurable cost: switching the setting or Reset reuses the existing thread-page request path, and pages already in flight are dropped by comparing their tag setting. No new cache, file or background work; the menu draws two extra rows only while open.

## Dependencies

None: no manifest, `Cargo.lock` or CI changes.

## Risks / blockers

- `MATCH TAGS` is the heading chosen for this PR (alongside `Match Some` / `Match All`); if Discord's English client uses different wording, it is a one-string change in `crates/yapfast-iced/src/forum.rs`.
- In media channels the menu has no VIEW AS; `Reset` still restores the forum's default sort, tag setting and picked tags, while the layout stays gallery.
- Discord service/fake tests were not run on this branch (no protocol request shape changed: `match_all` already went into the existing forum threads query; the new part is which local state feeds it and how stale pages are discarded).

## Screenshots / recordings

The forum's Sort & View popover in the local preview with a forum that has `Bug` and `Feature` tags. On `main` it offers SORT BY and VIEW AS only; on this branch it adds MATCH TAGS (`Match Some` checked by default, `Match All`) and `Reset`. Drawn by the window's software renderer through `iced_test`.

| Before | After |
| --- | --- |
| ![before](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/forum-menu-before.png) | ![after](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/forum-menu-after.png) |
