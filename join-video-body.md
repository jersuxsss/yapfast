## Why

`docs/discord/people.md` noted a gap in "A DM's header": "Discord's keeps a Join Video Call for a call already on video, which Yapfast doesn't offer." When someone in an ongoing DM or group DM call has their camera on, Yapfast's header hid the video button and offered only Join Voice Call, so joining the call couldn't turn the camera on from the header as Discord's client does.

## Review notes

- `crates/yapfast-iced/src/header.rs`: new `Header::call_video`, computed from `room.people.iter().any(|person| person.video)` (a participant in the ongoing call has their camera on; ringing is tracked separately so a ringing-only call keeps `call_going` false). `header_buttons` now draws:
  - `can_call && !call_going`: Start Voice Call + Start Video Call (unchanged);
  - `can_call && call_going && call_video`: Join Voice Call (`Start(false)`) + Join Video Call (`Start(true)`), same video icon/helper and greyed while `!can_join` like the phone button;
  - `can_call && call_going` without video: Join Voice Call only (unchanged);
  - in the call (`can_call` false): no call buttons (unchanged).
- No core source fix was needed: DM `ChatRoom.people` already comes from `snapshot.voice[dm.id]` via `in_voice` → `voice_person`, with `video` from the tracker's voice-state `self_video` (`VoiceEntry.video` → `VoiceMember.video` → `VoicePerson.video`). Tests now lock that in: `crates/yapfast-core/src/discord.rs` (DM room test sets `VoiceMember.video = true` and asserts `room.people[0].video`) and `crates/yapfast-discord/src/service/tracker.rs` (`CALL_CREATE` test carries `"self_video": true` and asserts `snapshot.voice["20"][0].video`).
- `crates/yapfast-iced/src/tests/header.rs`: extracted `riley_clicks` and `riley_dm_with_calls` helpers from the existing call-button test and added `a_dm_call_on_video_offers_join_video_call`: camera off keeps phone only; camera on gives both Join Voice Call and Join Video Call (`Start(true)`); both grey while another call is joining and light again once joined.
- Docs: `docs/discord/people.md` now describes Join Video Call; `docs/client/calls.md` notes the DM header joins by voice, or by video while someone there has their camera on.

## Verification

Ran on Windows 11 (x64, Rust 1.100.1, `fast` profile, native Cargo with MSVC, LLVM 23.1.7, NASM 2.16.03, Bun 1.5.0, Python 3.12):

- `cargo test --locked --profile fast -p yapfast-core --lib dms_that_stay_the_same_stay_shared`: 1 passed, 0 failed.
- `cargo test --locked --profile fast -p yapfast-discord --lib tracks_dm_calls_and_whom_they_ring`: 1 passed, 0 failed.
- `cargo test --locked --profile fast -p yapfast-iced --lib tests::header::a_dm`: 2 passed, 0 failed; `tests::header`: 24 passed, 0 failed.
- `cargo clippy --locked --profile fast -p yapfast-iced --lib --tests`: no warnings in changed code; the same four pre-existing Windows-only warnings remain in untouched files (`app/layers.rs`, `sync.rs`, `sidebar/mod.rs`, `timeline/mod.rs`). `cargo clippy --locked --profile fast -p yapfast-core -p yapfast-discord --lib --tests`: clean.
- `cargo fmt --all -- --check`, `git diff --check`: clean. `python scripts/check-doc-links`: "Every link resolves."
- Before/after screenshots of the DM header drawn through `iced_test` (below).

Skipped (not available here):

- Full workspace suite, full iced suite, Linux `scripts/check --fast` and `scripts/test-fake-discord`; CI runs them.
- Real Discord by hand: the button's action is verified by click messages in the iced test; the preview screenshot shows the icon beside the phone, greyed because preview has no Discord connection.

## Performance and resource costs

No measurable cost: one `any()` check over the call's participant list when building the header (already iterated for `call_going`). No new cache, file or background work. The new English string "Join Video Call" is not in the translation catalogs yet, like other new strings.

## Dependencies

None: no manifest, `Cargo.lock` or CI changes.

## Risks / blockers

- The iced test checks the button via `Event::Start(true)` click messages and `Header::call_video`; it does not assert the painted tooltip text.
- In the preview screenshots the call buttons are greyed because `can_join_voice` is false in the preview state without a Discord connection; with a connected Discord DM and an ongoing camera call the button is enabled and clicks `Start(true)`, the same action as Start Video Call and Discord's Join Video Call.

## Screenshots / recordings

Top-right of Riley's DM header in the local preview, with `dm_calls` enabled and someone in the call with their camera on. The pointer rests on the new button's spot so its tooltip shows; the images are zoomed crops of that header.

On `main` (before): the header has the phone icon (tooltip **Join Voice Call**), the member list, Inbox and Help; there is no video button. On this branch (after): the phone icon stays and a new video-camera icon appears beside it, with the tooltip **Join Video Call**; clicking it joins with the camera on. Drawn by the window's software renderer through `iced_test`.

| Before | After |
| --- | --- |
| ![before](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/join-video-before-header.png) | ![after](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/join-video-after-header.png) |
