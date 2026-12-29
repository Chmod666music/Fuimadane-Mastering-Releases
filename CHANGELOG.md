# Fuimadane Mastering changelog

## 0.6.0 Alpha
- Anchored preset dropdown, seven editable factory starting points, automatically discovered user presets, Browse and Save as; undoable rack reset.
- Master Assist Apply + save preset; retained estimated preview, intensity, Undo/Redo and A/B audition.
- Latency-aligned unmatched rack-bypass monitoring, excluded from offline renders.
- Optional adaptive post-rack loudness limiting (bounded drive and measured passes); preserve-dynamics mode remains default.
- Source-rate rack processing, band-limited sample-rate conversion, FLAC 16-bit with TPDF dither.
- Export options, optional report, remembered export settings/directories; report includes output rate/frames and limiter details.
- Standalone .fmsession files referencing source audio, playback position, loop, rack and export choices.
- Tests for factory presets, session round-trip, downsample anti-aliasing, resampling, adaptive loudness, report toggle and rack bypass.

## 0.5.0 Alpha
- Continuous latency-aligned K-weighted A/B tracking while the editor is open; attenuation readout.
- Stereo vectorscope, phase correlation and latched sample/true-peak warning in both editors.
- Smooth Mid and Side dual-mono audition; excluded from offline renders and host bypass.
- Shared fixed-gain export targets, including illustrative streaming, CD and club choices.
- Automatic non-overwriting UTF-8 mastering report sidecars; detailed single export report and batch result summaries.
- Add DSP, stereo scope, clip reset, target and report regression tests.

## 0.4.0 Alpha
- Live output M/S/I LUFS and maximum dBTP in both editors, worker-thread analysis with bounded lock-free transfer, manual reset.
- Local Undo/Redo for parameter gestures and full rack transactions (presets, assistant and topology); external recall clears history.
- Preserve the verified 0.3 standalone workflow, MP3 and drag-and-drop fixes.

## 0.3.0 Alpha - drag-and-drop hotfix
- Accept native local audio file lists and text/URI-list drag formats, including escaped filenames, localhost file URLs, comments, and duplicates.
- Add waveform drop feedback and explicit handling for multiple dropped tracks.
- Add path/URI regression tests and document Windows/macOS roadmap. No DSP changes.

## 0.3.0 Alpha - MP3 hotfix
- Fix valid MP3 imports rejected because the reported length exceeded decoded audio, and VBR imports silently truncated by underestimated length.
- Dedicated libmpg123 float decoding, exact end-of-stream length and waveform, with CBR/VBR regression fixtures without Xing/Info headers.
- Applies to Open audio, drag-and-drop, and batch mastering. No VST3 DSP or UI changes.

## 0.3.0 Alpha
- Portable rack presets shared between standalone and VST3.
- Offline LUFS-I and estimated dBTP source/master scanning and export results.
- Sequential batch mastering with a common rack snapshot and optional gain-only loudness matching, peak ceiling, cancellation and per-track results.
- New libebur128 dependency for standalone and file tests.

## 0.2.0 Alpha - text hotfix
- Fix incorrectly decoded punctuation in standalone buttons, file status and export messages.
- No DSP or file workflow changes.

## 0.2.0 Alpha
- Custom standalone file mastering (output only, no microphone input).
- Asynchronous WAV / FLAC / AIFF / MP3 import and waveform generation.
- Playback, pause, stop, full-track loop, waveform seeking and output settings.
- Assistant automatically starts playback of the imported track.
- Source-rate, stereo, latency-compensated WAV and FLAC export with snapshot settings, progress, cancellation and no overwrite.
- 16-bit TPDF dither / 24-bit PCM / 32-bit float export options.
- UI scaling below 100%, smaller initial window, compact standalone file deck.
- Versioned Elements4 backup helper with checksum validation.

## 0.1.0 development preview
- Based on oXygen 1.2.3; original licence and credit retained.
- Fuimadane branding, separate VST3 identity and initial standalone wrapper.
