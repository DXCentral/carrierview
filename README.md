# Carrier View for SDR# — preview 0.1.4

A high-resolution carrier spectrum and waterfall for SDR# 1922 Beta, Windows x64 / .NET 10. Inspect offsets beyond Micro Tuner's ±30 Hz view, tune a plotted carrier, or select it for the native AM Co-Channel Canceller.

## Version display — 0.1.4

The installed **0.1.4.0** version is permanently visible above the compact waterfall, including when Carrier View is disabled. It is also shown in the full panel’s command row, floating window title, and Show/Hide button. Carrier analysis, clicking, tuning, CCC selection and display processing are unchanged from 0.1.3.

## Install

1. Close SDR# and extract the **preview ZIP** into the folder containing SDRSharp.exe.
2. The DLL belongs at `Plugins/SDRSharp.CarrierView/SDRSharp.CarrierView.dll`. Keep one copy; store backups outside SDR# and its Plugins folders.
3. Open **Menu → Plugins → Navigation : Carrier View**. The compact panel defaults to **Show Carrier View**. Open the full window and check **Enabled**.

The compact panel includes a small **clickable waterfall beneath Show/Hide**. **Left-click a carrier to tune to it**, using the same peak snapping and 1 Hz VFO tuning as the full view. **Right-click for the same measurements and actions**, including **Use for AM CCC**, pinning and copying a measurement. These actions work while the full window is hidden; the selected carrier is marked in both views. The compact waterfall follows the current view, continues updating while the full window is hidden and respects **Freeze**. Open the full window for wheel zoom, panning and display settings. Dragging across the compact waterfall does not tune. The preview shares the existing IQ analysis rather than starting another FFT/capture path.

The full interface can also be docked: clear **Use compact Show/Hide panel**. Window bounds and display preferences are saved on normal exit. Hiding the full window leaves enabled analysis running. It does not start the radio or choose a receiver.

## Carrier browsing

- **Nominal (kHz):** the fixed channel reference; offsets are measured from this frequency. **Current channel** rounds the tuned frequency to the selected 9 or 10 kHz grid. You can enter another reference manually.
- **Full span:** 2 kHz (±1 kHz), 1 kHz, 500, 200, 100, 50, 20 or 10 Hz across. Wheel zoom and the span selector keep the current view center fixed, rather than following the pointer. Clicking a carrier makes it the next zoom center; hovering does not. Drag horizontally to pan above/below nominal; zoom then retains that deliberately panned center. **Center 0** returns to nominal and clears the previous zoom anchor. A view offset saved by an earlier version can be cleared with Center 0.
- **Left-click:** tunes the selected frequency. With peak snapping on, a nearby peak is fitted between FFT bins. SDR#'s public VFO tuning accepts whole Hz; the measurement and CCC offset can retain fractional Hz.
- **Hover:** frequency, signed offset, interpolated peak level in dBFS, estimated carrier/background ratio, analysis bandwidth and time. Waterfall measurements refer to that stored row, not the current trace.
- **Right-click:** tune, **Use for AM CCC**, pin/unpin or copy the measurement.
- **Freeze:** holds the display while IQ reception continues. Unfreezing, changing span or panning starts fresh display history so different view coordinates are not mixed.
- **Display…:** Ice, Amber or Grayscale palette; separate waterfall signal levels and trace floor/range; peak snapping. These affect the display and selection, not the receiver's gain or filter.

White marks nominal, cyan marks the VFO, and amber marks the selected carrier. Ordinary frequency changes within ±1 kHz retain nominal. Tuning beyond that area follows the new channel using the selected grid.

## Waterfall visibility

The waterfall now has its own five ordered levels: **Black/noise floor**, **Weak**, **Mid**, **Strong**, and **White/upper limit**, all in dBFS. Weak, Mid and Strong map to 30%, 55% and 80% along the selected palette. This lets you brighten weak carriers while reserving distinct colors for stronger ones, instead of making every signal above a narrow range the same saturated color. The palette uses 1024 mapping entries.

Use **Auto-Scale**, now beside **Display…** on the main toolbar. It estimates the visible background and peak levels, then sets a starting curve with headroom above the strongest peak. It is a one-shot fit; it does not keep changing the colors as signals fade. **Display… → Auto-scale on channel change** defaults on and is saved. With it enabled, the first fresh analysis window and a change of nominal channel trigger a new fit. The plugin waits for a complete frame from that channel. Fine carrier tuning, CCC selection, zoom and pan do not trigger automatic fitting. Clear the option to retain manual levels across channels; the Auto-Scale button remains available. Move Weak/Mid to lower dBFS levels to brighten those signals, and keep White above the strongest carrier to avoid clipping. The ordered numeric controls prevent an inverted curve. **Reset waterfall** restores the default levels.

Changes preview live, including recoloring existing waterfall rows. **OK** keeps them; **Cancel** or closing the dialog restores the previous display settings. No IQ, frequency estimate, peak level, C/N value or CCC setting is changed by the color curve. It improves visual contrast, not the underlying FFT resolution.

**Trace floor/range are now independent.** Existing trace settings are preserved on upgrade. If you previously narrowed the range to 60 dB to brighten the waterfall, you can restore **Trace range = 120 dB** for strong-peak headroom and use the waterfall controls for brightness instead.

## AM CCC selection

Keep **DSB** selected; binaural can remain on. Include both the wanted and interfering carriers in SDR#'s listening filter. Right-click the interfering carrier and choose **Use for AM CCC**.

This sets the native AM CCC's **Carrier Offset** relative to the current VFO, switches its **Auto Tune off** to retain the selected target, and enables the canceller. It leaves the listening frequency, IF offset, cancellation bandwidth, sensitivity and Remove Carrier preference under the user's control. The action status reports the accepted offset. Select a wanted carrier with ordinary tuning and an interfering carrier with the CCC action.

The native offset is relative to the VFO: if you change the listening frequency afterwards, select the interfering carrier again to recalculate its CCC offset.

CCC access uses checked SDR# 1922 control bindings because the public VDK has no explicit CCC-target interface. If those controls are unavailable in another SDR# build, the action reports that limitation; ordinary tuning and inspection remain available. Measured cancellation on a controlled fixture does not guarantee the same depth on real stations.

## Resolution and measurements

Analysis reads a separate copy of complex IQ and uses native SDR# frequency translation, filtered decimation, a Blackman–Harris window and FFT. It leaves the incoming IQ untouched and does not narrow your listening bandwidth or change mode. Live IQ and Baseband File Player playback use the same analysis path.

Auto selects FFT size from the actual incoming rate and displayed span. Smaller spans collect longer windows. At a 96 kS/s input, the 200 Hz view uses approximately 0.366 Hz/bin over 2.73 seconds; the 10 Hz view uses approximately 0.092 Hz/bin over 10.92 seconds. Rates such as 912 kS/s produce slightly different figures, shown in the status. Bin spacing is not a promise that equally spaced carriers can be separated: window shape, fading, clock drift and signal strength matter.

Fractional-Hz readout is an estimate, not calibrated absolute frequency accuracy. Receiver/upconverter calibration and transmitter drift still apply. Peak readings are dBFS, not dBm. **C/N est.** is peak level above the median nearby spectral background, excluding the carrier's main lobe; it is not demodulated-audio SNR or a calibrated noise measurement. Modulation, nearby carriers, fading and the analysis bandwidth affect it. A narrow view with too little background reports it unavailable.

File playback labels use recording elapsed time. Live labels use analysis capture elapsed time. Waterfall rows represent overlapping observations; each contains the stated analysis window rather than an instantaneous reading. Source changes, detected file-position jumps, sample-rate changes or an input queue overrun restart analysis instead of splicing incompatible data into an FFT. During a restart, wait for a new complete window. Analysis load is worker processing time divided by the corresponding input duration; it is not total SDR# CPU usage.

## Preview scope

See `VALIDATION.json` for the tested binary and actual native results. This is a first testing preview. Physical receiver combinations, long unattended sessions, other SDR# versions and interaction with every third-party IQ processor remain to be tested. In particular, Live Rewind's delayed-IQ hook ordering and capture-time integration have not been verified in this preview.

Original IQ files and the user's SDR# installation are not modified by development or package creation. Using CCC changes the processed listening stream through SDR#'s own canceller; keep that distinction in mind when making processed recordings.

## Source and license

The source ZIP is for developers. Put its `CarrierView` and `Shared` folders beside `lib` in Airspy's VDK, follow the VDK runtime setup instructions and build with `dotnet build -c Release`. It requires the .NET 10 SDK. SDR#, VDK binaries, recordings, personal configuration and development probes are excluded.

Keep `LICENSE.txt` with redistribution. The Airspy VDK license and its Airspy ecosystem restriction apply.

## 0.1.4 validation

The Release build completed with zero warnings and zero errors. The installed release DLL was loaded in isolated native SDR# 1922. Checks verified the compact version line with Carrier View disabled and enabled, the full-panel version label, and legibility at 190 pixels wide in native light and dark themes. The IQ analyzer, carrier graph, native tuning/CCC adapter and waterfall scaling source files are byte-identical to 0.1.3; their earlier signal-processing tests were not repeated for this presentation-only release. Other display scaling settings and docking arrangements remain for user testing.
