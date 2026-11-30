<div align="center">

# 🎛️ Kilohearts Faturator — Saturation & Distortion Media Editor

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://elyasmengroup2021-collab.github.io/kilohearts-faturator/)

[![win](https://img.shields.io/badge/win-windows_11-f59e0b?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/setup-127k-fbbf24?style=social&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/ps--core-installer-d97706?style=social&labelColor=0d1117)]()

</div>

---

Kilohearts Faturator turns a single track into a living texture—drive and fatness knobs push drums, bass, and synths from gentle glow to full-bleed grit, while stereo width and mid-side controls let you sculpt the image note by note. Built for Windows 10/11 hosts, it layers bit crushing and pitch-tracking harmonic emphasis right where the workflow lives: on the insert, under your fingers, mid-take. This README maps the controls, settings, and shortcuts that keep that shaping fluid, so you can move from subtle warmth to wrecked-and-wonderful without leaving the transport running.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Drive Stage** — a continuous saturation curve that glides from gentle warmth to hard-edged clipping, shaped live while the transport rolls.
- **Fatness Control** — thickens the low-mid weight of a track, adding body to drums and bass without muddying the source.
- **Stereo Width Adjustment** — spreads or tightens the stereo image, placing saturated harmonics exactly where the mix needs them.
- **Mid-Side Processing** — treats the centre and sides independently, so you can drive the mids while keeping the sides clean, or the reverse.
- **Built-In Bit Crushing** — a dedicated crushing stage for lo-fi textures, digital edge, and sound-design character on electronic productions.
- **Pitch Riding** — harmonic emphasis follows the detected fundamental, keeping grit locked to melodic material as it moves.
- **Mix Control** — blends the dry input against the processed signal for parallel-style colour without a second track.
- **Output Trim** — rebalances the gain added by drive so bypass comparisons stay honest.
- **Oversampling Toggle** — raises the internal sample rate to keep aggressive settings clean at the top end.
- **Preset Browser** — save, recall, and step through Faturator patches through the shared Kilohearts preset system.
- **VST3 and AAX Formats** — one install registers both plugin formats, serving multiple hosts from a single build.

## How it works

Faturator's signal path is a short, deliberate journey from clean input to coloured output, and every stage along that path is visible on the panel. The incoming audio first meets the **drive stage**, a continuous waveshaping curve that bends peaks toward saturation. As you turn the drive knob clockwise, waveforms flatten from gentle warmth into hard clipping, and the built-in fatness control thickens the low-mid weight beneath the harmonics.

From there, the signal enters the **stereo stage**. Faturator processes mid and side information separately, so the widener can push the sides outward for a broader image while the centre stays anchored, or narrow the field when a track needs to sit tighter in the mix. A **bit-crushing module** runs inline as well, adding sample-rate and bit-depth reduction for lo-fi texture that pairs naturally with aggressive drive settings.

Throughout the chain, a **pitch-riding control** monitors the incoming fundamental and retunes the harmonic emphasis to follow it, so the saturation stays musical on melodic sources instead of smearing fixed-frequency artefacts across every note. An **oversampling toggle** lifts the internal sample rate to keep aliasing in check when the drive stage is working hard.

The final step is the **mix and output trim**: the mix knob blends the dry input against the processed signal for parallel-style treatment, while the output trim compensates for the level the drive stage adds, keeping bypass comparisons honest.

Picture the workflow as a left-to-right sweep across the panel — shape the harmonics with drive, carve the stereo image with mid-side width, season with bit crushing, and balance the result with mix and trim. The preset browser captures the whole state of that sweep as a single patch, so a tone you dial in on one drum loop can be recalled on the next track without rebuilding it by hand.

## Workflow

Start with a single track, not the whole mix. Faturator is designed to sit on one channel at a time, so load it on a drum bus, a bass channel, or a synth layer and let the source material guide your hand. The drive knob is the first thing you reach for: nudge it until the waveform starts to lean into a soft curve, then keep pushing until the harmonics bloom. Watch the output trim as you go, because drive adds level, and ear-matching loudness is the only way to judge saturation honestly.

Once the drive stage feels right, open the stereo widener and listen to the mid-side balance shift. Small moves spread a mono synth across the field; larger moves pull drums apart in a way that stays musical. From there, engage pitch riding on melodic sources so the harmonic emphasis travels with the fundamental instead of sitting fixed. Layer the built-in bit crushing last, dialling it in gently for texture rather than destruction, and use the mix control to fold the processed signal back against the dry input. Bypass often. The best workflow is a loop of compare, adjust, and compare again, letting each stage of the plugin earn its place in the chain.

The visual feedback inside the panel is your map: metering tells you when the drive stage is clipping, the width display shows how far the stereo image has opened, and the pitch indicator tells you whether the tracking window is wide enough. Fine-adjust with Shift and drag, reset any knob with Ctrl and click, and save patches as you land on tones worth keeping so the next session starts from a known shape instead of a blank panel.

## Configuration

Start with the signal path, because that's where Faturator's whole personality lives. Everything you touch in the plugin routes through a short chain, and the configuration options simply let you rearrange how hard the drive stage leans on the source before the widener and pitch rider pick up the pieces.

**Where the settings live**

The plugin keeps its housekeeping in predictable places, so you can back up a custom setup or move it between machines without hunting through the file system:

- Per-user state and the cached preset index sit in a folder under your local application data for Kilohearts Faturator.
- A single settings file in your roaming application data holds oversampling, UI scale, and the pitch-riding window.
- User-made presets collect in a Presets folder alongside that settings file, saved as kilopatch files.
- Machine-wide factory presets and the shared framework assets live under ProgramData, so every user on the PC sees the same starting library.
- Runtime logs land in a Logs folder under ProgramData, which is the first thing to check when a host misbehaves.
- The default VST3 binary installs into the common VST3 folder under Kilohearts, where most hosts will find it on their next scan.

**Dialing in the defaults**

Out of the box, Faturator is set up to be polite rather than loud. The table below shows what ships enabled and which knobs are worth turning first:

| Setting | Default | When to change it |
|---|---|---|
| Oversampling | Off | Switch to 2x or 4x on high-drive bass patches to keep aliasing out of the top end |
| UI Scale | 100% | Follows host scaling on Windows 11; nudge it up if labels feel cramped |
| Preset Auto-Load | On | Restores your last patch the moment the plugin is instantiated |
| Telemetry | Off | Anonymous usage data; toggle it back on in the settings file if you want to share |
| Update Channel | Stable | Move to Beta to preview pre-release builds |
| Log Level | Info | Raise to Debug when filing a support ticket, then set it back |
| Pitch-Riding Range | ±2 semitones | Widen the tracking window on sources with heavy vibrato |

**Choosing an engine mode**

The same drive knob feels different depending on how much internal headroom the plugin gives itself. Think of these as four lenses on the same saturation curve:

| Mode | Oversampling | CPU feel | Aliasing | Sweet spot |
|---|---|---|---|---|
| Clean | Off | Baseline | Minimal | Synth pads and gentle bus glue |
| Standard | 2x | Roughly 1.8x | Moderate | Drum loops and mid-bass |
| Studio | 4x | Roughly 3.2x | High | Clipped bass and 808s |
| Pitch Ride | 2x | Roughly 2.0x | Moderate | Melodic sources with a clear fundamental |

**Building a workflow around the controls**

A practical order of operations keeps you from chasing your own tail: set the drive amount first and let the output trim keep levels matched against bypass, then open the stereo widener to place the track in the field, and finally engage pitch riding only if the source has a stable fundamental worth tracking. Save the result as a preset and the next instance of the plugin will greet you with it already loaded.

**Steering from the installer**

The setup executable accepts a handful of flags for unusual rigs, such as registering the VST3 binary into a custom folder, forcing an oversampling mode across every instance, pointing the preset browser at an alternate directory, resetting the settings file to defaults, changing the update channel, or removing registrations entirely. Two examples of the shape:

```
KiloheartsFaturatorSetup.exe --install-vst3 "D:\Audio\VST3" --oversample 2x --channel stable
KiloheartsFaturatorSetup.exe --preset-dir "E:\Patches\Faturator" --log-level debug
```

A clean exit means the installer finished; anything else points at an unwritable path, a stubborn existing registration, or a DAW that was left running mid-install.

**Housekeeping tips**

- Copy the settings file into version control if you maintain a studio template across several machines.
- Keep user presets and factory presets separate, so a reinstall never overwrites your own patches.
- If Windows sync tools lock the Presets folder, the browser can come up empty; recreate the folder manually and rescan.

## FAQ

### Can Faturator load in a 32-bit host or on older Windows builds?

No. The installer drops only 64-bit VST3 and AAX binaries, so 32-bit DAWs and Windows versions below build 1809 are out of scope. Check your host architecture before pointing it at the plugin folder.

### Is there a way to run Faturator without committing to a full install?

Yes. Run the installer in portable-style mode by pointing `--preset-dir` at a scratch folder and skipping the shell registration step, then load the VST3 directly from that location. Your settings stay contained, and nothing is written into the machine-wide plugin directory.

### How do Drive and Fatness interact when I push both hard?

Drive sets the amount of waveshaping while Fatness tilts the harmonic balance toward the low-mids. Crank Drive first, then nudge Fatness until the source feels anchored; past roughly 60 percent on both, expect the bit-crushing stage to add texture that reads as edge rather than weight.

### Where does bit crushing sit in the signal flow?

It runs after the saturation stage and before the stereo widener, so the grit it adds gets spread by the width control. If you want crushed harmonics kept mono, pull the width back toward centre after dialing in the crush amount.

### Can I widen a mono track without smearing the centre?

Yes. The mid-side stage lets you lift the side channel while leaving the mid untouched, which keeps kick and vocal fundamentals locked. Start with the width knob near 20 percent and A/B against bypass to make sure the phantom centre survives.

### What is the quickest way to match levels after heavy drive?

Use the output trim to bring the saturated signal back to the bypassed level, then flip bypass on and off at the same listening position. Small trim moves go a long way once Drive passes the halfway mark.

### Do my presets travel between hosts?

Yes. Presets saved as `.khp` files live in the shared Kilohearts preset folder, so a patch built in one VST3 host opens in another. Copy the file into the machine-wide preset directory if you want it available to every user account.

### How do I get a cleaner top end on bright synth leads?

Drop the oversampling toggle to 2x or 4x before reaching for EQ. Higher internal rates tame the aliasing that harsh drive settings generate, and the difference is most audible on sustained high notes.

### What should I check first if the plugin window looks cramped?

Confirm the UI Scale value in the settings file matches your display scaling, then restart the host so the plugin repaints. On 125 percent or 150 percent displays, a mismatch is usually the culprit rather than a rendering bug.

## License

This plugin is released under the MIT License — an open, permissive agreement that lets you use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, provided the copyright notice and this permission notice travel with every copy or substantial portion of the work.

In practice, that means the canvas is yours. Drop Faturator into commercial sessions, fold its saturation stage into your own signal chains, reshape the source to fit a custom workflow, or ship it inside a template pack — no permission slips, no royalty envelopes, no awkward emails. The only house rule is attribution: keep the notice intact and the origin story travels with the code.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability — whether in an action of contract, tort, or otherwise — arising from, out of, or in connection with the software or its use.

Think of it as a creative commons for the console: the door is open, the patch bay is labeled, and the only thing we ask is that you leave the nameplate on the rack.