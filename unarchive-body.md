## Why

`docs/discord/messages.md` noted a gap in how Yapfast sends bots' controls: "Yapfast doesn't unarchive a thread before a control in it is used, as Discord's client does." Discord refuses component and modal interactions sent to an archived thread (`50083`), so using a bot's button, select menu or form in an archived thread failed unless someone unarchived the thread first in Discord. Discord's client sends `PATCH /channels/{thread}` with `{"archived": false}` before the interaction when the thread is archived.

## Review notes

- `crates/yapfast-discord/src/interactions.rs`: `Interaction::guild()` and `Interaction::unarchives_thread()` (true for component and modal interactions; commands and autocompletes are not covered because Discord doesn't use them in archived threads, and sending a message is already unarchived by Discord's server). Unit test.
- `crates/yapfast-discord/src/service.rs`: `interact_with_files` checks the snapshot for the room's thread, and when it's archived and the interaction can be sent from it, sends `PATCH /channels/{thread}` `{"archived": false}` and awaits success before uploading files and sending `POST /interactions`. Ordinary channels, DMs, non-archived threads and non-control interactions send no PATCH. If the PATCH fails (for example a locked thread without `MANAGE_THREADS`), the interaction is neither uploaded nor sent; the existing failure path shows Discord's error under the message or in the form and clears the pending state with no automatic retry. A form that omits its server still resolves the thread's server by channel id across the snapshot. Unit test for the snapshot check and order.
- `crates/yapfast-core/src/application/interactions.rs`: application-level test for the archived-thread control flow, its failure notice, and retry behaviour.
- `crates/yapfast-discord/tests/fake_interactions.rs`: two new fake-server tests: successful unarchive order and payload for a button and for a form, and a locked-thread refusal where no interaction is sent.
- `testing/fake_discord.ts`: rejects interactions in archived threads with `50083`, adds `/_control/components?channel=ID`, `/_control/thread-archive?locked` and `/_control/thread-edits`, and updates the header comment.
- `docs/discord/messages.md`: the gap sentence now describes the unarchive-first behaviour.

## Verification

Ran on Windows 11 (x64, Rust 1.100.1, `fast` profile, native Cargo with MSVC, LLVM 23.1.7, NASM 2.16.03, Bun 1.5.0, Python 3.12):

- `cargo test --locked --profile fast -p yapfast-discord --lib archived_thread`: 3 passed, 0 failed.
- `cargo test --locked --profile fast -p yapfast-core --lib application::interactions::tests`: 21 passed, 0 failed.
- `cargo test --locked --profile fast -p yapfast-core --lib discord_text::tests`: 27 passed, 0 failed, 17 ignored.
- `cargo test --locked --profile fast -p yapfast-discord --test fake_interactions -- --ignored --test-threads 1` against `testing/fake_discord.ts` with Bun 1.5.0: 14 passed, 0 failed (includes the two new tests).
- `cargo clippy --locked --profile fast -p yapfast-discord -p yapfast-core --lib --tests -- -D warnings`: passed.
- `cargo fmt --all -- --check`, `git diff --check`: clean.
- `python scripts/check-doc-links`: "Every link resolves."

Skipped (not available here):

- The full workspace test suite, the full `fake_server` suite, Linux `scripts/check --fast` and `scripts/test-fake-discord`; CI runs them.
- Real Discord by hand: the request order and payload follow docs.discord.food and are covered against the fake (which now refuses interactions in archived threads with Discord's `50083`).

## Performance and resource costs

No measurable cost: one extra snapshot lookup per control interaction, and a single `PATCH /channels/{thread}` only when the thread is archived and a control in it is used. No new cache, file or background work.

## Dependencies

None: no manifest, `Cargo.lock` or CI changes.

## Risks / blockers

- If a thread is archived on Discord but Yapfast's snapshot still has it as open (for example a `THREAD_UPDATE` not yet received), no PATCH is attempted and Discord's refusal follows the normal interaction-failure path.
- Rapid repeated clicks before `THREAD_UPDATE` arrives can issue a redundant `PATCH` for the same thread; it is idempotent.
- Commands and autocompletes are not unarchived by this change (neither is offered in archived threads by Discord's client). Sending a message in an archived thread is unchanged; Discord's server unarchives it.
- No UI change, so no screenshots: this is a protocol-order fix verified by the tests above.
