# EffectCraft with OFX plugin, script and presets helper support

> [!WARNING]
> **Unofficial and early.** This is a copy of [EffectCraft](https://github.com/storytold/effectcraft) with pull requests that
> are **not merged yet**. It isn't made or supported by the EffectCraft team. Please report problems with it
> [here](https://github.com/khuxx/effectcraft-with-ofx-plugin-script-and-presets-helper-support/issues), not to them. For the real EffectCraft, go to
> [storytold/effectcraft](https://github.com/storytold/effectcraft).

Use it if you want to try **OpenFX plug-ins, After Effects scripts and After Effects presets** in EffectCraft before the pull
requests are merged.

## The two helpers

EffectCraft loads plug-ins, scripts and presets through helpers: small programs next to it. They are not in this repository.

| Helper | For | Where |
|---|---|---|
| OpenFX helper | OpenFX plug-ins (`.ofx`) | [glumbis/ec-extension-ofx](https://github.com/glumbis/ec-extension-ofx) |
| EC Script and Preset Helper | After Effects scripts (`.jsx`, `.jsxbin`) and presets (`.ffx`) | [khuxx/ec-script-and-preset-helper](https://github.com/khuxx/ec-script-and-preset-helper) |

After Effects plug-ins (`.aex`) don't work with this version, so a preset that uses one loads without that effect's look.

## Build and use

1. Install [Rust](https://rustup.rs) and what EffectCraft needs, see [CONTRIBUTING.md](CONTRIBUTING.md).
2. In this folder run `cargo run --release -p effectcraft`.
3. Install the helpers you want. Each has its own steps in its readme.
4. In EffectCraft choose **Effect ▸ Scan for Effect Helpers**.

## What is different from EffectCraft

It is EffectCraft's `main` of 27 December 2026 plus these pull requests:

| Part | Pull requests |
|---|---|
| **Plug-ins and helpers** | [#5157](https://github.com/storytold/effectcraft/pull/5157) presets, buttons and a window that doesn't wait, [#5158](https://github.com/storytold/effectcraft/pull/5158) GPU rendering, [#5159](https://github.com/storytold/effectcraft/pull/5159) leftover files on Windows, [#5160](https://github.com/storytold/effectcraft/pull/5160) memory while exporting |
| **Presets** | [#5805](https://github.com/storytold/effectcraft/pull/5805) a helper can answer with a whole preset |
| **Scripts** | [#5763](https://github.com/storytold/effectcraft/pull/5763) names, order and units, [#5768](https://github.com/storytold/effectcraft/pull/5768) paint and puppet, [#5769](https://github.com/storytold/effectcraft/pull/5769) viewer, menu numbers and project, [#5770](https://github.com/storytold/effectcraft/pull/5770) older JavaScript, [#5772](https://github.com/storytold/effectcraft/pull/5772) script windows, [#5773](https://github.com/storytold/effectcraft/pull/5773) files and folders, [#5775](https://github.com/storytold/effectcraft/pull/5775) system commands |
| **Expressions** | [#5759](https://github.com/storytold/effectcraft/pull/5759) names and functions, [#5760](https://github.com/storytold/effectcraft/pull/5760) faster expressions |
| **Text, effects, camera, keyframes** | [#5735](https://github.com/storytold/effectcraft/pull/5735) text animators, [#5741](https://github.com/storytold/effectcraft/pull/5741) sixteen changed effects, [#5757](https://github.com/storytold/effectcraft/pull/5757) time effects on adjustment layers, [#5736](https://github.com/storytold/effectcraft/pull/5736) camera blur, [#5740](https://github.com/storytold/effectcraft/pull/5740) keyframe speed, [#5738](https://github.com/storytold/effectcraft/pull/5738) resizing a composition, [#5774](https://github.com/storytold/effectcraft/pull/5774) small differences |
| **After Effects projects (`.aep`)** | [#5761](https://github.com/storytold/effectcraft/pull/5761) shapes, [#5762](https://github.com/storytold/effectcraft/pull/5762) text, lights and effects |

A few small parts are only here and in none of these, because other people's open pull requests already do them in
EffectCraft: stroke dashes, light shadows, four effects from `.aep` files (Strobe Light, Warp, Detail-preserving Upscale and
Selective Color), Polar Coordinates, Effect Opacity, and script functions such as `localize`, `toSource`, `isValid` and guides.

When a pull request is merged into EffectCraft, you don't need this copy for that part any more.

## What was tested

Tested on Windows 11 with both helpers, on 27 and 28 December 2026. macOS and Linux are not tested yet.

| Part | Result |
|---|---|
| Scripts | 427 buttons, settings and windows of After Effects scripts, plus the Duik tools: same result as in the version the pull requests were made from |
| Presets | 1,142 `.ffx` presets load without an error |
| OpenFX plug-ins | 12 plug-in buttons, 52 presets and 23 plug-in effects: none is wrong that was right before |
| EffectCraft's own tests | 9,465 passed. 23 failed, and those fail in the unchanged EffectCraft on the same PC too |

## Licence

The same as EffectCraft: [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), with [NOTICE](NOTICE) and
[ATTRIBUTION.md](ATTRIBUTION.md). The ArtCraft name and logos belong to the ArtCraft Team.

Put together by [@khuxx](https://github.com/khuxx), mostly written with Claude Code.

What EffectCraft itself can do, with its 308 effects: [its own readme](https://github.com/storytold/effectcraft#readme).
