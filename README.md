# gsp-visualizer

> **Disclaimer:** this project was developed with the assistance of AI
> (Claude, Codex and other coding agents) under the operator's direction and
> review.

A Skyline plugin for Super Smash Bros. Ultimate 13.0.5. On the Quickplay
character select it adds a line under the hovered fighter's GSP: the GSP
Elite Smash takes, and how many wins in a row get you there.

<video src="https://git.syntaxbyexample.com/intpa/gsp-visualizer/media/blob/f6a9790f64c38942943ea53ea59fd3fae351c57d" aria-label="Hovering fighters on the Quickplay character select" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/hover.mp4)

*Eden, 2026-10-30, run e04, 0.1.0 release build (`80af4f63…`): unplayed
fighters (rating 1500), Preferred Rules Time 3:00, the server's threshold 1642
(GSP 14,749,911).*

A fighter already in Elite Smash shows the losses in a row that would take
it out instead:

<video src="https://git.syntaxbyexample.com/intpa/gsp-visualizer/media/blob/c0617f7b744c6567fdd8859f8262af32ad8b85f2" aria-label="The label for a fighter in Elite Smash" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/in-elite.mp4)

*Eden, 2026-11-29, 0.3.0 release build (`879ef69b…`): Sephiroth is in
Elite Smash and shows two losses. Pyra/Mythra, not in Elite, shows two wins.*

- **Threshold:** read from the server's Elite Smash setting on every hover
  and turned into GSP by the game's own converter, so it follows the server
  as the threshold and the player count change. Nothing is hard-coded. Eden
  replays one recorded server reply, hence the fixed 1642 in the clips.
- **Estimate:** the game's own rating update, run on the fighter's record
  against opponents at your rating. It follows your Preferred Rules time
  limit: with the recorded server settings a 2:00 match moves the rating 0.9
  times as far as a 3:00 one.
- **Only the text changes:** no rating, network or match state.
- **Works next to other plugins:** if another plugin hooks the same place,
  both keep working, and other plugins can show the label themselves
  ([details](docs/CSS-LABEL.md#what-the-plugin-does)).
- **Small:** 124 KiB of game memory once loaded (code and data), no heap
  use.

## Current release

**v0.3.1** (2026-12-29) is the current release. Maintenance release: rebuilt with a repaired Switch toolchain. It fixes a memory error that could cause crashes; nothing else changed. It behaves as v0.3.0, described below. Tested in Eden, not yet on a Switch. [Download](https://git.syntaxbyexample.com/intpa/gsp-visualizer/releases/tag/v0.3.1)

gsp-visualizer v0.3.0 · 2026-11-18. For Quickplay players tracking the Elite Smash threshold.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [23.5.0](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Atmosphère | [1.12.2](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [Patched Atmosphère](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Releases resources when a plugin fails to load. |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Patched Skyline](https://git.syntaxbyexample.com/intpa/skyline) | Protects the log queue when multiple threads write to it. |

### Install

1. Fully close Smash. Open [the v0.3.1 downloads](https://git.syntaxbyexample.com/intpa/gsp-visualizer/releases/tag/v0.3.1).
2. Copy `libgsp_visualizer.nro` to `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libgsp_visualizer.nro`, replacing the previous file.
3. Start Smash.

Keep `manifest.json` and `SHA256SUMS.txt` on your computer for file verification.

**Update** Close Smash and replace the existing NRO at the same path.

**Uninstall** Close Smash, delete `libgsp_visualizer.nro` from the plugins folder and restart Smash.

### What changed

| Feature | Change |
| --- | --- |
| [Elite threshold](https://git.syntaxbyexample.com/intpa/gsp-visualizer/src/tag/v0.3.0/docs/ELITE-ESTIMATE.md) | Shows the current threshold beneath the hovered fighter’s GSP. |
| [Wins and losses](https://git.syntaxbyexample.com/intpa/gsp-visualizer/src/tag/v0.3.0/docs/ELITE-ESTIMATE.md) | Estimates consecutive wins to enter Elite or losses to leave it. |
| [Other menu plugins](https://git.syntaxbyexample.com/intpa/gsp-visualizer/src/tag/v0.3.0/docs/CSS-LABEL.md) | Keeps the label visible alongside another plugin using the same menu hook. |

### Tested on

**Hardware tested:** The release ran on a Nintendo Switch across four boots in an 8.5-hour session on December 5, 2026, with no crash or hang.

<details>
<summary>Test results</summary>

| Feature | Hardware | Eden |
| --- | --- | --- |
| Elite threshold | Operator confirmed the Quickplay label on November 2 | yes |
| Wins and losses | no | yes |
| Other menu plugins | no | yes |

“No” marks an unrecorded feature check.

Eden coverage used English and a simulated server.

</details>

### Known limits

The estimate assumes opponents at your rating. [Details](https://git.syntaxbyexample.com/intpa/gsp-visualizer/src/tag/v0.3.0/docs/ELITE-ESTIMATE.md).

## Build

```text
cargo test
cargo skyline build --release
```

## Tested

Eden, 2026-10-30 and 2026-10-31 (UTC), one console on LAN Online with a
rating runtime, English: 0.1.0, 0.2.0 and 0.3.0 installed and labelled every
hovered fighter, and the values the diagnostic builds logged matched the
game's. 0.3.0 also ran with stand-ins for a plugin that hooks the same place
without sharing: the label still showed and the stand-ins still ran.
Details: [docs/CSS-LABEL.md](docs/CSS-LABEL.md).

Switch, 2026-11-02, 13.0.5 on Nintendo's servers (Quickplay), next to 15
other plugins: 0.3.0 (`879ef69b…`, built from `a0dac0f`) logged
`role=owner apply=stock/near guests=0 label=on result=installed
heap_allocations=0` on each of four boots, and the operator reported the
label working in that play session.

<details>
<summary>November 2 scope</summary>

Other languages were outside that check.

</details>

## Research

- [docs/gsp-formula/](docs/gsp-formula/): how 13.0.5 updates GSP after a
  win or loss, with every Eden number reproduced, and the models and image
  readers used.
- [docs/ELITE-ESTIMATE.md](docs/ELITE-ESTIMATE.md): the threshold's source
  and the estimate, with example counts.
- [docs/CSS-LABEL.md](docs/CSS-LABEL.md): the character select hook and the
  Eden check.

## License

MIT
