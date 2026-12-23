## Why

Markdown emphasis (`*italic*`, `_italic_`, `***bold italic***`) in Cyrillic, kana, Han and other scripts DM Sans lacks drew upright while Latin text was slanted. The iced client adds the system's fallback face for a script under an alias with both an upright and an italic entry (`load_face` in `crates/yapfast-iced-kit/src/fonts.rs`, so the shaper's preference for the text's own style finds it), but the face is one upright file; cosmic-text's swash renderer already knew how to skew a synthetic oblique (`CacheKeyFlags::FAKE_ITALIC`), and the flag was never set.

Fixes #716.

## Review notes

- `vendor/cosmic-text/src/font/mod.rs`: `Font` records whether its own tables say italic or oblique (`Font::is_italic`, read from Skrifa's attributes of the actual file, so an upright face cloned into the database under an italic alias still says upright).
- `vendor/cosmic-text/src/shape.rs`: `shape_run` notes whether the run asks for italic and, if so, which grapheme clusters the application says are emoji. `shape_fallback` takes those ranges and a `fake_italic` flag; when the run is italic and the chosen face is not truly italic (`!Font::is_italic`) it sets `CacheKeyFlags::FAKE_ITALIC` on the glyphs (swash skews them 14°, as its existing flag path does), leaving emoji clusters upright. Real italic faces (DM Sans Italic) are untouched.
- `vendor/cosmic-text/README.yapfast.md`: patch 8 documents the change.
- `crates/yapfast-iced-kit/src/fonts.rs`: new test `italic_in_a_fallback_script_is_slanted_synthetically`, a `synthetic_italics` helper, and a test-only `fonts_guard` mutex shared by the two tests that drive `load_wanted`; without it, one test's `load_wanted` call can consume the other's queued script font and make the other test fail.
- `docs/client/structure.md`: the fonts bullet notes the synthetic oblique.

## Verification

Ran on Windows 11 (x64, Rust 1.100.1, `fast` profile, native Cargo with MSVC, LLVM 23.1.7, NASM 2.16.03, Bun 1.5.0, Python 3.12):

- `cargo fmt --all -- --check` and `rustfmt --edition 2021 --check vendor/cosmic-text/src/shape.rs vendor/cosmic-text/src/font/mod.rs`: passed.
- `cargo test --locked --profile fast -p yapfast-iced-kit --lib`: 111 passed, 0 failed; ran 10 times in a row after adding the guard, all passing.
- The new test asserts that Latin italic stays on DM Sans's own italic (no `FAKE_ITALIC`), italic and bold-italic Cyrillic shaped from the system fallback face get `FAKE_ITALIC`, upright Cyrillic does not, and an emoji cluster drawn in italic text never gets it. It returns early with a message if the machine has no system font with Cyrillic (the existing `a_character_no_font_has_gets_the_systems_font_once` test does the same for its test character).
- `cargo test --locked --profile fast -p yapfast-iced --lib`: 868 passed, 1 failed; the failure is the pre-existing Windows-only `tests::settings::discords_sounds_download_for_every_sound_and_go_again` (a `\` against a `/` path), in a test this PR doesn't touch.
- Before/after picture drawn from the local preview in `iced_test` (below), on `main` and on this branch.

Skipped (not available here):

- `cargo clippy` on the changed crates / the vendored crate, the full workspace test suite, and Linux `scripts/check --fast` / `scripts/test-fake-discord`; CI runs the workspace checks.
- Real Discord by hand: the change is purely in the window's text shaping and drawing; the preview uses the same shaper and renderer as the window.
- Linux font selection: fontconfig may pick a different fallback face for a script than the Windows fonts used in the test; the code path is the same alias/italic-face lookup.

## Performance and resource costs

No measurable cost: `Font` grows by one `bool`, computed once when a font is loaded; when a run is italic, `shape_run` walks its graphemes once to note emoji clusters (`FontFallbackIter::is_emoji` is the existing predicate), and swash skews glyphs only while rasterizing glyphs that carry `FAKE_ITALIC`. No new cache, file or background work.

## Dependencies

None: no manifest, `Cargo.lock` or CI changes (`skrifa` is already a dependency of the vendored cosmic-text).

## Risks / blockers

- This is a synthetic oblique (the upright fallback glyphs skewed 14°), not a true italic drawing; the system fallback faces for Cyrillic, kana and Han on these platforms typically have no italic face (Chromium synthesizes oblique in the same situation).
- The skew is subtle on CJK glyphs at UI sizes because their strokes are denser than narrow Latin/Cyrillic letters; the before/after screenshot shows it (Cyrillic is obvious, kana/kanji is a smaller visual change).
- `vendor/cosmic-text` is patched into the workspace, so changing it recompiles iced and the window's crates; no API changed outside the crate except the internal `shape_fallback` signature and the new `Font::is_italic`.
- Script fonts loaded for a specific character through `Fallback::missing` also go through `shape_fallback`; they get the same synthetic oblique while italic, and emoji clusters from the application's `is_emoji` stay upright.

## Screenshots / recordings

The local preview with one message:

```
Markdown in other scripts:
*italic* / **bold** / ***bold italic***
test *тест* *てすと* *四谷文化センター* / *latin*
test _тест_ _てすと_ _四谷文化センター_ / _latin_
**тест てすと 四谷文化センター** / ~~тест てすと 四谷文化センター~~
```

On `main` (top of each pair: Latin italic is slanted, Cyrillic and kana/Han italic and underscore-italic are upright) and on this branch (bottom: Cyrillic italic is slanted, kana/Han italic is slightly slanted). Drawn by the window's software renderer through `iced_test`.

| Before | After |
| --- | --- |
| ![before](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/italic-before.png) | ![after](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/italic-after.png) |
