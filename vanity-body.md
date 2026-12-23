## Why

`docs/discord/servers.md` noted a gap in "Invite to server": "Discord's client also offers a server without the permission when it has a vanity URL, and sends that instead; Yapfast doesn't keep servers' vanity codes, so it leaves those out." A member without `CREATE_INSTANT_INVITE` (or without a channel where they can invite) couldn't pick a server that has a vanity URL, even though anyone can share `https://discord.gg/{code}`.

## Review notes

- `crates/yapfast-discord/src/ready.rs`: `Server::vanity_url: Option<String>` is read from `vanity_url_code` in READY / `GUILD_CREATE` guild objects (nested `properties` or flat), and updated by `GUILD_UPDATE`; null or an empty string clears it (`apply_guild_properties`, tests for parsing and clearing).
- `crates/yapfast-discord/src/service/tracker.rs`: `GUILD_UPDATE` copies `vanity_url` (including a null clear) into the server; test added.
- `crates/yapfast-discord/src/service.rs`: new `send_invite_link(user, code)` shares a private `send_invite_message` with `send_invite` (same DM open/find, rate limit, `context_menu` send and `learn_message`), sending `https://discord.gg/{code}` in the DM without creating an invite. Existing `send_invite` behaviour is unchanged.
- `crates/yapfast-core/src/chat.rs`, `discord.rs`, `discord_text/account.rs`: `ChatServer::vanity_url`, `DiscordCommand::SendInviteLink { user, server, code }`, and dispatch through the existing `Event::InviteSent` / notice error path.
- `crates/yapfast-core/src/application/places.rs`: `invite_servers` lists a server when it has a vanity URL (regardless of `CREATE_INSTANT_INVITE` or channel visibility), or, as before, when the account holds `CREATE_INSTANT_INVITE` at server level and a channel where it holds `VIEW_CHANNEL | CREATE_INSTANT_INVITE`; self and unavailable servers stay out. `invite_to_server` prefers the vanity link when the chosen server has one, otherwise uses the existing channel-selection + `SendInvite` path.
- Tests: `crates/yapfast-core/src/application/members/tests.rs` (listing, preference over channel invites, non-vanity fallback, excluded servers, self exclusion, error notice), `crates/yapfast-iced/src/tests/menus.rs` (submenu now lists Club, Vanity and Premier and still hides Den and the account's own server), `crates/yapfast-discord/tests/fake_server/links.rs` (vanity invite sends no `POST /invites` and sends the DM link; snapshot carries vanity; `GUILD_UPDATE` changes/clears it), and the core fixtures `with_vanity` in `application/members/fixture.rs`.
- `testing/fake_discord.ts`: guild `properties.vanity_url_code` (Server defaults to `"server"`, fillers/env null), `POST /_control/guild` accepts a string or null `vanity_url_code`, vanity invite resolution uses the server setting; header comments updated.
- `docs/discord/servers.md`: documents the implemented vanity fallback.

## Verification

Ran on Windows 11 (x64, Rust 1.100.1, `fast` profile, native Cargo with MSVC, LLVM 23.1.7, NASM 2.16.03, Bun 1.5.0, Python 3.12):

- `cargo test --locked --profile fast -p yapfast-core --lib`: 997 passed, 0 failed, 36 ignored (targeted `invite` filter: 12 passed; `inviting_someone`: 1 passed).
- `cargo test --locked --profile fast -p yapfast-discord --lib`: 586 passed, 0 failed, 3 ignored (targeted `vanity` filter: 2 passed).
- `cargo test --locked --profile fast -p yapfast-iced --lib a_members_roles_tick_in_place_and_invite_to_server_lists_the_servers`: 1 passed.
- Fake Discord tests with Bun 1.5.0 (`-- --ignored --test-threads 1`): `links::` 5 passed (includes `makes_invites`), `servers::changes_server_settings_as_discords_client_does` 1 passed, `servers::lists_members_and_invites_as_discords_client_does` 1 passed.
- `cargo clippy --locked --profile fast -p yapfast-discord -p yapfast-core --lib --tests -- -D warnings`: passed.
- `cargo fmt --all -- --check`, `git diff --check`: clean. `python scripts/check-doc-links`: "Every link resolves."
- Before/after screenshots of the Invite to server submenu drawn through `iced_test` (below).

Skipped (not available here):

- Full workspace suite, full iced suite and full fake Discord suite; Linux `scripts/check --fast` and `scripts/test-fake-discord`; CI runs them.
- Real Discord by hand. The behaviour follows the documented client behaviour (the June 2026 Discord change where desktop falls back to vanity URLs); the key assumption is that vanity servers are listed and sent even without server/channel invite permissions, and that a vanity link is preferred when the account also has invite permission.

## Performance and resource costs

No measurable cost: `vanity_url` is one optional string per server in the ready snapshot, and inviting through a vanity URL replaces the `POST /channels/{id}/invites` request with the existing DM send. No new cache, file or background work.

## Dependencies

None: no manifest, `Cargo.lock` or CI changes.

## Risks / blockers

- Shares the existing `SendInvite` flow's failure reporting: if opening the DM or sending the link fails, the existing notice says why.
- Existing servers loaded before this change simply have no `vanity_url` until the next READY/GUILD_UPDATE, so they fall back to the old invite-permission rule.
- No new i18n strings (server names come from data; the menu label "Invite to server" is unchanged).

## Screenshots / recordings

Someone's menu with **Invite to server** open in the local `member_server` fixture, drawn by the window's software renderer through `iced_test`. On `main` the submenu lists only Club (the server where the account has invite permission). On this branch it also lists Vanity (no invite permission, vanity URL only) and Premier (invite permission and a vanity URL, for which the vanity link is preferred).

| Before | After |
| --- | --- |
| ![before](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/vanity-invite-before.png) | ![after](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/vanity-invite-after.png) |
