# Carrier View for SDR# — 1.0.3

High-resolution carrier spectrum and waterfall, precise trace selection for native AM CCC, receiver calibration, MWLIST offset candidates/logging, persistent Carrier Tracker. The Studio interface offers side/horizontal compact waterfalls and a full Show/Hide window. The installed version is visible in both.

For compatible SDR# Beta 1922 / .NET 10 on Windows. The managed plugin is AnyCPU. This release is checked inside current x86, current x64 and March x64 SDR#; see VALIDATION.md for exact scope. Basic and targeted integration checks are not a full-suite or overnight RF certification. More receivers, very large watch sets and long x86 sessions still need field testing.

## Compact waterfall fix in 1.0.3

Corrects the compact panel row layout after Off-Air Alerts were removed. The waterfall now occupies the remaining dock space in both side and horizontal layouts, including narrow horizontal fallback. Existing settings, calibration, Carrier Tracker and MWLIST data are unchanged.

## Public update 1.0.2

- All eight waterfall palettes, Follow SDR# waterfall and the native custom-gradient editor.
- Carrier Tracker with persistent receiver-bound targets, schedules, peak history, audio-reference highlights, recording links, saved sorting and manual Up/Down ordering.
- Receiver calibration, MWLIST offset labels/list/filtering/logging, resolution choices, and resizable clickable side/horizontal docked waterfalls.
- Off-Air Alerts are omitted from this public release: no tab, banners or background Off-Air monitoring. Previously saved Off-Air targets and archives are retained separately and never become DX peak watches. The earlier 1.0.1 experimental package remains available for private testing.

## Install / upgrade

1. Close the SDR# instance when listening/recording is finished.
2. **Updating:** replace the existing `SDRSharp.CarrierView.dll` wherever it is already installed under Plugins. Keep one copy. Do not extract a new copy beside an older nested copy.
3. **New installation:** extract the install ZIP into the SDR# folder, preserving `Plugins/SDRSharp.CarrierView/SDRSharp.CarrierView.dll`.
4. Keep backups outside SDR#'s root and plugin scan tree. Start SDR# and open **Navigation : Carrier View**.

Existing settings keys, receiver calibration profiles and tracker storage paths are retained. Replacing the DLL in the same SDR# installation does not require recreating profiles, watches or MWLIST account settings. Moving to a different SDR# folder is a different installation identity. Keep the existing Windows user-data folders and SDRSharp.config when upgrading.

The install ZIP contains the plugin and documentation; the separate source ZIP is for development. Neither contains SDR#, personal profiles, reception logs or recordings. No user SDR# installation was changed while creating this release.

## Waterfall colors

Open **Display… → Color scheme**. **Follow SDR# waterfall** follows the current gradient in SDR#'s own display options, including its color-stop positions; changing that gradient updates Carrier View too. It follows colors only: Carrier View keeps its independent weak/mid/strong signal-level controls.

Choose **Customize…** to open SDR#'s native Gradient Editor. Add/delete/reorder colors there and accept to use the Custom palette. One custom palette is retained between sessions. Editing a built-in palette creates a custom version; the built-ins are retained. Cancel in the Gradient Editor leaves the choice unchanged. Cancel in Carrier View's Display window restores the previous palette, custom stops and display levels. Full and compact waterfalls use the same settings; color changes do not retune, recalibrate or alter IQ.

## Arrange tracked carriers

Select a Carrier Tracker entry and use **↑ Up / ↓ Down**, or choose **Sort ▾** for frequency low-to-high/high-to-low or label A–Z/Z–A. Sorting rearranges the list once; you can move entries manually afterward. The saved order survives edits, updates in the same SDR# folder and normal restarts. Reordering does not restart the monitoring session. Existing inactive Off-Air definitions remain on disk, separate from this list.

## Partial station data in 0.5.6

An incomplete provider entry no longer blocks every station on the channel. Numeric and string station/site IDs are accepted when they represent positive whole identifiers. Entries missing required identifiers or station details remain visible with a **Cannot log** reason and are excluded from log choices. Complete entries remain selectable.

A missing offset-link ID (`mwid`) does not prevent logging when the separate station and transmitter-site IDs and required details are valid. Such a row does not borrow a published offset from another station. No identifier is guessed or invented. Partial-data warnings explain which entries remain available. Refresh offsets requests fresh API data as before.

## MWLIST-only search in 0.5.5

The optional RDS search control and unused RDS metadata fields have been removed. Carrier View has four station filters, matching its MWLIST scope. Logging, state/province display, calibration and tracker behavior are retained.

## Logging and station search in 0.5.4

The main station list now includes **State/Prov**, using the provider's `reg` field when available. Log station choices include the city/site, state/province and country alongside the station name.

The logging dialog adds local search boxes for **Callsign / station name**, **City / transmitter site**, **State / province** and **Country**. Filters combine; city/name matching ignores case and accents. Country search accepts the provider code or country name. **Clear filters** restores the available station choices. Match counts show how much of the current channel's station list remains. Search does not make network requests. A selected station is preserved by its station/site key while it remains in the filtered results. No matches disables submission; a pending filter is applied before Submit so a hidden stale choice cannot be posted. Small windows scroll to keep all fields and buttons reachable.

Carrier View uses MWLIST. Its search fields are callsign/station name, city/transmitter site, state/province and country. FM, NWR and RDS integration belong in the station-list/logging plugin.

When a log POST receives an HTTP-success response but independent readback is unavailable or cannot verify every reception field, the message is **“Log submitted. Please check MWLIST to confirm receipt.”** This also covers empty or non-JSON acknowledgements. Hover the status for the readback reason. A verified matching readback still reports confirmed; rejected requests and uncertain network failures retain separate failure/unknown messages. Unverified submissions remain locked against accidental duplicate posts. No automatic submission retry is added.

Optional measured-frequency, carrier-offset and receiver-correction remarks remain available. The automatic “A carrier match does not prove identification” sentence is no longer appended to the submitted log. UI/reference identification guidance remains in the plugin.

## API-only access and log POST correction in 0.5.3

All automated MWLIST/FMLIST access is confined to `https://api.fmlist.org/fmwlapi/`. The client rejects requests outside that HTTPS host, port and API path. Redirect following and browser cookies are disabled. It does not fetch or scrape the regular MWLIST/FMLIST websites. Use the regular websites only yourself in a browser.

Log submissions now follow the provider's Postman example: POST `log.php?band=MW&action=add&logid=-1` with one multipart text field named `json`, containing the complete reception JSON. The `token` header carries the access token returned by sign-in, alongside the existing application-access header. A missing/blank token is rejected locally before a submission is sent.

The prior raw `application/json` request did not populate the provider's expected POST form field, consistent with the reported “nothing was POSTed!” error. That provider reason is now recognized in safe diagnostics. No automatic retry of a log submission is added; if a receipt is unconfirmed, check your log manually before submitting again to avoid duplicates.

The multipart submission format has been confirmed with a reception appearing in MWLIST. Automatic readback confirmation is separate. Version 0.5.4 was validated with an in-process HTTP handler; its tests submitted no real provider log and accessed no regular website. Existing saved drafts remain available.

## Region and callsign labels in 0.5.3

Mexico now follows the Central America / Caribbean listening-area filter. The former North America filter is labeled US / Canada. Canadian and Mexican plot references use available callsigns, with full station details still in hover/list views. Saved region bit selections, calibration profiles and tracker settings retain their existing keys. These are DX listening-area groupings, not a redefinition of geographic continents.

## Docked waterfall in 0.5.2

The compact waterfall now fills the available vertical dock space in both side-panel and horizontal-strip layouts. Increase or reduce the dock height and the plot follows it; the header and controls retain their size. Resizing redraws existing history without clearing the collected rows or changing FFT resolution or timing. The existing bounded history capacity remains the same.

Hover over a trace in the compact waterfall to see its frequency, offset from nominal, peak level in dBFS and estimated carrier-to-noise ratio. The reading comes from the hovered history row; an empty/unmeasured area has no invented measurement. Published-reference details remain in the tooltip when present. Move the pointer away to clear the reading. Clicking, right-click measurement/CCC actions and Show Full remain available.

This is a display update. Calibration persistence, Carrier Tracker, MWLIST account handling and all DSP are retained. It does not resolve the separately reported MWLIST log-submission HTTP 401. Current `VALIDATION.md`/`VALIDATION.json` describe the resize/hover checks; older validation paragraphs below document their original release tests.

## Install

1. Close SDR# and extract the **install ZIP** into the folder containing SDRSharp.exe.
2. Keep one DLL at `Plugins/SDRSharp.CarrierView/SDRSharp.CarrierView.dll`. Store backups outside SDR# and its Plugins folders.
3. Open **Menu → Plugins → Navigation : Carrier View**. Use **Show Carrier View** and the **Analysis** power button.

The compact waterfall supports the same left-click tuning, peak snapping, right-click measurement and **Use for AM CCC** actions as the full graph. It continues updating while the larger window is hidden. Clear **Use compact Show/Hide panel** to dock the full UI instead. Hiding the window leaves enabled analysis running.

## Carrier Tracker: persistent named offset histories

Version 0.5.0 adds a **Carrier Tracker** tab to the full Studio window. Right-click a measured trace and choose **Track this carrier…**, or use **Add by frequency…** in that tab. Enter a label and save. For example, **779.994000 kHz** is −6 Hz from nominal **780 kHz**. Labels are yours; they do not identify a station automatically and do not require MWLIST.

Each checked watch remains armed until you uncheck it or choose **Stop / resume**. Watches resume after SDR# restarts when the appropriate receiver is playing compatible complex IQ. They do not start a receiver, retune the hardware or change sources automatically. Track several offsets on one nominal channel, or offsets on different channels within the captured bandwidth. There is no fixed watch-count limit; CPU, memory and disk performance still set practical limits.

**Plot Analysis power, Freeze, zoom and hiding the window do not stop armed Tracker watches.** Stop them individually in the Tracker tab. Targets outside the guarded captured passband remain armed without invented observations. The analysis currently reserves a 1.3 kHz margin inside ±43% of the input sample rate; capture a wider band or recenter to cover edge targets. Different-receiver, stopped, collecting, unresolved, ambiguous, stale and input/storage gap states are shown explicitly. It records nothing while SDR# is closed.

Select a receiver calibration profile before creating receiver-specific watches. If SDR# does not expose a dependable device identity, the editor offers **Any receiver in this SDR# installation**; use that consciously when switching hardware. Definitions belong to this SDR# installation. Multiple running slices/copies from that same installation share one measurement owner, preventing duplicate collectors; this first version does not run simultaneous independent receiver collectors in one installation.

The list shows latest carrier **dBFS**, estimated **carrier C/N**, best level and reception UTC, reference and status. Double-click a row or choose **Detailed history…**. It defaults to **Top 25 signal levels / All dates**: the strongest resolved readings from the complete saved history, highest dBFS first. The search is not restricted to the newest 10,000 rows. Repeated observations at the same known UTC are not listed twice. Several readings can still describe one fading peak; these are ranked readings, not 25 separate reception events. The chart shows these readings as points rather than implying continuous coverage between them.

Uncheck **All dates** to choose a UTC range and press **Load history**. **All measurements** offers the newest 10,000 rows in that range. **Export range CSV…** exports every stored row in the selected range, regardless of the display mode or row limit. With All dates checked, it exports the full history. Labels, receiver, units, quality and audio-review notes are included. **Go to best level** selects a ten-minute interval around the retained peak. History starts when you arm the watch; it does not scan a whole IQ file automatically. Playback may retain repeated observations when you revisit an interval.

### Tracking hours and storage

In **Edit / label…**, enable **Only track during selected hours**, choose UTC or a receiving time zone, and check any of the 24 hours. Each checkbox covers its complete hour: 23 is 23:00–23:59. Overnight schedules can select hours on either side of midnight. Local zones use the reception date's DST rules. Live tracking uses the live clock; IQ playback uses the recording's reception timestamp and sample position, not the time you are listening. A scheduled watch with an unknown recording timestamp waits rather than guessing. Existing watches default to all hours. Scheduled watches remain armed outside their selected hours and resume automatically with compatible active IQ; the plugin does not start the radio.

Measurements outside the chosen hours are not saved. Analysis windows crossing an excluded boundary are omitted. At a normal **one reading/second**, each packed record is **120 bytes**: approximately **10.4 MB per 24 hours per offset**, **5.2 MB per 12 hours**, or **311 MB over 30 full days**, plus metadata/review files. Actual cadence varies with analysis rate and gaps. These figures describe carrier measurements, not IQ storage. Disk use scales with tracked offsets and active hours.

**Delete offset…** removes the selected watch from the main tab and stops its logging. The confirmation offers **Also delete its saved measurements and audio-review notes**; leave it unchecked to retain those files on disk. IQ recordings and shared recording/session metadata are retained. Retained deleted-watch history has no restore browser in this version; export it before removal if you want a convenient portable copy. Active history windows for that watch close before deletion. A stale edit or queued measurement cannot recreate the removed watch.

### Mark confirmed audio, then recognize a similar level

After listening to a matching recording yourself, select a resolved history row and choose **Mark audio heard…**. Save notes and optionally use its dBFS or C/N as that watch's highlight reference. Later measurements in a matching receiver/sample-rate/calibration context show **Previously audible level reached** and a marker on the carrier plots. This is a review aid, **not automatic proof of current audio or station identity**. Fading, co-channel interference, RF gain, antenna and noise changes can alter audibility even at the same level. Keep those settings comparable; front-end gain is not automatically included in the reference context. Select the original receiver profile when reviewing its IQ.

**Toggle highlight** switches that indication independently of tracking. **Clear audio reference** in the watch editor removes the comparison without deleting reviews or measurements. **No usable audio**, **Uncertain** and **Remove review** update your assessment; removing/changing the review that established a reference clears that reference. Labels remain editable. Once history exists, add a new watch to change target or receiver, so earlier measurements remain tied to the correct carrier.

### Review matching IQ

Playback measurements retain their source IQ filename and sample position. Live measurements can be matched against recording indexes observed from this instance's **IQ Scheduler** or saved **Live Rewind** recording; links are saved with history. **Review recording** rechecks file existence/time/passband, opens a unique match, tunes the target and positions about five seconds before the analysis window's midpoint. Select **Baseband File Player** in SDR# first; the Tracker does not switch away from an active live source automatically. Press Play after positioning.

Signal history does not save IQ. Unretained/overwritten buffers cannot be reviewed; missing and multiple matches are reported. This first version does not crawl old recording folders or remote receiver installations for matches. A capture that finished before the tracker observed its recording index may have no live link. Existing playback files are linked directly. Live Rewind's current upstream-consumer API is used, when available, to analyze original live IQ rather than the rewound listening stream. Older incompatible Live Rewind builds report that they need updating.

### Measurement and storage details

The tracker has independent RawIQ analysis, grouped by nominal channel so nearby watched offsets share one native translator/decimator/32K Blackman–Harris FFT. Its resolution is independent of the plot's resolution/zoom. Rows expose actual bin spacing, window duration and noise bandwidth. Typical windows span roughly 3–7 seconds, with overlapping updates near once per second; rates at the high end can use shorter windows. Native decimator steady-state gain is measured and normalized at configuration time. Frequency/readout remains an estimate: close or unresolved carriers, fading and frequency drift matter. **Carrier C/N is not demodulated-audio SNR or an audibility guarantee.**

Definitions, reviews, recording indexes and summaries use atomic JSON files. Measurements are append-only packed history records, committed continuously with periodic durable flushes, not just on exit. An incomplete final record from an interrupted write is ignored and trimmed before append. The interface displays the exact history folder under `%LOCALAPPDATA%/DXCentral/CarrierTracker/<installation identity>`. Retain that folder to preserve your data. CSV is the portable export; binary history has a versioned format. Stop/resume preserves previous history. There is no automatic retention cleanup in this release, so monitor disk use. A storage failure pauses capture with a visible error; fix the storage problem and restart SDR#.

The source is arranged for later reuse by Station Hub; the Station Hub tracker interface and shared cross-plugin service are not shipped in this package. Search/bulk management, threshold episodes and background folder indexing remain follow-up work.

## Resolution: faster updates or finer carrier detail

The full interface's **Resolution** dropdown offers **Auto**, **1K, 2K, 4K, 8K, 16K, 32K, 64K, 128K, 256K, 512K and 1M** FFT choices. The horizontal dock has the same selector. Preferences survive a normal SDR# restart.

**Auto · follow zoom** remains the default and preserves the established zoom-dependent analysis. Manual choices select the actual transform length. Larger choices integrate more real IQ samples, distinguish closer stable carriers and scroll more slowly. This is not pixel interpolation or zero padding. The readout shows actual **Hz/bin**, analysis-window seconds and target new-row interval. While the first window fills, the status shows collected versus required seconds.

For a controlled 8.192 kS/s analysis stream, 16K gives 0.5 Hz/bin over 2 seconds, 64K gives 0.125 Hz/bin over 8 seconds, and 1M gives 0.0078125 Hz/bin over 128 seconds. Your analysis rate follows the receiver/input rate after channel decimation, so its actual numbers will differ. The finest choices can require several minutes before their first trace. In manual mode, the target hop is at least a quarter of the analysis window, with a minimum target of 0.25 seconds and the input block's duration. Actual wall-clock updates can be slower under load.

Try 64K or 128K before the largest settings and compare the same reception. Bin spacing is not a promise of separating carriers that close: the window shape, fading, oscillator drift and relative signal strengths matter. Longer windows can blur moving or intermittent carriers. Very fine choices also require more analysis memory and processing; use a lower setting if analysis cannot keep up.

Changing resolution starts a fresh analysis epoch and clears old selections/frozen history. With a manual choice, changing zoom or panning reuses the running full-channel analysis rather than collecting the long window again. Auto retains its previous zoom-dependent rebuild behavior. The existing auto-scale preference now applies on channel **or resolution** changes; disable it in Display to keep your own levels.

The source must provide a continuous stretch long enough to fill that window. Seeking, looping, changing channel/source/center or recalibrating restarts collection. A short repeating IQ file cannot fill a window longer than its uninterrupted playback span; select a smaller FFT in that case.

All visible FFT bins are retained even in a wide, fine-resolution view. Waterfall history power buffers are bounded to **8 MiB in the full graph and 2 MiB in the compact graph**, so wide views at extreme detail keep fewer historical rows. Zoom in to retain more rows at that resolution. These are history-buffer budgets, not the plugin's total memory use.

## Compact dock layouts

Leave **Use compact Show/Hide panel** checked, then choose **Compact dock → Side panel / Horizontal strip** in the full interface. The compact panel's **⋯** menu offers the same choices.

- **Side panel:** the established small clickable waterfall with a Show button above it.
- **Horizontal strip:** a clickable waterfall with analysis power, Current channel, span, resolution, Auto-Scale, Center 0, Freeze and Show Full. Version, nominal channel and analysis timing appear in the header. Controls wrap when needed. In a narrow dock (preview width below 650 pixels), it falls back to the side layout while remembering the horizontal preference.

Drag the SDR# panel to a supported above/below or side docking position and stack it where you prefer. The plugin does not force a docking position. **Show Full** opens all controls; hiding or closing that floating window leaves analysis active. The compact and full selectors share settings. The compact view remains waterfall-only; the larger window provides the spectrum, station list, calibration and account controls.

## Calibration that survives updates

Calibration profiles and the remembered selection are also saved immediately in a version-independent file under `%LOCALAPPDATA%/DXCentral/CarrierView/<installation identity>/calibration.json`, with a previous-file `.bak` backup. Existing valid profiles migrate from SDR#'s configuration automatically. Updating the DLL in the same SDR# installation does not change this storage identity. A damaged primary file can fall back to the backup; explicit calibration resets are retained too.

A source can initialize before its device serial is available. Carrier View now preserves the saved selection while that identity is unresolved, and still rejects a known different receiver/profile. Calibration remains receiver-specific; a different SDR# installation has a different settings scope. A profile already erased from every saved copy cannot be reconstructed automatically and needs recalibration. Install packages contain no SDRSharp.config or personal calibration data.

## Connect MWLIST

Open the **MWLIST account** tab, enable MWLIST and choose **Sign in…**. Enter your MWLIST email and password. Carrier View supplies its application access internally; there is no application-key field to configure. The OMID is obtained from your account's receiving-location list; it is not your login password.

The install ZIP includes application access inside the plugin. Personal passwords, account tokens and configured account profiles are never included. The application key is not displayed in the interface or stored in your account profile. A packaged client key is not an extraction-resistant secret.

**Remember sign-in on this Windows account** protects the verified token, account locations and email with Windows per-user encryption, scoped to this plugin installation. Passwords are never saved. Saved sign-in expires after seven days; sign in again when requested. **Disconnect** removes the active/saved token. **Forget saved access** also removes remembered email. Without Remember, closing SDR# requires a fresh sign-in.

Select your default receiving location in the account tab. The logging dialog offers the locations returned by your account. Choosing another location there keeps it selected during this session; restarting restores your saved default. Distance and initial bearing use the selected receiving location and the station site's supplied coordinates. Missing coordinates remain unavailable.

## Offsets and station candidates

Choose the carrier, station-list or combined view. The list includes stations both with and without a published offset on the nominal channel. It shows exact frequency, signed offset, observation date/range, measured-trace match and distance/bearing. Hover a row for the supplied range, schedule, stability and remarks.

Published offsets have **static reference labels and marks**, whether a carrier is detected there or not. US, Canadian and Mexican references show call letters when present in the provider station name, including shorter Canadian calls and Newfoundland VO calls. Other references show the country name. Country text is the fallback when a usable callsign is not supplied; callsigns are not invented. Hover a label or its frequency mark for the full station/site, exact frequency, country and published offset details. Labels use the supplied frequency, rather than following a fitted peak, and do not carry a “Possible” prefix. Nearby or shared offsets stack vertically through the available plot height. When names cannot all fit, a “more” indicator suggests zooming, narrowing the region filter or opening the full list; reference marks remain. The live Trace match column and row highlighting still report observed/tuned candidates. A station without a known offset remains in the list and logging choices, without an invented plot position.

**Regions** on the main toolbar is a multi-select menu: US / Canada, Central America / Caribbean, South America, Africa / Middle East, Europe, Asia and Oceania. Check several without reopening the menu, then choose **Done** or click outside. **All regions** restores everything; **Clear selection** selects none. Selection is saved on normal exit and applies to labels, list rows and logging choices in Plot, Offsets list and Plot + list views. It filters station references, not the received spectrum itself.

Grouping uses the provider's country/territory symbols, with coordinate handling for some territories and a practical Russian transmitter division at 60°E. Russia without a supplied longitude, and unrecognized symbols, remain unclassified and are included under All regions. Country-symbol reference: [ITU geographical areas](https://www.itu.int/gladapp/GeographicalArea/List).

List updates preserve the current top row, selection and focus while signal states change. A provider-data refresh restores the same top/selected station if it remains present. The final **Distance / bearing** column fills spare width; the old blank strip was unused native list space, not another field.

**0.3.5 reduces offset-list flicker:** ordinary plot refreshes keep the existing rows and repaint only changed match states. They no longer run the full-list redraw cycle when nothing changed. Native list double buffering smooths changed-row painting and scrolling. Provider-data or region changes still rebuild the list when necessary.

Published exact frequencies are absolute kHz in the provider data. For example, 539.860 kHz corresponds to −140 Hz from 540 kHz. Observation dates and range strings are displayed as supplied. A published range does not silently widen your matching tolerance. Offset age, transmitter drift and your receiver's calibration matter: **an offset match is a clue, not a station identification**. Current published data may post-date an old IQ recording.

Only the current channel and authenticated receiving location are requested. Reads run on a separate worker and are cached for 15 minutes (up to 64 channel/location combinations). Use **Refresh offsets** to request fresh data. Network access does not run on IQ/audio callbacks; enabling MWLIST does not retune SDR#, change bandwidth or select a listening mode.

## Log a reception

Right-click a measured trace or choose a station in the list and open **Log to MWLIST**. Review the station/site, receiving location, distance/bearing, reception UTC, program details and remarks. You can choose any listed station on that channel, including one without a known offset. An optional remark records the measured offset and the receiver correction used for that measurement; this does not update the published offset database.

For supported IQ filenames explicitly marked UTC, reception time comes from the recording plus the selected analysis window. Unknown or legacy local-time timestamps require you to enter/confirm reception UTC. PC processing time is not substituted. Live Rewind capture-time integration remains unverified. This release creates a point log at the entered reception UTC, with minute precision in the provider's log fields.

**Only Submit to MWLIST sends a reception log.** Keep draft stores the draft in memory. A submitted log is marked confirmed only when a returned log ID can be read back with matching station, transmitter site, receiving location, frequency and UTC fields. If the reply/readback cannot be confirmed, the draft is locked against resubmission: check MWLIST before sending the reception again. Requests are never automatically reposted.

**First real submission remains a field test.** Real account sign-in and live station/offset reads have been verified. The provider's actual reception-log receipt/readback response has not: submission, mismatch and unknown-result behavior were tested with simulated responses inside native SDR#. No real reception log was posted during development. The exported log CSV contains no log ID for a read-only receipt check.

**Troubleshooting HTTP 401/403:** sign in again in the MWLIST account tab, then use Refresh offsets to check a fresh read. If that works but submission fails, report that distinction to MWLIST along with the UTC time and the displayed error. Version 0.3.5 identifies which API operation failed and shows recognized provider authentication reasons, without exposing tokens or application keys. It does not change the logging request or claim to fix a provider-side authorization problem. Application access is built in; there is no key field for users to edit. A website login-page 404 is a separate result from the API's 401 and should be reported separately.

## Verification

The Release build completed with zero warnings/errors. Carrier Tracker 0.5.1 passed native controlled IQ, tracking-hour/ranking/deletion/calibration, history/UI and actual playback checks in isolated current and March x64 SDR# hosts, plus actual-restart persistence. See `VALIDATION.md` and `VALIDATION.json` for exact scope, measurements and limits. No overnight physical-receiver run has been completed.

Carrier Tracker adds deletion, selected tracking hours and a strongest-25 history view. Calibration now has independent immediate persistence and backup recovery. Existing plotting, resolution, tuning, native CCC targeting and MWLIST client workflows remain available. No real provider log was posted for this release; the live MWLIST submission HTTP 401 remains unresolved.

Your running SDR# installations and original recordings are not changed by packaging. No personal credentials, private response files, recordings or SDR# binaries are included. The provider application key is built into the install DLL. DPAPI calls use normal GC transitions because Windows credential protection can block; they never run on DSP processing threads.

## Carrier browsing

- **Nominal (kHz):** the fixed channel reference; offsets are measured from this frequency. **Current channel** rounds the tuned frequency to the selected 9 or 10 kHz grid. You can enter another reference manually.
- **Full span:** 2 kHz (±1 kHz), 1 kHz, 500, 200, 100, 50, 20 or 10 Hz across. Wheel zoom and the full-window span selector keep the current view center fixed, rather than following the pointer. Clicking a carrier makes it the next zoom center; hovering does not. Drag horizontally in the full graph to pan above/below nominal; zoom then retains that deliberately panned center. **Center 0** returns to nominal and clears the previous zoom anchor. The compact strip's span selector can center on the selected carrier. A view offset saved by an earlier version can be cleared with Center 0.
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

## Receiver calibration

1. Select a clear carrier whose actual frequency you trust. A station you expect to be exactly on nominal is a suitable reference only when that assumption is accurate.
2. Right-click the carrier in the **spectrum trace or waterfall**, including the compact panel, and choose **Calibrate this carrier…**.
3. Select the receiver's saved profile, or name a new one. **Known carrier (kHz)** defaults to the nominal channel, meaning zero offset. Change it if your reference has a known nonzero offset.
4. Choose **Calibrate carrier**. Carrier View restarts its analysis and places that reference at the known frequency. For example, a measured +0.098 Hz reference expected at zero produces a −0.098 Hz correction.

The correction applies across all Carrier View channels for that receiver and is saved immediately. **Calibration…** on the main window lets you choose a profile with **Use profile**, or clear only that receiver's correction with **Reset correction**. Other receivers keep their own settings. Corrections remain until you recalibrate/reset them; there is no automatic relearning from unrelated stations. The active receiver and correction appear in the status line.

Version 0.3.4 fixes the disabled **Calibrate carrier** button for waterfall selections. A valid selected waterfall row can now supply the reference; measurements from an earlier channel/source/calibration session remain rejected.

Supported Airspy serial bindings can select a previously calibrated receiver automatically. An unrecognized serial does not inherit another receiver's calibration. Other inputs, including SpyServer connections, can use named profiles manually. IQ files often lack receiver identity: select the receiver that made the recording. The chosen profile remains selected across recordings and restarts until changed. The plugin does not infer a receiver from the file's frequency or date. Profiles are local to this SDR# installation's settings.

This is a **constant Hz correction within Carrier View**, including spectrum/waterfall positions, measurements, MWLIST matching and logging remarks. It does not alter SDR#'s main frequency readout, hardware calibration, sample clock or IQ file. Click-to-tune and AM CCC translate corrected measurements back to the original signal coordinates, so the same physical carrier stays targeted. The public VFO still tunes in whole Hz; fractional CCC offsets are retained. Calibration does not make an uncertain carrier measurement exact: receiver clock error may vary with frequency and temperature, and a drifting reference transmitter becomes a calibration error. Use a narrow span/longer analysis window when checking very small offsets.

## AM CCC selection

Keep **DSB** selected; binaural can remain on. Include both the wanted and interfering carriers in SDR#'s listening filter. Right-click the interfering carrier and choose **Use for AM CCC**.

This sets the native AM CCC's **Carrier Offset** relative to the current VFO, switches its **Auto Tune off** to retain the selected target, and enables the canceller. It leaves the listening frequency, IF offset, cancellation bandwidth, sensitivity and Remove Carrier preference under the user's control. The action status reports the accepted offset. Select a wanted carrier with ordinary tuning and an interfering carrier with the CCC action.

The native offset is relative to the VFO: if you change the listening frequency afterwards, select the interfering carrier again to recalculate its CCC offset.

CCC access uses checked SDR# 1922 control bindings because the public VDK has no explicit CCC-target interface. If those controls are unavailable in another SDR# build, the action reports that limitation; ordinary tuning and inspection remain available. Measured cancellation on a controlled fixture does not guarantee the same depth on real stations.

## Resolution and measurements

Analysis reads a separate copy of complex IQ and uses native SDR# frequency translation, filtered decimation, a Blackman–Harris window and FFT. It leaves the incoming IQ untouched and does not narrow your listening bandwidth or change mode. Live IQ and Baseband File Player playback use the same analysis path.

Auto selects FFT size from the actual incoming rate and displayed span. Smaller spans collect longer windows. At a 96 kS/s input, the 200 Hz view uses approximately 0.366 Hz/bin over 2.73 seconds; the 10 Hz view uses approximately 0.092 Hz/bin over 10.92 seconds. Rates such as 912 kS/s produce slightly different figures, shown in the status. Bin spacing is not a promise that equally spaced carriers can be separated: window shape, fading, clock drift and signal strength matter.

Fractional-Hz readout remains an estimate; applying a receiver reference correction is not a guarantee of absolute frequency accuracy. Receiver/upconverter calibration and transmitter drift still apply. Peak readings are dBFS, not dBm. **C/N est.** is peak level above the median nearby spectral background, excluding the carrier's main lobe; it is not demodulated-audio SNR or a calibrated noise measurement. Modulation, nearby carriers, fading and the analysis bandwidth affect it. A narrow view with too little background reports it unavailable.

File playback labels use recording elapsed time. Live labels use analysis capture elapsed time. Waterfall rows represent overlapping observations; each contains the stated analysis window rather than an instantaneous reading. Source changes, detected file-position jumps, sample-rate changes or an input queue overrun restart analysis instead of splicing incompatible data into an FFT. During a restart, wait for a new complete window. Analysis load is worker processing time divided by the corresponding input duration; it is not total SDR# CPU usage.

## Validation scope

See `VALIDATION.json` for the tested binary and actual native results. This public release omits Off-Air Alerts; native checks cover the public UI, peak tracking, retention of inactive Off-Air definitions, restart persistence and mocked MWLIST logging. Physical receiver combinations, long unattended sessions, other SDR# versions and interaction with every third-party IQ processor remain to be tested. In particular, Live Rewind's delayed-IQ hook ordering and capture-time integration have not been verified in this release.

Original IQ files and the user's SDR# installation are not modified by development or package creation. Using CCC changes the processed listening stream through SDR#'s own canceller; keep that distinction in mind when making processed recordings.

## Source and license

The source ZIP is for developers. Put its `CarrierView`, `Shared` and `IQReview` folders beside `lib` in Airspy's VDK, follow the VDK runtime setup instructions and build with `dotnet build -c Release`. Only the linked playback/time helper files are included under IQReview. It requires the .NET 10 SDK. SDR#, VDK binaries, recordings, personal configuration, personal API credentials, the application-key build input and development probes are excluded from the source ZIP.

To build from source, place the provider application key in `CarrierView/tools/private/mwlist.application`, or set `MWListApplicationAccessFile` to an equivalent private build-input file. The build embeds that input in the DLL; ordinary users only enter their email/password. The input is excluded from the source archive and ignored by Git. Earlier remembered account profiles remain compatible; obsolete per-user application-key fields are ignored.

Keep `LICENSE.txt` with redistribution. The Airspy VDK license and its Airspy ecosystem restriction apply.

