# 5-wire

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The cable model is
> verified numerically by an offline harness that drives the real plugin class
> in a headless GL context (see [Status](#status)). In Resolume it has only had
> its preset menu checked (Arena 7.29 on macOS), which sets values and reads them
> back rather than looking at the picture, and **no real cable run has been
> photographed and compared against it**. The physics is right, but whether the
> amounts match a particular lead on a particular floor is untested. Check it in
> your own rig before you trust it in front of an audience.

A long run of VGA or RGBHV, and the amplifier at each end of it, as an FFGL
effect for [Resolume](https://resolume.com) Arena and Avenue. Soft pictures, smeared
captions, ghosts, colour fringes and hum bars, all worked out from the cable rather than
drawn on. Anyone who's had to run VGA the length of a ballroom will recognise the lot.

**Video:** [What it does, in 40 seconds](https://www.youtube.com/watch?v=CGt9p3fhMJc)
**Try it in your browser:** [5-wire-demo.stoatworks-labs.com](https://5-wire-demo.stoatworks-labs.com), with the plugin's own shaders on real pixels.

The [project page](https://stoatworks-labs.com/software/5-wire/) has the downloads, the [user guide](https://stoatworks-labs.com/software/5-wire/guide/) and the video.

![The same hundred metres of coax twice: soft with no fine detail, then equalised, sharp again and grainy](docs/hero.png)

<sub>Two renders of the plugin's own test card, both through the same 101 m of thin coax. The top
one has nothing done about it: the fine stripes have gone to flat grey because the cable ran out of
bandwidth before they did. The bottom is the same run with the equaliser at the display wound up.
The stripes are back, and so is the noise, because the equaliser sits after the point where the
noise joined the signal. Rendered by `fwtest`, the offline harness.</sub>

## The idea

**A cable is a filter, and the filter isn't symmetric.**

Coax loses the *square root* of frequency (skin effect), which is why the
datasheets quote dB per 100 m at a frequency, and why doubling the bandwidth you
ask of a cable costs 41% more loss rather than twice as much. A square-root loss
has a closed-form step response, `erfc( α / 2√t )`, and three things about it
are the whole plugin:

- it's **strictly causal**, so a bright edge smears to the **right** and only to
  the right. That direction is the difference between "long cable" and "someone
  applied a blur";
- it has a **tail hundreds of pixels long**, which is what streaking *is*: the
  soft picture and the smear behind the caption are the same curve rather than
  two effects;
- it has **one parameter**, from the cable type, the length and the pixel clock.

Everything else comes from *where in the chain a thing joins the signal*,
rather than having a control of its own:

| What you see | Why |
| --- | --- |
| A displaced repeat of the picture | Both ends are the wrong impedance. A ghost needs **two** mismatches — the far end to send it back and the amplifier to send it forward again — which is why a properly back-matched amplifier kills ghosting stone dead on an unterminated line. |
| Repeats that get softer the further out they land | Each bounce is two more trips down the same cable. A ghost as sharp as the picture is the clearest sign an effect drew it rather than derived it. |
| Coloured fringes on vertical edges | The three conductors are different lengths. Near-zero for five coaxes cut off one drum; tens of nanoseconds for a CAT5 balun, where the pairs are twisted at deliberately different rates and so genuinely differ in length. |
| Coloured **outlines**, but no colour cast on flat areas | Crosstalk couples a neighbour's *rate of change*, not its level. |
| Hum bars that **bend** the lines they cross | Hum is on the sync conductor too, not just the picture. |
| Jitter, and then a rolling frame | Sync came down the same cable, and the receiver ran out of margin. There is no Roll control. |
| A dark trail after a large bright area | The clamp failed, so the black level is following the picture's own average. |

## The argument

**Pre-Emphasis and Cable EQ are the same filter at opposite ends of the cable,
and they're not the same control.**

Both invert the cable, and both bring the picture back. But the noise, the
reflections and the crosstalk all join the signal *at the far end*:

- **Cable EQ** sits at the receiver, *after* them, and lifts them with the
  picture. A hundred metres equalised at the display is sharp **and grainy**,
  with the ghost lifted too.
- **Pre-Emphasis** sits at the amplifier, *before* them, and lifts nothing but
  the picture. It pays in headroom instead, because it overshoots every edge and
  the overshoot meets the rail. That's what **Headroom** is, and why turning it
  down clips the whites.

That's why a proper distribution amplifier offers both. Nothing in the plugin
asserts it; it comes out of the order of the passes.

The equaliser is calibrated in **metres**, like the knob on a real cable
equaliser. Set **EQ Length** for the wrong length and you get the wrong answer in
the recognisable way: under-equalised is still soft, and over-equalised rings and
puts a bright outline on the trailing side of every edge.

## Cables

| Type | What it stands for |
| --- | --- |
| **RGBHV Coax** | Five 75 Ω coaxes on BNC. What a fixed installation is made of, and near enough transparent at any length a room has. |
| **VGA Lead** | The moulded lead in the flight case: thin conductors, a foil wrap, a hood full of unshielded pigtails. Three times the loss of proper coax, and far more of the room gets in. |
| **Mini-Coax** | The compromise — real coax, but 28 AWG of it. |
| **CAT5 Balun** | UTP and passive baluns. The pairs are different lengths by design, which is why this one fringes colour that coax at the same length does not. |
| **Ribbon Loom** | No shield worth the name, conductors running parallel for their whole length. Which is the definition of a coupling capacitor. |

## Controls

**Cable:** Cable Type, Length, Pixel Clock, Termination, Ghosting, Bounces,
Skew, Crosstalk, Screening.
**Interference:** Noise, Hum, Mains, Ingress, Ingress Pitch.
**Sync:** Sync Level, Sync On Green, Jitter.
**Amplifier:** Gain, Red, Green, Blue, Pre-Emphasis, EQ Length, Headroom.
**Receiver:** Cable EQ, Output Gain, Black Level, DC Restore, Sample Phase.

Two are worth calling out, because they aren't what they look like:

- **Pixel Clock** isn't decoration. Everything in the cable happens in *time*,
  and the pixel clock is the only thing that turns a nanosecond into a pixel,
  so the same 30 m lead is invisible at 640×480 and a clearly visible ghost at
  1600×1200.
- **Sample Phase** is the "auto adjust" button on the front of every VGA
  monitor. At the right phase the receiver samples where the signal has settled;
  half a pixel out it samples the transition, and fine detail loses contrast and
  shimmers.

## Presets

House Run · Long Haul · Equalised · Pre-Emphasised · Unterminated · Skip Lead ·
CAT5 Extender · Losing Sync · Tired Amp · Dead Run

Try them side by side: **Long Haul**, **Equalised** and **Pre-Emphasised** are
the same hundred metres of cable with nothing done about it, fixed at the
display, and fixed at the amplifier.

**Resolume's own preset menu** (the dropdown at the top of the effect's panel)
has fourteen from v0.1.5: the ten above, which also set the Preset control so
the two agree, plus four the control doesn't have. **Ribbon Loom** is 30 m of
ribbon cable, heavy crosstalk and next to no screening;
**Ground Loop** is 24 m of VGA lead with a heavy hum bar; **Over-Equalised** is
37 m of VGA lead with the equaliser set for 120 m, so every edge rings;
**Sync on Green** puts a weak sync on the green conductor, so green shots
wobble. There's nothing to install: the first time Arena or Avenue loads
5-wire, it writes them into `Documents/Resolume Arena/Presets/Video Effects/SW
5-wire/` (Avenue's own folder in Avenue) before Resolume reads that folder.
Loaded anywhere but Resolume, it writes nothing. They leave Pixel Clock, Mains
and Arena's Opacity alone. 5-wire only replaces a preset it wrote and you
haven't changed: edit one and yours stays, delete one and it stays gone. Delete
the folder to get them all back, or set `STOATWORKS_ARENA_PRESETS=off` to stop
it writing anything.

<!-- downloads:start -->

## Download

**[v0.1.4](https://github.com/stoatworks-labs/5-wire/releases/tag/v0.1.4)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`5-wire-0.1.4-macos-universal.dmg`](https://github.com/stoatworks-labs/5-wire/releases/download/v0.1.4/5-wire-0.1.4-macos-universal.dmg) | 219 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`5-wire-macos-universal.zip`](https://github.com/stoatworks-labs/5-wire/releases/latest/download/5-wire-macos-universal.zip) | 182 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`5-wire-0.1.4-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/5-wire/releases/download/v0.1.4/5-wire-0.1.4-windows-x86_64-setup.exe) | 223 KB |
| x64 · .zip archive | [`5-wire-windows-x86_64.zip`](https://github.com/stoatworks-labs/5-wire/releases/latest/download/5-wire-windows-x86_64.zip) | 116 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/5-wire/releases](https://github.com/stoatworks-labs/5-wire/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Build

```
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build          # into ~/Documents/Resolume Arena/Extra Effects
```

macOS builds universal (arm64 + x86_64) by default. Add `-DCMAKE_OSX_ARCHITECTURES=arm64`
for a quicker development build.

## Status

`tools/verify.sh` runs everything. Here's what it shows:

- **The response is a cable's.** Unit gain at DC to 1e-5, strictly one-sided,
  never negative, never rising with frequency, and a measured −3 dB point that
  tracks the analytic square-root law across the usable range.
- **The equaliser is the inverse of it.** Unit DC gain, exactly flat when off,
  monotonically worse as the run gets longer, a recoverable cable corrected to
  within 4%, and never, at any length, softer than the cable on its own.
- **End to end.** One bright column through the whole chain comes out equal to
  the C++ kernel to within a thousandth of a level on four different cables, and
  delivers 99% of the light that went in.
- **The repeats land where the transit time puts them**, within two pixels, at
  three lengths, and a back-matched amplifier produces none at all against an
  open far end.
- **All ten presets survive all three host behaviours**, including the one
  Resolume actually has (it ignores parameter value events, which is enough to
  break a preset system that looks perfectly correct).
- **Resolume's preset menu matches the Preset control.**
  `tools/arena_presets_table.py --check`, and the preset kit's `build . --check`
  on the compiled-in XML.
- **All 30 controls change the picture.**
- The bundle exports `plugMain`, carries its own ID, names its own binary, and
  ad-hoc signs. The macOS build is universal by `lipo`.

Checked in a host: in Resolume Arena 7.29 on macOS every preset is in
Resolume's own menu, and applying each one gives exactly the values it asks for
(`arena_presets.py check`). That's all. The check sets values and reads them
back, so how the picture looks in Resolume is still unchecked, and it's never
been in any other FFGL host. The Windows build comes from CI and ships with
every release. v0.1.5's was loaded into Arena 7.27.1 in a Windows virtual machine
with no graphics card (Mesa's software renderer): it registers, its 36 controls
match, it draws, every control the check can reach changes the picture, and all
14 presets recall exactly. It has never run on a real Windows graphics driver.
There's no Linux build and no OpenFX build. The cable *numbers* (loss, velocity, skew) are
the manufacturers', but the crosstalk, pickup and sync constants are calibrated
by eye rather than measured.

## Documentation

- **[User guide](docs/USER-GUIDE.md)**: installing, what each control is for, and what to check when something looks wrong.
- **[AGENTS.md](AGENTS.md)**: the model, the invariants it rests on and the traps. Read it before changing the cable.

## Licence

MIT. See [LICENCE](LICENSE) and [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
