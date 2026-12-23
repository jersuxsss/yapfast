## Why

In issue #628 the reporter added: "Additionally, embeds don't appear at all in pinned messages". Pinned messages (and the other found-message cards: search results, mentions, unread/inbox previews, pings and a thread's start) render through `crate::found::found_words`, which drew the message's text, stickers, attachment pictures, poll and file names but ignored `message.embeds`, so a pinned bot/link card was just its text with no card under it.

Refs #628. This fixes the missing embeds in pinned messages; the scroll bug the issue is titled for is untouched.

## Review notes

- `crates/yapfast-iced/src/message/embed.rs`: the timeline embed card's text layout is factored into `text_card` (provider, author, title, description, fields with inline rows, footer, optional media between fields and footer, optional title link). `embed` keeps the timeline card (thumbnail, media gallery, selectable runs and title link) on top of it. New `compact(ctx, embed, laid)` renders a found card's text-only card through `card_frame`: no pictures/thumbnails, plain non-clickable title (the whole found card jumps to the message), no selection pieces, and `None` for an embed with no text so picture-only embeds don't leave an empty bar.
- `crates/yapfast-iced/src/found.rs`: `found_words` renders `message.embeds` zipped with the already-laid-out `found.body.embeds` as compact cards, wrapped in `cover_message` and hidden while link previews are off (matching the timeline).
- `crates/yapfast-iced/src/unreads.rs`: the inbox's one-line embed summary is removed now that `found_words` draws the compact card for it.
- `crates/yapfast-iced/src/tests/header.rs`: tests for pinned embeds (all parts shown, wrapping inside the popover, plain pin unchanged, link previews off hides) and for search result cards.
- Docs: `docs/discord/messages.md`, `docs/discord/people.md`, `docs/client/kit.md`, `docs/client/timeline.md` describe found cards' compact, text-only embed cards.

## Verification

Ran on Windows 11 (x64, Rust 1.100.1, `fast` profile, native Cargo with MSVC, LLVM 23.1.7, NASM 2.16.03, Bun 1.5.0, Python 3.12):

- `cargo test --locked --profile fast -p yapfast-iced --lib -- tests::header:: tests::timeline:: tests::media:: tests::privacy:: tests::polls:: tests::shell:: tests::navigation:: tests::threads::`: 243 passed, 0 failed (includes the new `pinned_messages_show_their_embeds_as_text_cards` and `search_results_show_their_embeds_as_text_cards`).
- `cargo fmt --all -- --check`: passed; `git diff --check`: clean.
- `cargo clippy --locked --profile fast -p yapfast-iced --all-targets`: no warnings in changed files; the same four pre-existing Windows-only warnings remain in untouched files (`app/layers.rs`, `sync.rs`, `sidebar/mod.rs`, `timeline/mod.rs`).
- `python scripts/check-doc-links`: "Every link resolves."
- Before/after screenshots drawn with the software renderer through `iced_test` (below).

Skipped (not available here):

- The full workspace test suite, Linux `scripts/check --fast` and `scripts/test-fake-discord`; CI runs them.
- Real Discord by hand: the card layout is verified by tests and the preview screenshots.

## Performance and resource costs

No new pictures or network work: compact cards are text-only, and they are built only for the found cards that are on screen (pins popover, search results). The embed text is laid out once by `body_of`'s existing `EmbedText` pass and the compact card reuses that layout.

## Dependencies

None: no manifest, `Cargo.lock` or CI changes.

## Risks / blockers

- Partial for #628: the long-embed scrolling jump reported in the issue title is not addressed here.
- Found cards show embeds' text only: no embed pictures/thumbnails, and the title isn't a separate link since clicking the found card opens the message.
- Embeds with no text (a picture or GIF alone) render nothing in found cards; messages made only of components/link-preview app cards (`message.cards`) are still not drawn in found cards (unchanged).

## Screenshots / recordings

Pinned Messages popover in the local preview with a pinned message whose embed has a provider, author, title, description, two inline fields and a footer. On `main` the embed is missing; on this branch it shows as a compact card with its colour bar. The second plain pin is unchanged. Drawn by the window's software renderer through `iced_test`.

| Before | After |
| --- | --- |
| ![before](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/pins-embeds-before.png) | ![after](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/pins-embeds-after.png) |
