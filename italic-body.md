## Why

Fixes #716. In Markdown, Cyrillic, kana, Han and other scripts DM Sans lacks drew *italic*, **bold**, ***bold italic*** and headings (**bold** runs) badly beside Latin: italic text stayed upright while Latin was slanted, and bold text stayed at regular weight while Latin was bold (as in the issue's screenshot, where only the Latin words in the bold, bold-italic and `## h2` lines are bold).

The iced client loads the system's fallback face for a script under an alias with both an upright and an italic entry (`load_face` in `crates/yapfast-iced-kit/src/fonts.rs`, so the shaper's preference for the text's own style finds it), but that file is one static upright face with no italic and no bold weight. cosmic-text's swash renderer already knew how to skew a synthetic oblique (`CacheKeyFlags::FAKE_ITALIC`, never set) and swash can embolden an outline, but nothing set or applied a synthetic bold.

## Review notes

- `vendor/cosmic-text/src/font/mod.rs`: `Font` records whether its own tables say italic or oblique (`Font::is_italic`), its own declared weight, and whether it varies along `wght` (`variable_weight`). `Font::fakes_bold(weight)` is true for a requested weight of 600 or more when the face is static and its own weight is below what was asked; a variable font such as DM Sans gets its real weights and needs nothing synthetic. Skrifa's attributes/axes read the actual file, so an upright face cloned into the database under an italic alias still says upright.
- `vendor/cosmic-text/src/glyph_cache.rs`: new `CacheKeyFlags::FAKE_BOLD` (the existing `FAKE_ITALIC` path is unchanged).
- `vendor/cosmic-text/src/shape.rs`: `shape_run` notes whether the run is italic and collects emoji clusters when italic or at weight 600+. `shape_fallback` takes those ranges plus `fake_italic` and `fake_bold`; it sets `FAKE_ITALIC` when italic text falls back to a face without a true italic, `FAKE_BOLD` when bold text falls back to a static face lighter than asked, and clears both on emoji clusters (emoji stay upright and light). Bold-italic runs get both flags. Headings are bold runs, so they are covered by the same flag.
- `vendor/cosmic-text/src/swash.rs`: `synthetic_bold` is a twenty-fourth of the glyph size (as FreeType's synthetic bold does); `swash_image` passes it to `Render::embolden` and the outline-command path calls `Outline::embolden` before the existing 14° `FAKE_ITALIC` skew.
- `vendor/cosmic-text/README.yapfast.md`: patch 8 now documents both synthetic obliques and synthetic bolds; `docs/client/structure.md` fonts bullet updated.
- `crates/yapfast-iced-kit/src/fonts.rs`: `synthetic_italics` is now a thin wrapper over `synthetic_flags` returning `(fake_italic, fake_bold)`; new test `bold_in_a_fallback_script_is_emboldened_synthetically` covers DM Sans's variable weight (no fake bold), regular/semibold/bold/black Cyrillic, bold-italic getting both flags, emoji staying light, and a kana/Han heading-weight run. The two tests that drive `load_wanted` keep the existing `fonts_guard` mutex so one can't consume the other's queued script font.

## Verification

Ran on Windows 11 (x64, Rust 1.100.1, `fast` profile, native Cargo with MSVC, LLVM 23.1.7, NASM 2.16.03, Bun 1.5.0, Python 3.12):

- `cargo fmt --all -- --check`: passed (the vendored `swash.rs` has pre-existing formatting differences from this rustfmt; only the new code was hand-formatted to match the file).
- `cargo test --locked --profile fast -p yapfast-iced-kit --lib`: 112 passed, 0 failed (includes the italic and bold fallback tests; the `fonts_guard` tests ran 10 times in a row clean before the bold addition).
- `cargo test --locked --profile fast -p yapfast-iced --lib`: 868 passed, 1 failed; the failure is the pre-existing Windows-only `tests::settings::discords_sounds_download_for_every_sound_and_go_again` (a `\` against a `/` path), in a test this PR doesn't touch.
- `cargo clippy --locked --profile fast -p yapfast-iced-kit --lib --tests`: passed with no warnings.
- `python scripts/check-doc-links`: "Every link resolves."
- Before/after screenshots drawn from the local preview in `iced_test` (below), on `main` and on this branch.

Skipped (not available here):

- `cargo clippy` on the vendored crate and the full workspace, Linux `scripts/check --fast` / `scripts/test-fake-discord`; CI runs the workspace checks.
- Real Discord by hand: the change is purely in the window's text shaping and drawing; the preview uses the same shaper and renderer as the window.
- Linux font selection: fontconfig may pick a different fallback face for a script (and some fonts are variable); the code path is the same and `Font::fakes_bold` skips variable `wght` fonts.

## Performance and resource costs

No measurable cost: `Font` grows by one `f32` and two bools, computed once when a font is loaded; when a run is italic or semibold-and-up, `shape_run` walks its graphemes once to note emoji clusters (`FontFallbackIter::is_emoji` is the existing predicate), and swash skews or emboldens glyphs only while rasterizing those carrying `FAKE_ITALIC` / `FAKE_BOLD`. No new cache, file or background work.

## Dependencies

None: no manifest, `Cargo.lock` or CI changes (`skrifa` is already a dependency of the vendored cosmic-text).

## Risks / blockers

- Both are synthetic faces (upright glyphs skewed 14°; real outlines emboldened by size/24), not true italic or bold drawings; the system fallback faces for Cyrillic, kana and Han on these platforms typically have no italic and no bold face loaded by `language_font` (Chromium synthesizes both in the same situations).
- A static fallback face that declares a bold weight is left as drawn; a static regular face gets synthetic bold for requested weights of 600 and up when its own weight is below the request. Variable fonts with a `wght` axis (DM Sans, some Noto families on Linux) use their real weights and get no synthetic bold.
- The skew is subtle on CJK glyphs at UI sizes because their strokes are denser than narrow Latin/Cyrillic letters; the synthetic bold is clearly visible in the screenshots for heading, bold and bold-italic Cyrillic and kana/Han.
- `vendor/cosmic-text` is patched into the workspace, so changing it recompiles iced and the window's crates.
- Emoji are kept out of both synthetic paths: their `FAKE_*` flags are cleared for clusters the application's `is_emoji` names.

## Screenshots / recordings

The local preview with one message (zoomed crop of the message block):

```
Markdown in other scripts:
## Heading тест てすと 四谷文化センター
*italic* / **bold** / ***bold italic***
test *тест* *てすと* *四谷文化センター* / *latin*
test **тест** **てすと** **四谷文化センター** / **latin**
test ***тест*** ***てすと*** ***四谷文化センター*** / ***latin***
```

On `main`: Latin is slanted/bold as Markdown asks, while Cyrillic, kana and Han in the heading, italic, bold and bold-italic lines are upright and regular weight. On this branch: the heading and bold line are bold in every script, the italic line is slanted in every script, and the bold-italic line is both bold and slanted in every script. Drawn by the window's software renderer through `iced_test`.

| Before | After |
| --- | --- |
| ![before](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/markdown-before.png) | ![after](https://raw.githubusercontent.com/jersuxsss/yapfast/pr-assets/markdown-after.png) |
