## Why

Discord draws custom emoji written as markup (`<:name:id>`, `<a:name:id>`) in an embed's description and in its fields' names and values as pictures, just as it does in a message's own text. Yapfast only gathered custom emoji from the message text, its components, reactions and polls, and `embed_text` laid an embed's Markdown out without applying them, so cards from bots such as Mudae showed `:kakera:` literally inside the embed.

Fixes #664.

## Review notes

- `crates/yapfast-core/src/discord_text/render.rs`: `custom_emoji` also scans each embed's description, field names and field values, keeping each emoji once by id (so its picture is fetched with the message's own).
- `crates/yapfast-iced/src/timeline/rows.rs`: `embed_text` applies `markdown::with_emoji` and `markdown::link_emoji` to the Markdown of an embed's description, field names and field values, as `body_of` does for the message's own text.
- `docs/discord/messages.md`: the embed and custom-emoji bullets note it.
- Embed providers, authors, titles and footers are still drawn as plain text, unchanged.

## Verification

Ran on Windows 11 (x64, Rust 1.100.1, `fast` profile, native Cargo with MSVC, LLVM 23.1.7, NASM 2.16.03, Bun 1.5.0, Python 3.12):

- `cargo fmt --all -- --check`: passed.
- `cargo clippy --locked --profile fast -p yapfast-core -p yapfast-iced --lib --tests`: no warnings in the changed code; the same four pre-existing Windows-only warnings in untouched iced files remain (`app/layers.rs`, `sync.rs`, `sidebar/mod.rs`, `timeline/mod.rs`).
- `cargo test --locked --profile fast -p yapfast-core --lib embeds_custom_emoji`: passed (new test `discord_text::render::tests::embeds_custom_emoji_are_collected_for_their_text`).
- `cargo test --locked --profile fast -p yapfast-core --lib discord_text`: 52 passed, 0 failed, 17 ignored.
- `cargo test --locked --profile fast -p yapfast-iced --lib an_embeds_emoji`: passed (new test `timeline::rows::tests::an_embeds_emoji_show_as_pictures_in_its_description_and_fields`).
- `cargo test --locked --profile fast -p yapfast-iced --lib timeline`: 69 passed, 0 failed.
- Before/after picture drawn from the local preview in `iced_test` (below), on `main` and on this branch.

Tests added:

- `discord_text::render::tests::embeds_custom_emoji_are_collected_for_their_text`: a message with an embed whose description and fields carry still and animated markup collects all four emoji once, in order, with the right PNG/GIF addresses.
- `timeline::rows::tests::an_embeds_emoji_show_as_pictures_in_its_description_and_fields`: `embed_text` turns `:kakera:` in an embed's description, field name and field value into emoji runs with its picture, and leaves no literal `:kakera:` in the laid-out text.

Skipped (not available here):

- The full workspace test suite and Linux `scripts/check --fast` / `scripts/test-fake-discord`; CI runs them. On this Windows checkout `main` has known failures in untouched plugin-fixture and settings path-separator tests (CRLF line endings here), which is why the targeted tests above are what I ran on this branch.
- Real Discord by hand. The embed markup and the renderer output are covered by the unit tests, the core fixture, and the preview screenshot.

## Performance and resource costs

No measurable cost: each embed's description and fields are scanned once when a message is turned into a `ChatMessage` (deduplicated by emoji id against the message's existing list), and `embed_text` lays the same bodies out with the same `with_emoji` pass the message body already uses. No new cache, file or background work.

## Dependencies

None: no manifest, `Cargo.lock` or CI changes.

## Risks / blockers

- Custom emoji in an embed's provider, author, title or footer still show as `:name:`: those pieces are drawn as plain `text` rather than Markdown/body runs, and this PR leaves their layout unchanged. The issue's screenshot is a description (`:kakera:` after the kakera value); field names and values are covered too.
- The change relies on Discord's documented embed markup (`<:name:id>` / `<a:name:id>`), converted to `:name:` by the existing render pass, as message text does.

## Screenshots / recordings

The local preview with a message whose embed has the description `Pucca\n**94** :kakera:` (and `:kakera:` as a fixture custom emoji picture, drawn from `assets/twemoji/72x72/1f48e.png`), on `main` (showing `:kakera:` literally) and on this branch (showing the emoji picture). Drawn by the window's software renderer through `iced_test`.

| Before | After |
| --- | --- |
| ![before](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/embed-emoji-before.png) | ![after](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/embed-emoji-after.png) |
