# Implementation Log

## 2026-11-19

### Clipboard panel: no scroll animation, row views reused

- The user reported the panel still stuttering. Searching is not the cost: 300 entries hold 28,000 characters in total, and filtering plus `reloadData` took about 6 ms over a whole 15 s session.
- `sample` of the installed input method during live use (76 arrows, some typing): main thread 94% idle, about 730 ms busy. `ClipboardPanel.handle` took 73 ms in total; Core Animation commits and row text drawing about 390 ms; scroll-animation callbacks about 62 ms. `NSTableView.scrollRowToVisible` animates, and the `NSAnimation` threads were active for about 870 ms. The log line for that session: work per arrow p50 11.1 / p90 20.7 ms, key to last commit max 245 ms, longest turn 136 ms.
- The list now scrolls with `NSClipView.scroll(to:)` (`reveal(row:)`), without animation, and `ClipboardRowView` is reused through `makeView(withIdentifier:)` instead of created for every row that scrolls into view.
- Seen in the same sample, not changed: Caps Lock switching waits about 23 ms in `commitComposition` on an XPC reply from this same process, and `IMEInputController.menu()` spends about 12 ms in `AIAssistSettings.activeProvider` (FoundationModels).
- Not verified: that the stutter the user sees is gone. The cause is inferred from the sample; the next live check should compare the `clipboard panel:` log line.
- Version 0.2.1.

## 2026-11-14

### Forced commits insert the typed letters; marked text set without IMK's stored client

- The user reported two bugs: Return on English text with no English candidate sometimes inserted the letters spaced out ("t e s t"), in chat apps, browsers, and editors; and now and then typing in a field did nothing until they switched to another app and back.
- Return through `handle` was correct in every client tried, in both modes: an `NSTextView` test client, a Chrome textarea and contenteditable box (throwaway Chrome profile), and VS Code (throwaway profile). librime commits the raw input on Return. "t e s t" is librime's own preedit for non-pinyin input ("a s d f", "go o d"); since 2026-09-27 the marked text shows the raw input instead, but pinyin-shaped words keep it ("wo men", "dan ce", "ma ke").
- Reproduced: when the client ends the composition itself, IMK calls `commitComposition`, which inserted `compositionText`, the preedit. Typing `women` and then switching input source inserted "wo men". The same happens when focus moves or an app takes Return before the input method. `commitComposition` now commits what Return would (`IMEInputController.forcedCommitText`: the engine's Return commit, else the raw input). After the fix: `women`, `dance`, `shujuku` and English-mode `test` each commit as typed.
- Typing stopping (not reproduced): traced live, several client styles (one that drops and retakes focus on commit, one that replaces its text view, and a test client after the input method was relaunched) deliver `deactivateServer` inside our `insertText`. The controller then still called `updateComposition()`, which makes IMK call `composedString(_:)` with its stored client. That is where SmartIMEHost crashed twice on 2026-10-05 (freed `sender`). After the process was killed to simulate a crash, a Chrome window never got the input method back (keys went in raw) until it was activated again.
- Marked text is now set with `setMarkedText` on the client passed to `handle` (as Squirrel does), the caret rectangle is read from it, and the `composedString`/`originalString` overrides are gone, so IMK's stored client is no longer messaged while typing.
- Tests: `ForcedCommitTests` (3 cases); 360 `swift test` cases pass. Live, with the installed build: the forced-commit and Return cases above in the test client, Chrome, and VS Code; the two session-ending clients commit correctly and the process did not restart; `SmartIMEDriver` 11/14, with the Shift toggle checks failing the same way on the unchanged code (a synthetic Shift tap does not switch modes here).
- Not verified: that the freeze is gone, since it was never reproduced; crash reports from the machine where it happens would confirm the cause. A test client launched right after the input source was switched away and back sometimes got no input method at all (raw letters); this also happens with the unchanged code and was not investigated further. Candidate order in `SmartIMEDriver` drifted from this session's picks (`huiyi` + 6 gives 灰衣).

## 2026-10-29

### Screen recording sound: system audio and microphone

- The user records meetings with headphones and needs both the other side and their own voice. Two settings in Settings › Screenshot, both off by default: Record system audio (`ScreenRecordingSystemAudio`) and Record microphone (`ScreenRecordingMicrophone`, macOS 15+).
- New `ScreenRecordingAudio.swift`: microphone access, AAC writer settings, sample-buffer copies in and out, `ScreenRecordingAudioConverter` (any PCM to 48 kHz float, mono into both channels, new converter when the device changes) and `ScreenRecordingAudioMixer` (one timeline from the first video frame, 50 ms join tolerance, silence for gaps, sum and clip, at most 0.25 s wait for the slower source).
- `ScreenRecorder` adds the `.audio` and `.microphone` stream outputs on its queue and one AAC track; the rest of the mix is written before the file is finished. One mixed track rather than two, because chat previews and most players play only the first audio track.
- A source whose first buffer is more than 1 s off the host clock is lined up by its arrival time instead of being dropped; ScreenCaptureKit is expected to use the host clock, but this is not verified on a live stream.
- `Info.plist` gains `NSMicrophoneUsageDescription`. The bar shows a speaker and a microphone (or a crossed-out orange microphone when access is missing); the final toast says when the voice was not recorded.
- Tests: 10 new cases. The mixer (one source, sum of two, a silent source, jitter and gaps, sound before the start, clipping), a 24 kHz mono microphone resampled into both channels, sample-buffer round trip, a 2 s recording whose single AAC track holds the sum of two tones (peak above either tone alone), and the settings. 247 host tests pass locally through the harness.
- Not verified: a live recording with ScreenCaptureKit sound (this terminal has no Screen Recording access), the microphone prompt from the input method process, Bluetooth headsets, and a real meeting (Screen Recording Checklist 13–16). Microphone access, like Screen Recording, needs granting again after each ad-hoc-signed install.

## 2026-10-07

### Screen recording (⌃⌥⇧A)

- The user asked for screen recording next to screenshots. Options weighed: `SCStream` + `AVAssetWriter` (macOS 14, chosen), `SCRecordingOutput` (less code, macOS 15 only, no pause), `screencapture -v` (no area control). First version: one area, video only, MP4; sound, pause and GIF are left for later.
- Entry: ⌃⌥⇧A (`ScreenRecordingHotkey`, `HotkeyAction.screenRecording`, `GlobalHotkeys.ID.screenRecording`) opens the overlay in a new `.record` mode, or the new record button in the ⌃⌥A toolbar. Pressing ⌃⌥⇧A again stops; ⌃⌥A and ⌃⌥O only toast while recording.
- New: `ScreenRecorder` (stream → writer, private queue), `ScreenRecordingSession` (frame window, time-and-stop bar, timer), `ScreenRecordingGeometry` (source rect, even sizes, 4K cap, elapsed text). `ScreenshotSettings` gains the hotkey, `ScreenRecordingFrameRate` (15/30/60) and a file-name prefix and extension; the 截图 pane gains the frame rate picker.
- Output: `Screen Recording <date time>.mp4` in the screenshot save folder, file URL copied to the pasteboard. The frame and the bar are excluded from the video by window ID.
- Tests: 8 new cases (source rect across screens, even trimming, encoder cap, elapsed text, bit rate, settings, file name). 233 host tests pass locally through the harness.
- Checked outside the tests:
  - This terminal has no Screen Recording access (`SCStreamErrorDomain -3801`), so the ScreenCaptureKit half was not run.
  - The writer half was driven with synthetic 420v frames through `ScreenRecorder.append`. 1282×718 and 3840×2160 both encode. 20 frames over 0.63 s plus a 1 s still ending gave a 1.68 s file with 20 samples; out-of-order and idle frames were dropped; stopping with no frames throws and leaves no file.
  - A process killed after 5 s of frames left a playable file with the first 4 s (120 frames), from the 2-second fragments.
  - The record toolbar, the new capture toolbar button, and the bar were rendered offscreen. The bar first measured 21 pt tall (a horizontal stack ignores vertical insets); it now has a fixed 32 pt height.
- Not verified yet: a live recording in the installed input method (Screen Recording Checklist), multiple displays, and whether ScreenCaptureKit finds the frame and bar windows right after they are ordered in (they sit outside the area unless the area fills the screen).

### Fix: recordings stopped after a few seconds

- Live finding by the user with the CI build of PR #25: recordings ended on their own after 4–16 s. The event log said only `cannotWrite("The operation could not be completed")`; the unified log showed `MovieHeaderMaker signalled err=-16341` (AVFoundation -11800) when the writer flushed a 2-second fragment.
- Reproduced with synthetic frames: a fragmented writer fails once frames change their color tags after the first fragment (the file header) is written; a still screen, gaps, or frame durations do not trigger it. The same frames without fragments give a playable file with one BT.709 format description.
- `ScreenRecorder` no longer sets `movieFragmentInterval`, so a recording cut off by a crash is lost (the earlier kill test no longer applies). Writer errors now carry their domain, code, and underlying status (`ScreenRecorder.describe`).
- `ScreenRecorderTests` (2 cases) drive the writer with ScreenCaptureKit-shaped frames: color tags change at 2.5 s in a 5 s live-paced stream (it failed with fragments, passes now), and idle frames plus a stop with no frames. 235 host tests pass locally.

### Correction: B-frames, not color tags; fragments back for long recordings

- The user asked about half-hour recordings. Without fragments a crash or a write error lost the whole file, so fragments were tried again, first with every frame's color tags rewritten.
- That test then failed on one run and passed on another. Repeated runs showed the color-tag diagnosis above was wrong: 5-second live-paced streams with fragments failed 4 of 6 times with or without a color change. The earlier "reproduction" was this flakiness.
- Cause: H.264 frame reordering (B-frames) with a fragmented writer. With `AVVideoAllowFrameReorderingKey: false`: 0 of 24 runs failed (12 with a color change), with plain sample buffers and no tag rewriting, which was dropped. The non-fragmented build had 0 of 12.
- Fragments are back (2 s). Killed after 9 s, 266 of 270 frames play.
- A write error now keeps the file when it plays (`Ending.cutShort`, toast says why), else deletes it. Checked on a 16 MB disk image: Disk Full (-11807) after 3.4 s kept a 2.0 s playable file; on a 4 MB image the disk filled before the first fragment, so nothing playable was left and the file was deleted.
- Cost with synthetic noise frames (harder to encode than a screen), 60 s at 30 fps: 1920×1080 about 2.3% and 3456×2234 about 2.9% of one core in the process, the system encoder about 1%, memory flat, stop 0.01–0.02 s. File size at the bit-rate target: about 37 MB/min (1080p) to 139 MB/min (full Retina).
- Tests: `ScreenRecorderTests` now checks the encoder settings (no frame reordering), a live-paced stream that plays before the stop, and that an unreadable file is not playable. 237 host tests pass locally.

### Flaky CI tests

- CI on the screen recording PR (#25) failed four times out of six on two tests that the PR does not touch.
- `xctest` crashed with signal 11 at `AIAssistChipTests.testQualifyingSentences`, both times right after `testOffersAreAtLeastFiveSecondsApartPerApp`. That test makes three offers in a row; each starts a rewrite off the main actor on the same `FakeRewriter`, which appended to `calls` without a lock. Thread Sanitizer (harness built with `-sanitize=thread`) reported the race in `FakeRewriter.rewrite`. Its state is now behind an `NSLock`; with that, all 225 host tests and 120 data tests run clean under Thread Sanitizer.
- `EnglishLexiconTests.testBundledLexiconLoadsQuickly` measured wall time against 1 s and failed on CI at 1.05 and 1.6 s; this machine takes 0.33 s. It now measures the thread's CPU time against 3 s, which still catches a loader many times slower.
- Not verified: how often CI passes now; the crash was intermittent, so a few green runs are the evidence to look for.

## 2026-10-05

### Clipboard history panel (⌃⌥V)

- The user asked for an Alfred-style clipboard history with text and image preview. First version: record text and images, search, preview, paste; pin and delete entries. Left for later: snippets, merge/paste-as-plain-text, per-app rules in the UI, Companion-side sync.
- `ClipboardService` (installed in `AppDelegate`) polls `NSPasteboard.changeCount` every 0.5 s while enabled and registers ⌃⌥V (`GlobalHotkeys.ID.clipboard`, `HotkeyAction.clipboard`, so it shows in the 快捷键 pane). Text wins over image when both are on the pasteboard.
- `ClipboardHistoryStore` keeps `~/Library/Application Support/SmartIMEHost/clipboard/index.json` plus `images/<id>.png` (0600/0700, no backup). Newest first, deduplicated by SHA-256 (copying again moves the entry up), capped at 300 entries and (since 2026-10-06) 7 days by default (1/7/30/90 in settings); pinned entries survive both. Text over 1 MB and images over 20 MB are skipped.
- Privacy: nothing is recorded from password managers (`ClipboardSettings.excludedApps`) or when the pasteboard carries `org.nspasteboard.ConcealedType`/`TransientType`/`AutoGeneratedType`. Terminals are recorded, unlike the input journal. Default is on; a toggle in the new 剪贴板 pane turns it off.
- `ClipboardPanel` is a non-activating floating panel (search field, list with app icons and ⌘1–9, preview on the right: text or image, plus time, app, and size). Keys: ↑↓, ⏎, ⌘1–9, ⌘P pin, ⌘⌫ delete, Esc; clicking elsewhere closes it. Choosing writes the entry to the pasteboard and sends ⌘V when Accessibility access is granted, else the toast says to press ⌘V.
- Fix after the first live use: ↑↓ stuttered because every selection change decoded the full image file and laid out up to 20,000 characters with text selection on. The panel now decodes a 1200 px thumbnail once per entry (`previewImage`, `NSCache`) and previews 4,000 characters without selection.
- Measured the panel in a standalone harness (real window, 29 entries, 1800×1000 PNGs, a 28,000-character text; per ↑ step including layout): long text 650 ms (SwiftUI `Text` layout, even cut to 4,000 characters), first visit to an image 33 ms, short text 1.5 ms. The preview is now an `NSTextView` (long text 9 ms) and images within three rows of the selection are decoded in the background (first visit 3 ms). The harness is not in the repository.
- Still stuttering on the real machine after that. `sample` of the running input method while holding ↓: the main thread was 92% idle and SwiftUI layout took about 7%, so the cost is not our computation. Added a log line when the panel closes (event age, handling time, gap between keys for ↑↓) and a `ClipboardPanelBlur` defaults switch that replaces the blur with a solid background, to tell rendering from key delivery.
- Third pass, measured on a standalone copy of the panel (same code, 9 entries plus a 28,000-character one, ↓ every 50 ms; main-thread time per step from the run loop waking to sleeping after the Core Animation commit): SwiftUI p50 12.8 / p90 23.7 ms. The preview pane was about 85% of it, but an AppKit preview inside the SwiftUI panel still cost ~10 ms. With a background thread keeping the CPU warm, the same step took 3.7 ms: short bursts of UI work run on a slow core, so every millisecond of work counts about three times.
- The panel content is now AppKit (`ClipboardPanelContentView`: search field, `NSTableView`, a long-lived `ClipboardPreviewView` with a TextKit 1 text view). Same copy: p50 7.6 / p90 13.4 ms, 1.6 ms with a warm CPU. TextKit 2 cost about 1 ms of that warm step on its own. Blur and shadow made no difference to main-thread time.
- The old log line's "handling" time (0.2 ms) left out SwiftUI layout and the commit, so it said nothing about rendering. `ArrowKeyStats` now times each run-loop turn after an arrow: work per arrow, key-to-last-commit latency (p50/p90/max), and the longest turn.
- Not verified in the installed input method yet: the next live check should read the `clipboard panel:` line in `ai-assist-events.log` after holding ↓.
- Live finding by the user: while the panel showed, the editor's caret moved up and down with the selection. A first fix took the panel's keys in `IMEInputController.handle`; the log then showed every arrow reaching the panel's window first and none through the input method, and the caret still moved, so the editor got the keys straight from the system. The non-activating panel never had the keyboard to itself (`ScreenshotOverlay` already notes that an accessory app must be active for its window to take the keyboard). The panel now activates the input method while it shows and hands activation back to the previous app on Esc or a choice (not after a click in another app); the paste waits 0.25 s instead of 0.15 s for that app to be active again. The input-method routing was removed.
- Found while checking, not fixed: SmartIMEHost crashed twice (17:34, 17:40) in the `@objc` thunk of `IMEInputController.composedString(_:)`, retaining a freed `sender` during `updateComposition()` while typing.
- Earlier second pass on the stutter, made before measuring (it did not touch the main cost): app icons are flattened once to a 48 px bitmap instead of drawing the 1024 px icon on each redraw, the date formatter is created once, and unchanged rows are skipped (`.equatable()`).
- Tests: `ClipboardHistoryTests` (order, dedupe, search, pin, retention, count cap, images, reload, privacy). XCTest is not available on this Mac, so the store and settings logic were run through a small standalone harness (all checks passed) and the whole module was type-checked with `swiftc`. The panel itself has not been looked at on screen.

### Hotkeys in the settings window

- New 快捷键 pane lists all five hotkeys (翻译 ⌃⌥T, 改写 ⌃⌥R, 读取选中文字 ⌃⌥E, 截图 ⌃⌥A, 截图识字 ⌃⌥O); click one, press the new combination, Esc cancels, 恢复默认 resets. A combination needs ⌃, ⌥ or ⌘ plus a letter, and one already used by another action is refused.
- `HotkeyAction` (`HotkeySettings.swift`) maps each action to the existing defaults key, so the features read the values as before; the AI and screenshot panes no longer show the keys.
- `GlobalHotkeys` keeps its registrations and can `suspend()`/`resume()`: a registered combination never reaches the window, so recording releases them all. `GlobalSelectionAssist` now re-registers ⌃⌥E when its key changes (it only registered at launch).
- Tests: `HotkeySettingsTests`. Not run here: `swift build` is broken on this Mac (no Xcode, command line tools mismatch); sources were only type-checked with `swiftc`, so CI and a live check are still needed.

### Screenshots with markup, pinning, and text recognition

- The user asked for iShot-style screenshots with OCR in the input method. Scope chosen for the first version: area or window capture, copy, save, markup tools, pin to screen, and text recognition that copies straight to the clipboard. Scrolling capture, translation of recognized text, and AI questions about a capture are left for later.
- ⌃⌥A captures and offers the toolbar; ⌃⌥O captures and copies the text at once. Both are system hotkeys in the input method process (no Companion app yet), like ⌃⌥E, and need Screen Recording access to capture.
- `GlobalHotkeys` replaces the single Carbon handler in `GlobalSelectionAssist`, which ran ⌃⌥E for any hotkey; hotkeys are now dispatched by ID.
- New in `IMEHostCore`: `ScreenshotService`, `ScreenshotCapture` (ScreenCaptureKit), `ScreenshotOverlay` (overlay, toolbar), `ScreenshotGeometry`, `ScreenshotAnnotation`/`ScreenshotRenderer`, `ScreenshotOCR` (Vision), `ScreenshotPin` (pinned captures, toast), `ScreenshotSettings`, and a 截图 pane in the settings window.
- Found while checking: each overlay view and its container held each other, so every capture would have kept full-screen images alive. Closing the overlay now removes the views on the next run-loop turn; a weak-reference check confirmed both are freed.
- Tests: 23 new cases (geometry, rendering and mosaic pixels, OCR line order, Vision on rendered Chinese and English text, settings). 209 host tests pass locally through the harness.
- Checked offscreen against the real `IMEHostCore`:
  - Rendered the overlay: window highlight with magnifier, selection with grips, size label, marks and the two-row toolbar, and the text recognition hint. The output image matched the selection.
  - Drove it with synthetic events: a click picks a window, drag, move, resize, a mark clipped to the selection, text entry, undo, ⌘S, Return, Esc, and text recognition finishing on mouse up.
- Installed the CI build of PR #18 (329 tests pass in CI). The input method registered ⌃⌥A and ⌃⌥O (status 0), and the user tried it and confirmed it works.
- Not covered by the user's check, as far as recorded: multiple displays and full-screen apps (Screenshot checklist). Screen Recording access may need renewing after each update, since the build is signed ad hoc.
- The installed bundle was root-owned again after a `sudo` install on 2026-10-02, so updates needed a password. The user re-ran `enable-dev-install.sh` from a terminal; the `!` prefix in the agent session has no terminal for `sudo`.

## 2026-10-02

### Shorter input menu, settings window

- The user found the flat input menu too long (about 25 of our items). Submenus are not an option (their actions are never delivered), so the menu now keeps only what is switched while typing: 智能学习, 不在「App」中学习, 在「App」中启用 AI 提示, 查看学习记录…, 设置… (`InputMenu`, replacing `CommitEffectMenu`, `IntelligenceMenu`, `AIAssistMenu`).
- 设置… opens `SettingsWindow` (toolbar panes 外观, 智能中心, AI 助手; SwiftUI grouped forms). It holds the commit effect pickers with a preview, the journal and window title switches, clearing, the AI model with its status, the apps with AI hints, and the hotkeys.
- The window lives in the input method process for now (no Companion app yet) and only touches the defaults and three controller actions. It refreshes on `UserDefaults.didChangeNotification`, so a menu change shows up in an open window.
- The AI hints item stays enabled while it is on, so it can be turned off when no model runs.
- Tests: `InputMenuTests` (7) replace the three menu test files; 2 new cases for the status text and hotkey symbols. 186 host tests pass locally. The panes were rendered offscreen from a scratch app linking the harness build; the menu and focus hand-back need a live check (Input Menu and Settings Window checklist).

### AI assist review fixes (PR #16)

- A review of PR #16 found these problems; each fix below is its own commit.
  - **Shifted replacement:** ⌃⌥R on a line ending in spaces replaced the wrong range ("这个接口有问题 " became "这This API…"). The line's range now comes from where it is in the field (`AIRewriteController.line(before:)`, `FieldText.range(ofTail:)`).
  - **Stale replacement:** every replacement first checks that the range still holds the text that was read. If not, the result is copied and the chip or popup says why (`AIReplacement`). Leaving a field closes the ⌃⌥R popup, so `Return` in the next field cannot replace there.
  - **Chip tied to learning:** the chip fired from the learning recorder, so it needed 智能学习 (off by default) and the journal. The input controller now reads the field itself after a commit that ends a sentence, only in apps with AI hints on.
  - **Modified keys accepted:** ⇧→, ⌥→ and ⌘→ accepted the chip. Only a bare `Tab` or `→` accepts now; once the chip shows only a message, both keys go to the app.
  - **First line dropped:** `cleanFreeText` dropped a one-line answer starting "Here is" or "Translation" (an Ollama "AI 没有返回结果"), and the colon-ended first line of a multi-line polish. A first line is now dropped only when the answer has more lines than the source.
  - **Old clipboard used:** ⌃⌥R in an empty field or on a blank line showed the old clipboard in the read-only popup. A field that reports its text now gets the "nothing to rewrite" message, and the input method's hand-over to the read-only flow uses only a selection copied with ⌘C. Without Accessibility access, a web page now needs select, ⌘C, ⌃⌥E.
- Tests: 6 new cases. 188 host tests pass locally through the harness. The chip trigger and the ⌃⌥R text pick-up run through `IMKTextInput` and are not unit-tested; they need a live check.
- Left open: when Ollama answers slowly, its availability check waits on the main thread (up to 0.6 s, cached for 30 s). ⌃⌥E is always registered and cannot be turned off.

### AI rewrite hotkey (⌃⌥R)

- `AIRewriteController` rewrites the selection, or the line before the cursor, in the same popup style as selection translation. It offers five actions (1–5, Return for the default), shows the result before replacing, and sends nothing before an action is picked. It uses the chip's provider (Apple Intelligence first).
- A reboot wiped `/private/tmp` and the local test harness with it. It now lives in `~/Library/Caches/smartime-harness` (stand-in XCTest, librime 1.17.0 headers, `run.sh host|data`, `fetch-build.sh`). 173 host and 120 data tests pass locally.

## 2026-10-01

### AI assist proof of concept (Codex)

- The user chose their Codex subscription as the AI provider (Apple Intelligence is off on this Mac). They asked to see the ✨ suggestion with prefetch before the full change (OpenSpec `add-ai-assist`, POC section).
- In apps enabled from the menu, a finished, mostly Chinese sentence read from the field gets a chip below the caret. Codex starts at once; `Tab` replaces the sentence, with a read-back and a clipboard fallback.
- Codex measured 6–12 s across models in the terminal; `gpt-6-luna` at low effort took 6.6–7 s. Through the input method's code path it took 7.4–8.8 s for two sentences, with good results.
- Tests: 12 new cases (chip flow with a fake provider, `codex` stand-in script for arguments, stdin, errors, timeout, empty output). 160 host and 120 data tests pass locally.
- First live try in Sublime Text: a chip appeared once and was dismissed; seven more sentences within 50 s got none because of the one-per-minute limit. The limit is now 5 s per app, so a dismissed chip does not block the next sentence. (Repeated journal lines were the same test sentence retyped: identical text and context hashes.)
- Second try: the result appeared but was not applied. The chip's "⇥" reads as an arrow; Right Arrow (like any key other than Tab) dismisses the chip. The chip now says "Tab 替换 · Esc 关闭". SmartIMEHost's NSLog lines do not reach `log show`, so chip events (offered, ready after N s, key that dismissed it, replaced or copied, failures; never text) go to `ai-assist-events.log` (0600, last 500 lines).
- Apple Intelligence became available after the user matched the Mac and Siri languages. Added `AppleRewriter` (Foundation Models), configured as follows:
  - a one-field dynamic schema, because `@Generable` macros are unavailable with the Command Line Tools;
  - temperature 0, the text labelled as data, and an engineering term list.
  - Added `AIProvider` (auto/apple/codex, default auto = local first), with menu items for it and a status line saying whether text leaves the Mac.
  - Measurements and failure cases are in `docs/intelligence-hub.md`. 165 host tests pass locally.
- Live: "让我看看效果啊。" got "AI 出错：Detected content likely to be unsafe" from the on-device model. `SystemLanguageModel.Guardrails.permissiveContentTransformations` relaxes only plain-text output, not schemas (verified: schema output was refused under both guardrails). A refused sentence is now retried as plain text with permissive guardrails. `AIPrompt.cleanFreeText` drops a preface line and rejects code or essay-length answers; plain text alone wrote a QuickSort for "帮我写一个排序算法。".
- Live: Tab did nothing in Sublime Text. The event log showed the chip ready, then dismissals by keys 124 (→) and 51 (delete), and no Tab: Sublime Text keeps Tab and never passes it to the input method. `→` now accepts as well (the chip says "Tab / → 替换").
- The first `gh run download` attempts failed with connection resets from the artifact store. A resumable `curl -C -` loop on the artifact's redirect URL downloads it reliably.
- Pending: live check (AI Assist checklist), especially whether Chromium apps honor `replacementRange`.

### Input memory (intelligence hub, step 1)

- Implemented OpenSpec change `add-input-memory`:
  - `UserData`: `PrivacyFilter`, `SentenceFingerprint`, `InputMemory`, `InputJournal`, `PrivateFiles`, and `clear()` on `CandidateHistory` and `TranslationMisses`.
  - `IMEHostCore`: `SentenceAssembler`, `IntelligenceSettings`, `IntelligenceRecorder`, `IntelligenceMenu`, `LearningPage`, and the controller wiring (bundle ID cached per activation, `Return`/deactivation end sentences, daily journal pruning).
- Learning is off by default; with it on, the journal is on by default (the user's choice), 30 days, plain 0600 files excluded from backups.
- Cost per commit in an optimized build: 0.4 µs with learning off, 3.5 µs on, 3.9 µs with the journal; worst single commit 0.54 ms.
- Tests: 38 new cases. Locally 123 `RimeBridge`/`IMEHostCore` and 119 `EnglishEngine`/`UserData` cases pass through `swiftc` with the XCTest stand-in.
- Also measured AI providers for the rewrite step: `claude -p` (Haiku, subscription) took 4–6 s without user settings and 8.6 s with them; `codex exec` took 11 s; Apple Foundation Models needs Apple Intelligence. Recorded in `docs/intelligence-hub.md`.
- Live feedback: in Ghostty the per-app item was checked and disabled, because default exclusions were locked. The user types to AI tools in the terminal, so default exclusions can now be lifted (`IntelligenceAllowedApps`); the sentence rules still apply.
- The user asked what learning has learned. The learning page now opens with 学到了什么 (`LearningInsights`), computed in the background from the journal and memory. Each section names the step that will act on it:
  - overview and each app's writing language;
  - frequent words (`NLTokenizer`) and possible new words;
  - repeated sentences;
  - sentences naming a time (time-of-day rule, then `NSDataDetector` or "N点").
  A month (3,000 sentences) takes 0.05–0.2 s in an optimized build. Prefiltering on a time of day took a sparse month from 0.6 s to 0.2 s; a colon or am/pm only counts next to digits.
- CI failed one assertion: `NSDataDetector` parses Chinese dates only when Chinese is a preferred language. This Mac lists zh-Hans-SG; the CI runner and `-AppleLanguages '(en)'` do not, and nothing is found. The test now checks the parsed date only for the English sentence, and reminders (step 2) need their own Chinese time parser.
- The user's journal was never read into the development session; insights were checked with synthetic sentences (7 new tests, 131 host tests pass locally).
- The user found the journal lacking context (lines like 合了 or Alfred's lo with only an app and a time). Three changes need no new permission:
  - The text before the cursor: up to 300 characters, read once a sentence ends on punctuation or Return, after the key. It is timed per app and stops for apps slower than 100 ms. The page shows reads, hits, and timings.
  - Sessions on the page.
  - Launchers excluded by default.
  The text before the cursor was planned for the rewrite step; the user asked for it now. `IntelligenceRecorder` became `@MainActor` with an injectable `later` scheduler. 7 new tests; 138 host and 120 data tests pass locally.
- Window titles (Accessibility) are deferred to their own change. The answer to the user's cost question is recorded in `docs/intelligence-hub.md`: the permission is free, while reads are round trips, so they stay off the key path with a timeout, and web content is not read so Chromium does not switch on full accessibility.
- Implemented OpenSpec change `add-window-context` at the user's request, accepting Accessibility access:
  - 读取窗口标题 (off by default) reads the focused window's title after a sentence ends.
  - The read uses one generic Accessibility call, title only, with a 0.25 s timeout, timed per app, and stops after a read over 100 ms.
  - Titles are protected like sentences and stored with journal entries.
  - The page splits sessions by window and lists sample titles and timings per app.
  - 8 new tests; 143 host and 120 data tests pass locally.
  - Ad-hoc signing means the grant may need renewing after updates.
- A SeaTalk message (@mention, Chinese, pasted link, 10mins) was journaled as "f注意时长，mins内完成". Three causes:
  - Reinstalling at 16:57 killed the process mid-message; the input method started 16:57:26 and the message was sent at 16:59.
  - The input method never sees pasted text, picked mentions, or digits the app inserts.
  - Any URL dropped the whole sentence.
- Fixes:
  - `Return` reads the field before the app sends and clears it, and journals the whole line.
  - Punctuation takes the full sentence from the field. "v2.3" no longer splits; committed characters only have to appear in order.
  - Sensitive spans are masked instead of the sentence being dropped.
  - Leaving the field or pausing no longer ends a sentence; another field (IMK controller) or app does.
  - 146 host and 120 data tests pass locally.
- The journal metadata for the message was checked without reading its text (one 13-character entry with a window title and no context).
- Second try in SeaTalk still journaled only the typed 这个.
  - SeaTalk is Electron. Chromium answers the IMK substring call only within about 100 characters of the cursor and returns nil for the 1,300 requested.
  - Field reads now fall back to 100 characters per app. A sentence seen only in part is completed with committed text and "…".
  - Window titles were missing after the update: the ad-hoc signature changed and the Accessibility grant must be toggled again.
  - 148 host tests pass locally.
- Pending: live check (Intelligence Hub checklist).

### Intelligence hub direction (design only)

- The user wants the input method to be an AI entry point that learns from typing and helps proactively. Decisions:
  - Learned data stays on the Mac.
  - All four kinds of help: better candidates, Chinese-English rewriting, calendar reminders, quick phrases.
  - Help is suggested and confirmed with a key, never automatic.
- Added `docs/intelligence-hub.md` (principles, architecture, a roadmap of five OpenSpec changes) and the first change, `add-input-memory` (privacy shell, sentence assembly, per-app language profiles, sentence fingerprints, menu controls). The project brief and technical design gained the new goal and boundaries.
- After weighing raw-text storage, the user chose an optional input journal: on by default while learning is on, 30 days, plain 0600 files excluded from backups, as a trial to switch off if it does not pay off. 查看学习记录 becomes a local page with a searchable journal.
- Probes on the dev Mac:
  - `NSDataDetector` finds 明天下午三点, 下周一上午, 10月8号晚上7点, and 后天 14:30, but not 3点开会, and it also reports bare dates (今天).
  - `IMKTextInput.bundleIdentifier()` is available for per-app rules.
  - Apple Foundation Models supports Chinese but reports `appleIntelligenceNotEnabled`.
- No code yet; implementation waits for the user's review of the proposal.

### Commit effects with switchable skins

- Implemented OpenSpec change `add-commit-effects`. Committing a candidate breaks its row apart: 玻璃炸裂 (cracks, then a radial burst), 碎裂下坠 (left-to-right break and fall), or 粒子消散 (dust sweep). Palettes: 彩虹, 霓虹, 马卡龙, or 跟随强调色; both axes have 随机, and motion has 关闭. Defaults: 玻璃炸裂 with 彩虹. Chinese and English mode both play it.
- The user chose this after live prototypes: four styles, then colored fragments, then all of them as skins.
- Switching is in the input menu; choosing plays a preview. The first build used submenus: the system showed them, but choosing 关闭 changed nothing and the defaults domain stayed empty, so submenu actions never reached the controller. The menu is now flat (`CommitEffectMenu`: gray section titles, indented choices), and `doCommand(by:command:)` logs every menu command. The settings are `CommitEffect` / `CommitEffectPalette` in the defaults domain. Reduce Motion turns effects off.
- The text is inserted first, and the effect runs in a pool of three click-through overlay windows. A generation counter keeps a stale fade from hiding a panel shown during it.
- Checked with a scratch harness against the real `IMEHostCore` in a running app:
  - A panel shown 30 ms after a commit ends visible at alpha 1.
  - A plain commit fades and orders out with alpha restored.
  - Unmatched commits play nothing, and five rapid commits use three overlays.
  - Optimized cost per commit is 2.6–3.8 ms: snapshot about 1 ms, dust sampling about 1 ms, overlay about 0.15 ms.
  - Frames drawn by the production view match the prototype.
- Tests: 28 new cases (effect model, settings, committed row, row snapshots, menu); 103 `RimeBridge`/`IMEHostCore` cases pass through `swiftc` with the local XCTest stand-in.
- The user confirmed the effects and the flat menu live: choosing 随机 and 跟随强调色 wrote `CommitEffect = random` and `CommitEffectPalette = accent`.
- Performance, measured at the user's request with the real `IMEHostCore` in an optimized build (120 Hz frames into a Retina-sized bitmap):
  - The first version clipped and redrew the whole row image for each shard on every frame. On a 190 pt English row (72 shards, rainbow glass) that cost 5.0 ms per frame on average, 19 ms at p99, 33 ms at worst, and 371 ms of main-thread time per effect.
  - Shards are now pre-rendered once into small bitmaps, and dust fills rectangles directly: 1.1 ms on average, 2.8 ms at p99, 2.9 ms at worst, and 81 ms per effect. A short Chinese row takes 0.13–0.37 ms per frame.
  - Building the effect (up to 5 ms for a long row) runs on the next main-actor turn, so key handling pays about 2 ms per commit.
  - The input method used 71 MB RSS after live use; each overlay's backing store is about 4 MB while an effect plays (three at most).

### Candidate panel and translation popup polish

- Implemented OpenSpec change `polish-candidate-panel` after the user asked for a nicer-looking UI.
  - A first pass changed only spacing and looked unchanged to the user.
  - A scratch preview app then showed four styles as real panels on screen: current, solid highlight, solid highlight on Liquid Glass, and horizontal on glass. Offscreen renders cannot show blur or glass, and this Mac cannot take screenshots. The user picked the vertical solid highlight on the existing `.popover` material.
- Candidate panel:
  - Solid `controlAccentColor` highlight with white text; this replaces the soft tint.
  - 17 pt candidates in 31 pt rows, 14 pt corners, 6 pt padding, 12 pt medium tertiary row numbers, 0.5 pt border.
  - 13 pt medium preedit header above a hairline.
  - On multi-page lists both chevrons are drawn, and the unavailable one is dimmed.
- Popup: capsule direction badge before the source text, sharing the panel's corner radius.
- Fixed: the popup's source line ran to the right edge (`please review the plan before Friday` ended at 267 pt in a 265 pt popup). `NSStackView` dropped the trailing inset from its fitting width; explicit constraints replace it.
- Sizes: a 9-row Chinese list grows from 107×268 to 113×334 pt, and a 5-row English list from 192×133 to 202×167 pt.
- Tests: the new `TranslationPopupViewTests` fail on the old popup and pass on the new one. 75 `RimeBridge`/`IMEHostCore` cases pass through `swiftc` with the local XCTest stand-in.
- CI passed on PR #12 (176 tests). The user installed the CI build and confirmed the live panel looks better.

### Shift+letter types a capital in Chinese mode

- Shift+h typed pinyin "h" instead of "H". InputMethodKit drops Shift from `charactersIgnoringModifiers` for letters, as it does for symbols, so librime got keysym `h`. `RimeKeyTranslator` now takes `characters` for any Shift combination without Control, Option, or Command, as Squirrel does. Unshifted letters still use `charactersIgnoringModifiers`, so Caps Lock keeps typing pinyin.
- librime's `uppercase` recognizer then starts inline English. Checked through `EnglishAugmentedChineseEngine` with the bundled librime and IMK-shaped events:
  - Shift+h shows `H` and Space commits `H`.
  - Shift+h `ello` Space commits `Hello`; `GitHub` with Space commits `GitHub`.
  - `nihao` and `shujuku` are unchanged.
- `testShiftedLetterIsUppercase` used to feed "A" in `charactersIgnoringModifiers`, which hid the bug. It now uses the IMK-shaped "a". Control+Shift+p still binds as `p`.

## 2026-09-30

### Learning missing translations

- Implemented OpenSpec change `learn-missing-translations`:
  - `TranslationMisses` (`UserData`) counts committed 2–6 character Chinese words that have no translation.
  - `UserTranslations` (`EnglishEngine`) is a user-editable `user-translations.tsv` looked up before the bundled table.
  - `TranslationLearner` (`IMEHostCore`) runs at most once a day on activation, translates up to 50 words with 3+ commits on-device (zh-Hans → en and back), and keeps those whose round trip matches.
- Changed from the earlier idea of reading librime's `userdb`: exporting it goes through the levers API, which opens the LevelDB the live sessions hold (librime closes all sessions before its own sync). Counting in the engine also records only words without a translation.
- `Usage` moved out of `CandidateHistory.swift` so both stores share it; `CandidateHistory` is unchanged.
- Verified end to end with real librime (scratch user directory) and a fake translator:
  - Three `Space` commits of 灰度环境 are counted; 数据库 (translated) is not.
  - A run keeps "Staging environment" as `staging environment`, and `huiduhuanjing` then offers it after the Chinese candidates.
  - Neither `neihekongj` → `kernel space` nor `neihe` → `kernel`, `core` is changed by this change.
- Tests: 101 `EnglishEngine`/`UserData` cases and 71 `RimeBridge`/`IMEHostCore` cases pass through `swiftc` with the local XCTest stand-in, now with async `setUp` support, so `SelectionTranslationControllerTests` ran locally for the first time.
- Not verified: the real Translation framework path. This Mac has no translation languages installed (`LanguageAvailability` reports `supported`), so the acceptance rate of the round-trip check is unknown. Step 10 of the translation learning checklist records it.

### Developer-term translations

- Implemented OpenSpec change `add-tech-term-translations`. `neihekongj` → 内核空间 had no English candidate, because `zh-en.tsv` came only from CC-CEDICT's first two glosses. `build-translations.py` now builds three layers:
  - the new hand-written `packages/english-engine/Data/zh-en-supplement.tsv` (974 developer terms)
  - CC-CEDICT with its "(computing)" glosses first (内核 → kernel, core; 容器 → container)
  - ECDICT `[计]` senses reversed, for headwords CC-CEDICT lacks (源文件 → source file)

  The ECDICT loader moved to `scripts/english/ecdict_source.py`; `en-zh.tsv` regenerates byte-identical.
- Rejected in the prototype:
  - Reversing all ECDICT senses: 开心 → open core, 喜欢 → choose to.
  - Promoting ECDICT `[计]` senses above CC-CEDICT: 问题 → sieve problem, 删除 → kill.
  - Filtering ECDICT fills by the rime-ice vocabulary: that would have put GPL-derived selection into a committed file; without it the table is about 1.1 MB larger.
- Table: 88,595 → 126,167 headwords (974 supplement, 88,143 CC-CEDICT 2026-09-30, 37,050 ECDICT), 2.2 → 3.3 MB.
  - Parsing (`-O` build) takes a median 35.6 → 55.2 ms, once per process.
  - Among the 3,000 most frequent rime-ice words, 123 changed, 110 of them through the supplement. The rest are CC-CEDICT reorders or release differences (必须 → must, have to). The bad ECDICT fills among them (执行时间 → executive time) were overridden in the supplement.
- On a 138-term developer list written before the supplement, correct first translations rose from 73 to 137. The remaining miss is 栈, which is single-character and not translated. The supplement was filled in from this list's misses, so the gain overstates coverage of unseen terms.
- Everyday senses stay second where a technical sense now leads (提交 → commit, submit; 协议 → protocol, agreement).
- `testBundledTableContainsEverySupplementEntry` fails when the supplement is edited without regenerating `zh-en.tsv`.
- Verification: the 82 `EnglishEngineTests` and `UserDataTests` cases and the 54 RimeBridge/IMEHostCore cases pass through `swiftc` with the local XCTest stand-in. The translation checks (steps 19–21 of the Chinese-mode checklist) still need a real client.

### Shifted punctuation in Chinese mode

- Shift+= typed "=" instead of "+" in Chinese mode. `RimeKeyTranslator` built the Rime key from `charactersIgnoringModifiers`, which InputMethodKit can fill with the unshifted key; librime commits "=" for keysym `=` even with the Shift mask (checked with the bundled librime). Symbols now come from `characters`, as in Squirrel; letters, and keys with Control, Option, or Command, still use `charactersIgnoringModifiers` so Caps Lock keeps typing pinyin and bindings such as Control+p still match.
- While composing, Shift+1…9 was taken as a candidate number key, so `nihao` + Shift+1 committed 你好 and dropped the "！". Number keys now pick candidates only without Shift, Control, Option, or Command.
- Verified with real librime through `RimeBridgeEngine` using InputMethodKit-shaped events: Shift+= → +, Shift+/ → ？, Shift+1 → ！, `nihao` + Shift+1 → 你好！. New `RimeBridgeTests` target (7 cases) and `CandidateKeyTests` (3); the RimeBridge and IMEHostCore suites (54 cases, minus the async selection-translation tests) pass through `swiftc` on this machine, which has no XCTest. Not yet checked by hand in a real client.
- Known, not changed: in English mode a punctuation key after a word commits the word but the host consumes the key, so the punctuation itself is lost.

### English candidates learn from the user's picks

- Implemented OpenSpec change `learn-candidate-choices`. New `UserData` target (`packages/user-data`) with `CandidateHistory`; `EnglishAugmentedChineseEngine` and `BasicEnglishEngine` rank with it and record commits; the host shares one instance per process.
- Chinese ranking was already learning: probing the bundled librime with a copy of the user's real `smartime_pinyin.userdb` moved `he` → 合, `shi` → 时, `gj` → 根据, `sj` → 数据 to first place versus an empty user directory. Left unchanged.
- Verified against real librime and the bundled data (scratch user directory): `gith` → GitHub moves from 2 to 1 after one pick; `shujuku` → database moves from 6 to 2 after one pick and to 1 after two more; picking Chinese for `hello` puts Chinese first; English-mode `dep` → deployment moves from 4 to 2. The stored file holds no Chinese text.
- Cost with 5,000 learned words all matching the typed prefix: mean keystroke 0.37 ms versus 0.23 ms without history (librime included; engines built unoptimized).
- This machine has only the Command Line Tools (no XCTest, and SwiftPM fails to load), so the 81 `EnglishEngineTests` and `UserDataTests` cases ran through `swiftc` with a local XCTest stand-in, and `IMEHostCore` was compiled against the bundled librime. `swift test`, the app build, and the smoke test run in CI (`package.sh`); the learning checklist in `docs/ime-manual-validation.md` still needs a pass in a real client.

## 2026-09-28

### Cleanup before making the repository public

- Removed the Notion page links from `README.md` and `AGENTS.md` and deleted `docs/notion-links.md`; they now live in the untracked `local/notion-links.md`, which `.gitignore` already covers. Replaced two absolute developer paths in `apps/ime/README.md` with relative links.
- Added the MIT `LICENSE` for the project's own code, a License section in `README.md` that points at the data licenses, and a copy of the license in the release zip's `licenses/` directory.
- Rewrote the git history with `git filter-repo`: the 2026-03-15 commits carried a work e-mail address, now the GitHub noreply address, and the Notion links and the absolute path were replaced in earlier revisions of the files. Every commit hash changed; `main` and `v0.1.0` were force-pushed, so existing clones must be reset to `origin/main`. GitHub keeps the old commits reachable through the merged pull requests until they are garbage-collected.

## 2026-09-27

### CI build

- Added `.github/workflows/build.yml`: on `macos-26`, installs `librime`, `xcodegen`, and `pkgconf`, caches the rime-ice download, and runs `scripts/release/package.sh`, the script used for local release builds. Pull requests to `main` upload the zip (kept 7 days); `v*` tags publish the release after checking the tag against `MARKETING_VERSION`. Documentation-only pull requests are skipped to save macOS minutes (10x against the 2,000 free minutes of a private repository).
- `package.sh` now runs `swift test` first, so a local run checks the same things as CI. `install.sh` also installs `pkgconf`, which SwiftPM uses to find librime.
- The smoke test stays local (`./install.sh --test`): it needs Accessibility access to post keystrokes.

### Release package

- Added `scripts/release/package.sh`, which produces `build/release.noindex/LinguaType-<version>-macOS-arm64.zip` (27 MB): the app with librime and its Homebrew dependencies (glog, gflags, yaml-cpp, leveldb, snappy, marisa, opencc) in `Contents/Frameworks` under `@rpath`, ad-hoc signed, plus `install-host.sh`, `install.command`, `README.txt`, and the third-party licenses. `--publish` uploads it as a GitHub release.
- The Homebrew bottles are arm64-only with `minos 26.0`, so the package sets `LSMinimumSystemVersion` to 26.0. Older macOS or Intel Macs would need librime built from source.
- Rime data now ships in the app (`Contents/Resources/RimeData`) with tables precompiled at build time (compiling takes about 2 s; a fresh user directory then deploys without compiling). The `RimeSharedDataDirectory` Info.plist key, which pointed into the developer's checkout, is gone, and `install-host.sh` no longer runs `rime_deployer`.
- Input source registration moved from three `swift -e` snippets in `install-host.sh` into the app (`SmartIMEHost --install`), so installing needs no Swift toolchain. `install-host.sh` takes an optional app path and clears the quarantine attribute.
- `build-host.sh` unregisters the DerivedData product that `xcodebuild` registers with LaunchServices.
- Verified: the probe loaded only bundled libraries and returned 你好; the packaged app installed with `install-host.sh` passed the smoke test 15/15, and the running input method mapped `librime.1.dylib` from `Contents/Frameworks`. Not yet verified: the first-time `sudo` path of `install.command` on a Mac without Homebrew or Xcode.

### One-step install and update

- Added `./install.sh`: checks Xcode and Homebrew, installs `librime` and `xcodegen` when missing, builds, and installs into `/Library/Input Methods`. The first install runs `install-host.sh` and `enable-dev-install.sh` under sudo (one password prompt), later runs update without sudo. `--pull` fast-forwards the checkout first; `--test` runs the smoke test. It replaces `scripts/ime/dev-cycle.sh`.
- Build output moved to `build/ime-host/Products.noindex` and `DerivedData.noindex`. Spotlight indexes app bundles in ordinary folders and registers them with LaunchServices within about 5 seconds (a probe copy in a plain folder was registered after 5 s, one in a `.noindex` folder not within 60 s). That happened after `install-host.sh` had unregistered the build copy, and `imklaunchagent` then failed to launch LinguaType (`LaunchInputMethod() Error, status=-50`). `build-host.sh` removes and unregisters output left at the old paths.
- `install-host.sh` now stops the previous instance only after the new bundle is in place.
- Restarting `imklaunchagent` (`killall`, done once while debugging at 15:27) left it degraded until the next login: the login agent relaunched LinguaType 1–3 seconds after every restart between 13:03 and 15:05, while restarted agents kept serving the dead endpoint for about 40 seconds after the input method exited and failed with `-50` when asked within seconds of starting. The scripts never restart it; a logout and login restores it.

### Repository cleanup

- Removed the OpenSpec commands and skills that `openspec init` generated for 24 AI tools other than Claude Code, plus `GEMINI.md`; `.claude` keeps the OpenSpec workflow.
- Removed the OpenSpec change designs under `openspec/changes/`; git history keeps them.
- Removed unused code: `IMEInputController.activeEngine`, `CandidateSource.placeholder` / `.englishCorrection`, `InputMode.mixed`, and `Candidate.score` (set by every engine, never read).
- Dropped `third_party/librime-data/minimal` (luna_pinyin, cangjie5, essay, symbols). `smartime_pinyin` uses none of it, and luna_pinyin was a fallback schema the input method never selects; `default.yaml` now lists only `smartime_pinyin`, so installs compile one schema.
- 112 unit tests pass; smoke test 15/15. The first smoke test right after install failed because `imklaunchagent` relaunched the input method only 45 seconds after the install stopped it; rerun against the running input method, it passed.

### Larger English completion lexicon

- The previous hand-written `wordlist.txt` had 720 lines (not the 1000+ noted on 2026-03-20), including 71 duplicates, and was not frequency-ordered, so most prefixes produced few or no completions.
- Replaced it with the 30,000 most frequent lowercase English words from wordfreq 3.1.1, generated by `scripts/english/build-wordlist.py`. The generator drops profanity and slurs so they are never suggested. The data file is CC-BY-SA 4.0; attribution lives in `packages/english-engine/DATA_LICENSE.md`.
- Added `EnglishLexicon`, which loads the list once per process and serves frequency-ranked prefix lookups by binary search, instead of every `BasicEnglishEngine` reloading the file and scanning it linearly per keystroke.
- Candidate behavior: the typed text is always candidate 1 and completions follow by frequency; the panel hides when nothing completes. `Space` commits the highlighted candidate, or the typed text when nothing is highlighted. Without this, the larger lexicon made `Space` replace finished words with more frequent completions (`cat` became `catch`).
- Added the `EnglishEngineTests` SwiftPM test target (9 tests passing via `swift test`).
- Follow-up: the Xcode app build was not re-run because `xcodebuild` fails to load its plug-ins on this machine until `xcodebuild -runFirstLaunch` is run; the English checklist in `docs/ime-manual-validation.md` still needs a GUI pass.
- Follow-up: English candidates inside Chinese mode are being defined in a separate OpenSpec change.

### LinguaType branding

- Implemented OpenSpec change `rebrand-as-linguatype`. The input method is shown as "LinguaType" (灵译输入法 on Chinese systems) through localized `CFBundleDisplayName` / `CFBundleName`; the Rime schema is named 灵译拼音. Bundle, executable, bundle identifier, defaults domain, and scripts keep `SmartIMEHost`, so the installed input source did not need to be re-added.
- `scripts/branding/make-icons.swift` generates a template menu icon (`LinguaType.tiff`, rounded square with "中" and "A" cut out from real glyph outlines, `TISIconIsTemplate`) and a gradient app icon (`LinguaType.icns`) that replaces the green checkmark placeholder.
- PDF versions of the menu icon showed up as a solid white square in the input menu; system template icons (such as `Ainu.tiff`) are bitmap TIFFs, so the icon is a 16 px + 32 px TIFF.
- Removed the stale user-level copy in `~/Library/Input Methods` (an unused 12:11 build still registered as "SmartIMEHost" with the old icon); only the system-level LinguaType source remains, enabled and selectable.
- Build copies registered with LaunchServices under the same bundle ID made `imklaunchagent` fail to launch LinguaType; `install-host.sh` now unregisters them after installing. Apps that tried to switch to it while it was broken need a relaunch.
- The localized `CFBundleName` also renamed the running process in window lists, so the smoke test's `kCGWindowOwnerName == "SmartIMEHost"` check stopped finding the candidate panel; it now matches windows by the input method's process id. Smoke test 15/15 after the change.

### Selection translation promoted to a feature

- Implemented OpenSpec change `productize-selection-translation`. The direction is detected from the selection (Simplified Chinese → English when Han characters ≥ English words, otherwise English → Simplified Chinese; a 2× weighting was tried first and misrouted "这个feature要deploy到production"). The popup shows 中 → 英 or 英 → 中, and the missing-model message names the pair.
- Settings in the `lab.dcyber.inputmethod.smartime` defaults domain, read on every key: `SelectionTranslationEnabled` and `SelectionTranslationHotkey` (`ctrl+option+t` by default; invalid or modifier-less values fall back).
- `docs/technical-design.md` now allows explicit, user-triggered, asynchronous, on-device actions in the IME while keeping per-keystroke work free of AI, network calls, and long-running tasks.
- Smoke test 15/15, including real replacements in both directions ("你好meetinghellowomen测试he 数据库GitHub" → "Hello meeting hello women test he database GitHub"; "please review the plan" → 请查看计划). 112 `swift test` cases pass.

### Selection translation POC

- Implemented OpenSpec change `add-selection-translation-poc` inside the IME at the user's request (the documented home is the Companion app): select English, press `⌃⌥T`, read the on-device Chinese translation in a popup, `Return` replaces the selection, `Escape` dismisses. Uses Apple's Translation framework (`TranslationSession(installedSource:target:)`, macOS 26, weak-linked so the host still loads on older systems).
- `SelectionTranslationController` (7 tests with a fake translator: replace, escape, other keys, stale results, missing selection, missing model) drives `TranslationPopup`, a wrapping popup styled like the candidate panel.
- Smoke test now selects all text in the test client, checks that `⌃⌥T` opens the popup and `Escape` keeps the text (12/12 pass). Its model check first deadlocked by blocking the main thread on a semaphore while `LanguageAvailability` replied on the main actor; it now spins the run loop instead. After the user downloaded the English and Simplified Chinese translation languages, the full smoke test passes 14/14, including a real replacement ("please review the plan" → 请查看计划). The first attempt selected the test client's mostly Chinese text, which the framework returns unchanged, so the test now clears the client and types a pure English sentence in English mode before translating. Direct framework calls take about 100–200 ms per sentence.
- 100 `swift test` cases pass.

### Chinese glosses for English candidates

- Implemented OpenSpec change `add-english-candidate-glosses`. English word candidates in both modes show a short Chinese gloss after the word (`deployed 部署`, `Kubernetes 容器编排`, `negotiate 商议，谈判`); translation candidates show none. `Candidate` gained an optional `annotation`, drawn by the panel in 12 pt secondary text and truncated to 12 characters.
- `en-zh.tsv` (64,145 entries) is generated by `scripts/english/build-glosses.py` from ECDICT (MIT, pinned commit `bc015ed2`, SHA-256 verified). ECDICT's first sense is often not the common one and its `pos` share field is empty for all top-30k words, so the generator picks the part-of-speech line with the most senses, prefers function-word roles, keeps at most two short senses, uses only exact lowercase entries (so "gets" does not become the acronym GETS), borrows a lemma's gloss for inflection notes, falls back to `[计]` computing senses, and skips the 2,000 most common words.
- `supplement.txt` became `display<TAB>gloss` with hand-written workplace glosses (202 entries, now including deploy, review, ticket, download, password); they override ECDICT and extend to regular inflections of word-like terms (`deploying` → 部署), but not to acronyms (`AI` + `d` must not gloss "aid").
- Release benchmark: the glossary adds about 20 ms to the one-time load; per-keystroke latency is unchanged (p50 ≈ 0.05 ms, max ≈ 1.4 ms). Smoke test 10/10; 93 `swift test` cases pass.

### rime-ice Chinese dictionary

- Implemented OpenSpec change `adopt-rime-ice-dictionary`. The default schema is now `smartime_pinyin`, whose dictionary imports rime-ice's `8105`, `base`, `ext`, and `others` tables (about 890,000 entries); `luna_pinyin` remains as a fallback schema.
- The tables (GPL-3.0, 28 MB) are fetched at build time from pinned commit `3aea6d3694` with SHA-256 checks, cached under `build/rime-data/`, and assembled into `build/rime-data/shared`; they are not committed. Verified that a corrupted cache file is re-downloaded and that a checksum mismatch fails the build.
- `install-host.sh` precompiles the tables with `rime_deployer --build` (about 4 s; `smartime_pinyin.table.bin` is 28 MB). In the deploy run the table was written at 13:10:15 and the host started at 13:10:16, so the first keystroke did not wait for a Rime deploy.
- Real-librime comparison: 云原生, 内卷, 复盘 now come first (`luna_pinyin` gave 晕原声, 内眷, 覆盘). The smoke test passes 10/10 on the new dictionary.
- Known: words learned under `luna_pinyin` do not carry over; the first build needs network access.

### English candidates while typing and a larger lexicon

- Implemented OpenSpec change `improve-mixed-english-candidates`. Translations of the first Chinese candidate now appear for unfinished or abbreviated pinyin (`shujuk`, `sjk`, `huiy` → database / meeting), and for 4+ letter non-pinyin input the best common English completion is promoted to position 2 (`gith` → 1.个 2.GitHub; `Space` still commits Chinese).
- The word list grew from 30,000 to 100,000 wordfreq words. The profanity filter now also drops compounds by stem (with an allowlist for names such as Yamashita and words such as snigger). A project-authored `supplement.txt` (182 terms) adds technical and office vocabulary with display casing (GitHub, iOS, Kubernetes, JSON, TypeScript, OKR); common words that collide with brand names (Teams, Excel, Swift, Mr) were left out.
- The long tail collided with pinyin (`dep` became an exact English word, `shuj` offered romanized names), so Chinese mode only uses common words (rank < 30,000) plus the supplement, allowing rarer words only for 5+ letter non-pinyin input.
- Verified with real librime (`kube` → Kubernetes at position 2, `json` → JSON first, `dep` keeps 得票 first) and with the smoke test, which gained a `gith` + 2 → `GitHub` check: 10/10 pass. 85 `swift test` cases pass.

### Smoke test moved off TextEdit

- Incident: the TextEdit-based smoke test assumed its new document was the front one and read or closed "the front document". While the user was using TextEdit, their typing landed in the test document, cleanup closed their saved document, and every run had also left an autosaved `Untitled N.rtf` in the user's iCloud TextEdit folder. The leftover files (Untitled 2–7) were moved to the Trash with the user's approval.
- Replaced `scripts/ime/e2e-textedit.swift` with `scripts/ime/e2e/`: a throwaway `SmartIMETestClient.app` (one text view, publishes committed and marked text to a temporary directory) and a `SmartIMEDriver` that waits for 5 idle seconds, posts keys only to the client from a private event source, aborts on real key presses or focus loss, and adds a marked-text check for `good`. Built by `scripts/ime/build-e2e.sh`, run by `dev-cycle.sh`. Result: 9/9 pass.
- Not yet exercised: the abort paths (real key press, focus loss) have not been triggered in a real run.

### Raw input as preedit for non-pinyin input

- librime segments non-pinyin input into syllable fragments, so typing `good` in Chinese mode showed "go o d" inline and in the panel header. `EnglishAugmentedChineseEngine` now shows the raw input as the composition text when the input is all lowercase letters, cannot be segmented into pinyin, and has no converted Chinese part yet. Pinyin keeps librime's segmentation ("shu ju ku").
- Verified against real librime: `good` → "good", `github` → "github", `zg` → "zg", `shujuku` → "shu ju ku". 3 new tests; 72 `swift test` cases pass.

### Candidate panel visual refinements

- Softer highlight (accent tint with accent text instead of a solid accent fill; text lightened in dark mode for contrast), capsule 英/译 tags, and a Chinese-mode header showing the Rime preedit with up/down chevrons when more pages exist. `CompositionState` gained `isLastCandidatePage`, filled from `RimeMenu.is_last_page`.
- The user reviewed before/after renders in light and dark before deployment. `scripts/ime/dev-cycle.sh` then passed 8/8 in TextEdit; Chinese panels grew by the 21 pt header (e.g. `nihao` 107×211 pt), English mode is unchanged (85×233 pt). 69 `swift test` cases pass.

### Deploy and smoke test without sudo

- Every deploy needed the user to type a sudo password because the system-level bundle is `root:wheel`, and a user-level install alone is not launched on this machine.
- Added `scripts/ime/enable-dev-install.sh` (one-time sudo) to make the installed bundle owned by the developer account, and taught `install-host.sh --system` to update it without sudo when writable (it still fails fast with instructions otherwise). Rejected a passwordless sudoers rule because the script lives in a user-writable repository.
- Added `scripts/ime/dev-cycle.sh` (build, install, smoke test). The smoke test now posts a notification and waits 3 seconds before taking over the keyboard, and exits non-zero on any failed check.

### Candidate panel hugs its content

- The panel still looked fixed-size: a 150 pt minimum width made almost every Chinese list the same width with empty space on the right. Removed the minimum so the width follows the longest row, and tightened paddings (row height 26 pt instead of 28 pt). Added `testShortListsHugTheirContentWidth`; 61 `swift test` cases pass.

### Candidate panel wired and verified in TextEdit

- Re-wired the host-drawn `CandidatePanel` (OpenSpec `add-custom-candidate-panel`), replacing the fixed-height `IMKCandidates` panel that left empty rows under short lists. The panel height now fits its rows (3 new `CandidateListViewTests`; 60 `swift test` cases pass).
- Fixed Escape inserting the pinyin: `composedString` returned nil for an empty composition, so `updateComposition()` never cleared the client's marked text and the client later committed it. It now returns an empty string.
- Added `scripts/ime/e2e-textedit.swift`, which drives a fresh TextEdit document with synthetic events. Result on this build: 8/8 checks pass (Space → 你好, number key → translation "meeting", `hello` + Space, `women` + Return, Escape cancels, number key on a Chinese candidate, Shift → English `he` + Space, click on row 1 → 数据库). Measured live panel heights: 181 pt (6 rows), 208 pt (7 rows), 253 pt (9 rows).
- Deployment findings: a user-level install alone was never launched by `imklaunchagent` (`status=-50`), so the system-level install stays required. Deleting the system bundle while it ran, plus restarting `imklaunchagent`, left open apps with invalid IMK endpoints until they were relaunched.
- Pending: visual review of the live panel by the user (no screen-capture permission for automated screenshots).

### Text commit and Shift toggle fixes

- Root cause of "Space or a number key clears the composition but inserts nothing": `IMEInputController.commit` cast the client to `NSTextInputClient`. InputMethodKit's client proxies (`_IPMDServerClientWrapperModern`, `_IMKXPCCompatibilityDOProxyInterposerModern`, and the legacy variants) conform only to `IMKTextInput` (checked with the Objective-C runtime), so the cast always failed and committed text was dropped since the first Chinese input loop. `commit` now inserts through `IMKTextInput`, as Squirrel does.
- The `Shift` mode toggle fired on any Shift release, including Shift+letter and Cmd+Shift shortcuts, which silently switched to English mode. `ShiftToggleDetector` now toggles only on a standalone Shift tap; covered by 7 tests in the new `IMEHostCoreTests` target.
- While diagnosing, the host-drawn candidate panel from `add-custom-candidate-panel` was unwired; the host keeps using `IMKCandidates` until the panel is verified in a real client.
- Verified: the user confirmed basic input works in a real client after this build was deployed.
- Lesson: earlier changes were only unit-tested; any change to the IMK host layer must be checked end to end in a real app before hand-off.

### English candidates in Chinese mode

- Implemented OpenSpec change `add-english-candidates-in-chinese-mode`. `EnglishAugmentedChineseEngine` wraps `RimeBridgeEngine` and merges two kinds of English candidates into the Chinese list: English words from `EnglishLexicon` (`hello`, `deploy`, `gith` → github) and up to two translations of the first Chinese candidate from a new CC-CEDICT-based `ChineseEnglishDictionary` (`shujuku` → 数据库 … database).
- Placement: an exact English word goes first only when the input is not valid pinyin (`PinyinSyllableSegmenter`); otherwise English follows the Rime page (translations, then words). At most nine entries, deduplicated, first page only, inputs of three or more `[a-z]` letters.
- `CompositionState` gained `candidatePageIndex` (from `RimeMenu.page_no`) and `CandidateSource` gained `englishTranslation`.
- `zh-en.tsv` has 88,595 entries (2.3 MB) generated by `scripts/english/build-translations.py` from CC-CEDICT 2026-09-26. Release-build load time is ~55 ms once per process (the word list takes ~11 ms).
- Tests: 38 `swift test` cases pass, including 23 decorator scenarios against a fake engine. A probe against real `librime` with the repository's minimal data produced the expected lists (e.g. `huiyi` → 会议 … meeting, conference; `women` → 我们 … we, us, women).
- Known gaps: glosses follow CC-CEDICT order (部署 → dispose before deploy, 密码 → cipher), pinyin abbreviations are not translated, and there is no user translation table yet. The GUI checklist still needs a manual pass.

### Install script enable step

- `scripts/ime/install-host.sh` crashed with "Unexpectedly found nil" when the input source was installed but not yet enabled: the enable snippet called `TISCreateInputSourceList(filter, false)`, which only returns enabled sources. It now looks up all installed sources before calling `TISEnableInputSource`, and the verification snippet reports a missing source instead of crashing.
- After running `xcodebuild -runFirstLaunch`, `scripts/ime/build-host.sh` built the host and both `~/Library/Input Methods` and `sudo ... --system` installs were refreshed. TIS reports the source as enabled and selectable.
- Note: this machine has both a user and a system install with the same bundle ID. A stale system copy shadowed the user install until it was reinstalled; keep both in sync or uninstall one.

## 2026-03-20

### Space / Return not confirming candidates

- Root cause: Under InputMethodKit, `NSEvent` for Space (keyCode 49) can arrive with empty `characters` / `charactersIgnoringModifiers`. `RimeKeyTranslator` then returned `nil`, so `process_key` was never called; `handle(_:client:)` still returned `true` because `lastKnownState` still had composition text, so the key was swallowed and Rime never saw Space (first candidate / confirm).
- Fix: Map virtual key 49 explicitly to X11 keysym `0x20` (`XK_space`) in `RimeKeyTranslator.specialKeycode` so Space always reaches `librime`. Return was already mapped via keyCodes 36 and 76.

### Basic English Mode and Completion

- Added `EnglishInputEngine` protocol to `SharedModels`.
- Implemented `BasicEnglishEngine` in `packages/english-engine` with word buffering and prefix-based completion.
- Added a 1000+ word dictionary resource to `EnglishEngine` for completions.
- Updated `IMEInputController` to support `Shift` key toggling between Chinese and English modes.
- Extended `IMEInputController` event routing to use the active engine based on the current mode.
- Integrated English completion candidates into the `IMKCandidates` panel.
- Verified that `SmartIMEHost` builds successfully with the new English engine and mode-switching logic.
- Updated the manual validation checklist to include end-to-end English mode verification steps.

## 2026-03-15

### Bootstrap

- Created the local project workspace.
- Added project-level instructions in `AGENTS.md`.
- Added local brief and technical design documents.
- Linked the local workspace to the Notion project page, design document, and task database.
- Initialized the local Git repository on `main`.
- Added project Git workflow rules and agent entry files.
- Created the GitHub repository and pushed `main` to `origin`.
- Installed OpenSpec in the repository and enabled multi-agent workflow files.
- Added a project rule that new features must go through OpenSpec before implementation.
- Created the first OpenSpec change, `init-ime-shell`, for the IME host bootstrap milestone.
- Added initial IME host shell source files, shared session models, and bootstrap documentation.
- Configured the machine to use the full Xcode toolchain and accepted the Xcode license.
- Verified `swift build` now succeeds for the current Swift package targets after fixing the optional `IMKServer` return type in `IMEHostServer`.
- Added a generated Xcode project and a real `SmartIMEHost` macOS app target wired to InputMethodKit.
- Verified `xcodebuild -project macos-smart-ime.xcodeproj -scheme SmartIMEHost -configuration Debug build` succeeds.
- Added the `add-rime-bridge` OpenSpec change and completed its planning artifacts before implementation.
- Installed local Homebrew `librime` and added the first `packages/rime-bridge` wrapper around the minimum runtime and session APIs.
- Replaced placeholder Chinese composition handling in `IMEHostCore` with bridge-backed updates and commit routing.
- Documented the local `librime` data dependency used by the first bridge milestone.
- Moved the minimal runtime Rime data into `third_party/librime-data/minimal` so the repository no longer depends on an untracked `third_party/librime-src` checkout.
- Added repository-owned IME build/install/uninstall scripts and a manual validation checklist for the current Chinese input path.
- Verified `scripts/ime/build-host.sh` produces `build/ime-host/SmartIMEHost.app` and `scripts/ime/install-host.sh` installs the app into `~/Library/Input Methods/SmartIMEHost.app`.
- The remaining manual validation step is enabling `SmartIMEHost` in System Settings and checking live Chinese input in a GUI text client.
- Updated the IME app bundle metadata to register as a visible macOS input source by adding `ComponentInputModeDict`, `TISIntendedLanguage`, and `LSUIElement`, and by removing the older background-only app configuration.
- Rebuilt and reinstalled `SmartIMEHost`, then refreshed `TextInputMenuAgent` and `System Settings` so macOS can rescan the updated input source metadata.
- Confirmed through `TISCreateInputSourceList` that macOS still was not recognizing the earlier bundle as a text input source.
- Identified the deeper packaging issue: the previous build/install flow was copying a Debug-style app whose executable depended on `@rpath/SmartIMEHost.debug.dylib` and whose bundle resources were not properly sealed for installation.
- Updated the build/install workflow to produce a Release-style bundle, ad-hoc sign it, and normalize ownership for system-wide installs.
- Added a bundle icon and `tsInputMethodIconFileKey`, and changed the registration shape from a mode-based input method to a selectable `TISTypeKeyboardInputMethodWithoutModes` input source, which matched the working third-party reference input method on this machine.
- Verified the final registered source is `lab.dcyber.inputmethod.smartime` with `ENABLED=1` and `SELECTABLE=1`, then removed the duplicate user-level install so only `/Library/Input Methods/SmartIMEHost.app` remains.
- Started the next OpenSpec change, `add-basic-chinese-candidate-interactions`, and added the first host-side cancel behavior so `Escape` clears active Chinese composition cleanly.
- Fixed the IME host event-return contract after review: `Escape` is now handled before sending the event to `librime`, and the host returns `true` whenever a composition update or commit is produced so raw keystrokes do not leak through to the client.
- Added the `fix-ime-switcher-visibility` OpenSpec change after finding that `SmartIMEHost` could register in System Settings while still failing to appear in the menu bar switcher and keyboard-cycle path.
- Tightened the IME bundle display metadata with `CFBundleDisplayName`, localized `InfoPlist.strings`, and explicit `tsInputMethodLanguageKey` so the installed bundle more closely matches a working third-party input method's UI-facing shape.
- Extended the install workflow to repair malformed `AppleEnabledInputSources` keyboard-input-method entries for the logged-in user, de-duplicate the `SmartIMEHost` entry, and re-enable the source after registration.
- Expanded the manual validation checklist so switcher visibility and keyboard-cycle visibility are validated separately from System Settings visibility.
- Identified the root cause of the menu bar switcher visibility issue: the install script was replacing the app bundle on disk while a stale SmartIMEHost process was still running, leaving a zombie process with a broken IMKServer connection. The system could detect the input source but could not communicate with it, causing selection attempts to fail silently and fall back to another input method.
- Fixed the install script to kill any running SmartIMEHost process before replacing the bundle, wait for clean exit, and also restart `TextInputSwitcher` alongside `TextInputMenuAgent` and `SystemUIServer`.
- Added a post-install verification step that confirms SmartIMEHost is enabled and selectable via the TIS API.
- Added resilience to `AppDelegate`: if `IMKServer` fails to start (returns nil), the process now exits after 1 second so the system can relaunch it cleanly instead of leaving a zombie.
- Removed the redundant `InputMethodServerDelegateClass` from Info.plist (the controller class is sufficient).
- Verified all 4 enabled keyboard input sources (ABC, Pinyin, hallelujah, SmartIMEHost) can be selected and round-tripped via `TISSelectInputSource` without fallback.
- User confirmed the switcher-visibility issue is now resolved and no blocking issue remains for this milestone.
- This session did not rerun `sudo scripts/ime/install-host.sh --system` because the command requires an interactive sudo password.
- Created the `complete-chinese-input-loop` OpenSpec change to close the remaining gap between registered input-source visibility and a real Chinese typing loop.
- Updated `IMEInputController` to keep inline composition and an explicit `IMKCandidates` panel in sync, hide candidate UI on commit/cancel/deactivation, and commit candidate-panel selections back into the focused client.
- Rebuilt `SmartIMEHost` successfully after the candidate-loop changes; importing `InputMethodKit` with `@preconcurrency` was required so the legacy IMK candidate APIs would compile cleanly under Swift 6.
- The remaining milestone gap is now explicit: this repository state still needs a real GUI validation pass in TextEdit or another normal macOS text client to confirm `nihao` shows visible candidates and that `Space`, number-key selection, and `Escape` all behave correctly end to end.
- Updated the Rime session bootstrap to force simplified Chinese output by default for the bundled `luna_pinyin` schema instead of the schema's traditional-first default presentation.
- Added explicit host-side candidate navigation and selection wiring so `Up Arrow`, `Down Arrow`, and number keys drive the current `librime` candidate selection state and keep the visible `IMKCandidates` highlight in sync.
- Rebuilt `SmartIMEHost` successfully after the simplified-output and candidate-selection fixes; GUI validation is still required to confirm the fixes behave correctly in a real macOS text client.
- Fixed a re-entrant candidate-panel synchronization bug: updating the visible `IMKCandidates` selection could call back into `candidateSelectionChanged(_:)` and recursively resync the panel, which could leave the input-source UI spinning or unresponsive during live typing.
- Cleaned up the install script's `TISEnableInputSource` verification snippet so the post-install step no longer emits a misleading forced-cast warning.

## 2026-10-05 — English UI

- Switched all user-facing text to English: input menu, settings window, clipboard panel, screenshot overlay and toasts, translation/AI popups and chip, learning-data page, alerts, AI rewrite prompts, and the screenshot file name (`Screenshot …`).
- Removed `zh-Hans.lproj/InfoPlist.strings`, so the input source is named LinguaType everywhere. `Info.plist` still declares `zh-Hans` as the input mode language.
- Candidate row tags are now `EN`/`TR`; translation badges are `EN → ZH`/`ZH → EN`.
- Left as-is on purpose: Chinese lexicons, test fixtures, Chinese output of the Explain action, and `LearningInsights` word lists.

## 2026-10-06 — Clipboard auto-prune

- Clipboard retention now defaults to 7 days (was 30; 1/7/30/90 still selectable). Existing explicit choices are kept.
- Settings › Clipboard › "Keep for" is now a stepper (1–365 days) instead of a fixed 1/7/30/90 picker.
- Age pruning also runs hourly from the pasteboard poll, not only on new copies, so an idle history still expires. Pinned entries are exempt.

## 2026-10-06 — README install section

- Split the README install steps into release-zip and from-source paths, and documented re-granting Accessibility and Screen Recording after each install (ad-hoc signing).
- `install.command` now ends with an English message.

## 2026-11-30 — No full-width letters on Return

- Removed librime's `full_shape` switch from `smartime_pinyin` and its `Shift+Space` / `Control+Shift+3` toggles and `save_options` entry. A stray `Shift+Space` turned it on, after which Return committed full-width `ｚｉｐ`, which reads as `z i p`.
- Return now always commits the half-width raw input. Checked with a librime probe: `Shift+Space`, `zip`, Return commits `zip`.

## 2026-11-30 — ↓/↑ page flip lands on the adjacent candidate

- librime keeps the in-page position on Page_Down/Page_Up, so ↓ on the last candidate of page 1 highlighted the last candidate of page 2 and skipped four. After a ↓ flip the controller now highlights the new page's first candidate; after a ↑ flip, the previous page's last.
- Checked the librime behavior with a probe (`da`, highlight 5th, Page_Down → page 2, highlight still 5th).

### Expected Usage

- Add a new dated section for each meaningful coding session.
- Record architecture changes, interface changes, and follow-up work.
- Keep this file short and factual.
