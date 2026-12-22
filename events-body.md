## Why

A server's scheduled events could only be read in Yapfast. A link or the Events row opened an event with Interested, and nothing in the app made one, changed one, started or ended one in a voice or stage channel, or cancelled one; the events list's rows did nothing, and the dialog only showed how many people were interested when opened from a link. Discord's own client does all of that from its Create Event item, the Events list and the event's dialog, and this adds it, from the event editor to `POST`/`PATCH`/`DELETE /guilds/{id}/scheduled-events`.

No GitHub issue tracks this yet; it covers the scheduled events in [docs/discord/servers.md](docs/discord/servers.md#scheduled-events), where the Events paragraph used to say Yapfast "doesn't fetch `/guilds/{id}/scheduled-events` and doesn't draw Discord's event cards".

## What it does

- **The Events list** (the Events row's menu) now opens an event's dialog from its row, and offers **Create Event** to accounts with Create Events (or Administrator). The server's menu and header dropdown offer Create Event too, after Create category.
- **The event dialog** (the same one event links open, `link_dialogs.rs`) shows the event's cover picture when it has one, and for its maker with Create Events or anyone with Manage Events offers **Edit Event**, **Start Event** (in a voice or stage channel, before it starts) and **End Event** (while it is going on), besides Interested.
- **The event editor** (`server_dialogs.rs`, state in `AppState::event_editor`, `application/events.rs`) makes a new event or changes one:
  - where it happens: **Voice Channel**, **Stage Channel** or **Somewhere Else**, then the channel (of that kind this account may see and connect to) or the place (1 to 100 characters);
  - its **name** (1 to 100 characters) and **description** (up to 1000, a multi-line area with a counter);
  - **start and end** as this machine writes them, `YYYY-MM-DD` and `HH:MM` in its time zone, sent as UTC ISO 8601 timestamps; a new event starts at the next full hour for an hour, in the server's first usable voice channel, else its first stage channel, else somewhere else; an event in a channel may leave its end empty, one somewhere else needs its end, after its start.
  - Fields Discord would refuse are said in the editor before Discord sees them. Saving sends `POST` (new) or `PATCH` (changed) with every field, null where the event no longer has one, so moving between kinds leaves nothing of the old one behind. **Cancel Event** (on an event being changed) asks first — Keep Event or Cancel Event again, Escape keeps it — then sends `DELETE`. Closing the editor without saving comes back to the event's dialog; switching or unlinking the account closes both.
- Only the event's maker with Create Events, or anyone with Manage Events (new `Permission::ManageEvents`), gets those buttons, as Discord checks them.
- **Not in this PR**: making or changing recurring events (`recurrence_rule` and exceptions), and uploading a cover picture; an existing cover is shown in the dialog. Both are written down in the docs.

## Review notes

One feature, one commit, across the layers it needs; no prerequisite PRs, no mechanical changes, `Cargo.lock` and CI untouched.

- `crates/yapfast-discord/src/scheduled_event.rs`: `Kind` (stage, voice, external), `Preview` gains `kind`, `creator_id`, `image`, `scheduled()` and `cover_url()`; `list(events, subscriptions)`; `Draft` with `create_body()` and `edit_body()`, and `status_body(active)`.
- `crates/yapfast-discord/src/api.rs` and `service.rs`: `guild_scheduled_events`, `create_scheduled_event`, `edit_scheduled_event`, `delete_scheduled_event`; `Discord::guild_events`, `create_event`, `edit_event`, `cancel_event`, `set_event_active` (each save reads the event back with its count and this account's interest).
- `crates/yapfast-core`: `EventKind`, `EventDraft`, `EventPhase`, `EventPreview`'s new fields, `Permission::ManageEvents`, `DiscordCommand::{SaveEvent, CancelEvent, SetEventStatus}`, `Event::{EventSaved, EventCanceled, EventStatusSet}`, `discord_text/account.rs` spawning the calls; `application/events.rs` with `EventEditor`, the fields and validation, `open_create_event`, `edit_event`, `save_event`, `cancel_event`, `set_event_status` and the answers; `places.rs`/`rooms.rs` for Create Event; `link_prompts.rs` for the dialog's new buttons; `scheduled_event.rs` for `editable` and `changing`.
- `crates/yapfast-iced/src`: `place_menus.rs` (event rows open the dialog; Create Event in the Events menu, server menu and header), `menus.rs` (`MenuAct::OpenEvent`, `MenuAct::CreateEvent`), `link_dialogs.rs` (cover, Edit Event, Start Event, End Event), `server_dialogs.rs` (the editor, its description area and keys).
- `testing/fake_discord.ts`: the seeded event is now the first of a mutable list; listed in READY and `GET /guilds/{id}/scheduled-events`; `POST`, `PATCH` (fields, or `status` 2/3/4), `DELETE`, interest and own subscriptions work on any event; Discord's field checks (50035), permission checks (50013: creator with Create Events, or Manage Events) and gateway events. Crew gets Create Events so Alice may make her own; `/_control/guild-reset` puts the seeded event back.

## Verification

Ran on Windows 11 (x64, Rust 1.100.1, `fast` profile, native Cargo with MSVC, LLVM 23.1.7, NASM 2.16.03, Bun 1.5.0, Python 3.12):

- `cargo fmt --all -- --check`: passed.
- `cargo clippy --locked --profile fast -p yapfast-discord -p yapfast-core -p yapfast-iced --all-targets`: no warnings in the changed code; four pre-existing Windows-only warnings remain in untouched iced files (`app/layers.rs`, `sync.rs`, `sidebar/mod.rs`, `timeline/mod.rs`).
- `cargo clippy --locked --profile fast --all-targets -p yapfast-core --no-default-features --features plugins`: passed.
- `cargo test --locked --profile fast --workspace --no-fail-fast`: 34 suites, 3760 passed, 5 failed, 168 ignored (the fake Discord, audio-device and other ignored tests). The 5 failures are in untouched plugin-fixture tests that fail on this Windows checkout's line endings: `tests::settings::discords_sounds_download_for_every_sound_and_go_again` (a `\` against a `/` path), `plugins_marketplace::a_registry_is_browsed_installed_and_checked_against_its_entry` and three in `yapfast-plugin-host`'s `fetch` test (plugin module and bundle digests differ on a CRLF checkout). The three library suites on their own: `yapfast-discord` 588 passed, `yapfast-core` 1005 passed, `yapfast-iced` 870 passed with only that settings test failing.
- `cargo test --locked --profile fast -p yapfast-discord --test fake_server -- --ignored --test-threads 1` against `testing/fake_discord.ts` with Bun on Windows: 93 passed, 1 failed — `waits_as_detected_game`, which is the presence test's own child helper (`#[ignore = "child process of the fake Discord presence test"]`) and fails when run on its own, with or without this change. `makes_changes_and_cancels_scheduled_events` and `marks_interest_in_a_scheduled_event` are among the 93.
- `scripts/check-doc-links` and `scripts/i18n check`: passed; the new English strings are untranslated in the catalogs until the next i18n update.
- `cargo build --locked --profile fast --workspace` and `cargo run --locked --profile fast -- --smoke-test`: passed ("Yapfast 0.5.1: Tokio, LiveKit, Discord voice build check passed.").

Tests added:

- `scheduled_event.rs` (discord): `a_listing_reads_each_event_with_whether_this_account_is_interested`, `a_voice_event_is_created_in_its_channel`, `an_external_event_is_created_with_its_place_and_end`, `changing_an_event_clears_what_its_old_kind_had`, and the new fields in `reads_what_an_event_shows_from_its_link`.
- `tests/fake_server/servers.rs`: `makes_changes_and_cancels_scheduled_events` (the list with counts and interest, making a voice and an external event, changing one, cancelling one, starting and ending one, interest on a new event with the count following, READY following the gateway events, Discord's field refusals, and editing or cancelling Bob's event refused).
- `application/tests/events.rs`: `the_server_menu_offers_create_event_to_those_who_may_make_them`, `creating_a_voice_event_saves_its_fields_as_a_draft`, `an_external_event_needs_a_place_and_an_end_after_its_start`, `a_voice_event_may_leave_its_end_empty_but_a_stage_channel_is_needed_for_stage`, `editing_an_event_opens_on_it_and_closing_returns_to_its_dialog`, `cancelling_an_event_asks_first_and_closes_it_when_discord_agrees`, `only_the_maker_with_create_events_or_manage_events_may_change_an_event`, `a_voice_event_starts_and_ends_from_its_dialog`, `the_events_list_opens_an_event_and_the_editor_closes_with_its_account`.
- `iced/src/tests/link_dialogs.rs`: `an_event_its_maker_may_change_offers_edit_start_and_end` (cover asked for, Start/End commands and status, Edit Event opening the editor, refused for another's event and external events). `iced/src/tests/server_dialogs.rs`: `the_event_editor_makes_a_new_event_and_cancels_one` (the kind choices, typing name and description, the save's draft, refusal kept in the editor, Cancel Event's question, Keep Event by Escape, Cancel Event twice). `iced/src/tests/menus.rs`: the Events menu now ends with Create Event, and choosing it opens the editor.

Steps to try it by hand:

1. `bun testing/fake_discord.ts --port 18400`, then `YAPFAST_DISCORD_TEST_SERVER=http://127.0.0.1:18400 cargo run --locked --profile fast -- --data-dir .local/fake-discord`.
2. Click the server's "1 Event" row: **Create Event**. Pick Voice Channel, Stage Channel or Somewhere Else, fill the fields and **Create Event**; the event's dialog opens with it, 1 interested and Interested already pressed. Edit Event changes it; Start Event then End Event move it from scheduled to happening now to over; Cancel Event asks, then removes it. The server menu's Create Event opens the same editor.
3. To see refusals: in the window, an external event with no place or an end before its start is refused in the editor before anything is sent; against Discord, editing or cancelling Bob's seeded "Alien meetup" without Manage Events gets 50013 and a body that breaks Discord's rules gets 50035, both covered by the service test against the fake.

Skipped (not available here):

- Linux `scripts/check --fast` and `scripts/test-fake-discord` (nextest, the core's fake tests against a shared fake); CI runs these.
- Real Discord by hand: changing an event's `entity_type` between voice and external and starting/ending an event are only exercised against the fake, whose field and status rules follow docs.discord.food.
- `tests::settings::discords_sounds_download_for_every_sound_and_go_again` fails on this Windows checkout on a path separator (`discord\join.pcm` against `discord/join.pcm`), in a test this PR doesn't touch; likewise the plugin marketplace and fetch tests above fail on CRLF line endings here. I did not re-run those on `main` to confirm, but they cover code this PR doesn't change.

## Performance and resource costs

No measurable cost and no benchmark: this adds no cache, file or background work. While the editor is open, `AppState::event_editor` holds the event's fields (name up to 100 characters, description up to 1000, place up to 100 and the date and time text) and is dropped when it closes; the event dialog holds one `EventPreview`, with its description and cover address, as it already did. Each request is one of Discord's own: `GET /guilds/{id}/scheduled-events/{event}?with_user_count=true` with `GET /users/@me/scheduled-events?guild_ids={id}` when a dialog opens, one `POST`, `PATCH` or `DELETE` to save, cancel or change status, and the same two `GET`s to read the answer back.

## Dependencies

None: no manifest or `Cargo.lock` changes, so `cargo audit` and `cargo machete` were not needed.

## Risks / blockers

- Exercised against the fake Discord and the in-process tests only, not against real Discord by hand. In particular, moving an event between kinds sends `PATCH` with every field and nulls where cleared (as docs.discord.food describes), and starting or ending one sends `{"status": 2}` or `{"status": 3}`; the fake follows the docs for both, and real Discord is untested here.
- Recurring events (`recurrence_rule`) and exceptions aren't made or changed; editing a recurring event's times may clear its exceptions, as Discord does when a rule changes. No cover upload in the editor.
- The new English strings are untranslated in the catalogs until the next i18n update.
- `cargo clippy --workspace -- -D warnings` was not run as one command; the touched crates and the standalone plugin core were run separately, with no warnings in the changed code.

## Screenshots / recordings

Events menu as `main` builds it (before), with Create Event (after), the Create Event editor filled in, and an event's dialog with Edit Event and Start Event. Drawn by the window's software renderer through `iced_test`, with two fixture events.

| Before | After (menu) | Editor | Event dialog |
| --- | --- | --- | --- |
| ![events menu before](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/events-menu-before.png) | ![events menu after](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/events-menu-after.png) | ![event editor](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/event-editor.png) | ![event dialog](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/event-dialog.png) |
