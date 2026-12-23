## Why

Fixes #691: profile frames and effects showed on profiles opened from chat, but not on your own account card opened from the bottom-left account button. In `main`:

- `Application::load_own_profile` (`crates/yapfast-core/src/application/profiles.rs`) dispatched `DiscordCommand::Profile` with `effect: false, frame: false`, so the account's own main profile never asked for its frame's layers or its effect's description;
- `show_profile_frame` and `show_badge_levels` updated `state.profile` and `state.panel_profile` but not `state.account_profile`, so frames, badge levels and the effect arriving after the card never reached it;
- the iced account popover (`crates/yapfast-iced/src/status.rs`) drew its own header and panel without the profile card's cosmetic dressing.

## Review notes

- Core (`application/profiles.rs`, `application.rs`, `application/discord_account.rs`): `load_own_profile` now sends `effect: state.cosmetics.effects`, `frame: state.cosmetics.frames` and `badges: state.cosmetics.badges` (appearance switches still mean "off is never asked for"). `show_profile_frame` and `show_badge_levels` also update `state.account_profile` when its id matches. New `Action::CloseOwnProfile`, dispatched when the account popover closes, releases the profile's large frame/effect/badge pictures while keeping the cached profile.
- Iced (`profile/cosmetic.rs`, `profile/mod.rs`, `status.rs`): `EffectPlace` gains a `Popover` slot on the shared `Profiles` effect clock, so the account's effect still shows at rest and its layers play while the pointer is on the popover (with the same fade, reduce-motion and theme-hiding rules as profile cards); a tick requested for it is invalidated on close without disturbing other cards. `account_popover` dresses the popover card with the account's frame (`Framed`, 12 px past the sides) and effect overlay; the card sits 12 px from the window's left edge so the frame is shown whole, and the Switch Accounts flyout's anchor path is updated for the added stack. Profile pictures/requests for the account card are kept only while the popover is open (`CloseOwnProfile` lets them go); badge rows and profile pictures now include badge-level pictures too.
- Docs: `docs/client/dialogs.md`, `docs/client/people.md`, `docs/discord/people.md`.
- No dependencies, `Cargo.lock` or CI changes.

## Verification

Ran on Windows 11 (x64, Rust 1.100.1, `fast` profile, native Cargo with MSVC, LLVM 23.1.7, NASM 2.16.03, Bun 1.5.0, Python 3.12):

- `cargo test --locked --profile fast -p yapfast-core --lib account_card`: 4 passed, 0 failed (includes the new tests for `LoadOwnProfile` asking effect/frame per the appearance switches and `ProfileFrame`/`BadgeLevels` reaching `account_profile`).
- `cargo test --locked --profile fast -p yapfast-core --lib a_chosen_server_tag_saves_and_the_account_profile_is_fetched_again`: 1 passed.
- `cargo test --locked --profile fast -p yapfast-iced --lib tests::dialogs`: 8 passed; `tests::accounts`: 9 passed; `a_cards_`: 6 passed (include the new tests for frame/effect/badge pictures requested only while open, drawn while open, layers only under the pointer, switches off drawing nothing, late frame/effect/badge events updating the open card, and the Switch Accounts flyout anchoring).
- `cargo fmt --all -- --check`: clean; `git diff --check`: clean.
- `python scripts/check-doc-links`: "Every link resolves."
- Before/after screenshots drawn with the software renderer through `iced_test` (below); a temporary snapshot was inspected during development and not committed.

Skipped (not available here):

- `cargo clippy` on this branch, the full workspace test suite and build/smoke-test, Linux `scripts/check --fast` and `scripts/test-fake-discord`; CI runs the workspace checks.
- Real Discord by hand: the preview uses synthetic frame and effect pictures (drawn in the test, kept only for the screenshot) to exercise the same `Framed`/effect overlay path as Discord's collectibles.

## Performance and resource costs

No persistent memory growth: the account's frame, effect and badge-level pictures are requested only while its popover is open and let go when it closes (`Action::CloseOwnProfile`); the `account_profile` stays cached as before. The effect clock gains one slot (three instead of two). The frame and effect draw only when the account profile carries them and their appearance switches are on.

## Dependencies

None: no manifest, `Cargo.lock` or CI changes.

## Risks / blockers

- The frame is drawn with the same `Framed` widget as profile cards: its art may reach past the popover's foot over the account card (normal behavior), and a very tall popover in a short window can clip a top staple at the window edge.
- The own card's effect shares the generation clock with profile cards; closing the popover resets only its own slot, without invalidating other cards' pending ticks.
- The effect layers play only while the pointer is on the popover; at rest its still shows (as on profile cards), and in reduced-motion/animation-off settings it stays still.
- The screenshots' frame and effect are synthetic fixtures (a gradient ring and soft sparkles) to show placement; they are not Discord's collectible art.

## Screenshots / recordings

The bottom-left account popover in the local preview with an account profile carrying a frame (one `rail` layer, violet-to-pink ring with gold corners) and an effect (still with soft sparkles), plus an effect layer for hover. On `main` the popover is drawn plain; on this branch the frame surrounds the card and the effect's still overlays it. Drawn by the window's software renderer through `iced_test`; the fixture pictures are synthetic and only used for this capture.

| Before | After |
| --- | --- |
| ![before](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/account-popover-before.png) | ![after](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/account-popover-after.png) |
