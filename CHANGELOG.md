# CHANGELOG — Offline Piper TTS fix (Sherpa-ONNX 2.0.3 → 1.13.8)

## What was wrong (root cause)

Your plugin sends **raw text** to Sherpa and gives Piper only `setDataDir(espeak-ng-data)`.
That design needs the **built-in eSpeak-NG / piper-phonemize frontend**, which exists in sherpa-onnx **1.x**.
Sherpa-ONNX **2.0.0 removed it** (upstream PR #4055, "Remove espeak-ng and piper-phonemize from sherpa-onnx").
In 2.x a Piper model only works if a `lexicon.txt` is supplied; otherwise Sherpa prints
`phoneme_codepoints is empty, no lexicon, and no frontend available` and `Failed to convert text to token IDs`.
Your app loaded the library, models, tokens and espeak data correctly — but the 2.0.3 library simply had no phonemizer left to use them.
Nothing was wrong with your models, assets or copy logic.

## What changed

### Workflow (`build.yml`)
| Change | Why |
|---|---|
| `SHERPA_VERSION` 2.0.3 → **1.13.8**; AAR `sherpa-onnx-static-link-onnxruntime-1.13.8.aar` from `github.com/k2-fsa/sherpa-onnx/releases/download/v1.13.8/` | 1.13.8 is the newest release that still contains the phonemizer. Removes the old 2.0.3 AAR reference. |
| Removed `SHERPA_AAR_BYTES` | The exact byte size of the 1.13.8 AAR could not be verified from public sources, so a made-up number would break the build. Replaced by: size sanity check (>10 MB), `unzip -t` integrity test, sha256 printed in the run summary, and an optional `SHERPA_AAR_SHA256` pin. |
| New **AAR API check** with `javap` | Before the long Gradle build, checks that every Sherpa method the plugin calls really exists in the downloaded AAR. A mismatch fails in seconds with a clear message. |
| New **runner synthesis test** (Python `sherpa-onnx==1.13.8`) | Synthesizes the Hindi and English test sentences with the same models + espeak data that go into the APK. Fails the build if audio is empty. Skipped with a warning only if the pip wheel cannot be installed. It is a Linux proxy, not the phone. |
| Extra pre-build checks | manifest permissions, `voice-bridge-entry.js`, espeak file count, no leftover 2.x references, plugin version marker. |
| Extra post-build checks | all 9 `va-*.js` files, Sherpa Java classes in dex, APK size upper bound, `apksigner verify` and comparison of the signer fingerprint with `rc-debug.keystore`. |
| Everything else kept | Node 20, Java 17, Gradle cache, `npm ci`, tests, `cap add android`, manifest patch, icons, `cap sync`, Java-17 plugin patch, model download + checksum, MainActivity registration, ABI filters `arm64-v8a` + `armeabi-v7a`, `noCompress onnx`, signing key, APK upload. |

### Java plugin (`SherpaTtsPlugin.java`)
| Change | Why |
|---|---|
| Config/API calls **unchanged** (`setDataDir`, raw-text `generate`) | These are the correct 1.x calls; the bug was the library, not the code. |
| Removed `t.lang()`; `numSpeakers()` now by reflection (diagnostics only) | Not verified to exist in 1.13.8; reflection means it can never break compilation. |
| Engine sanity check after creation (`sampleRate() > 0`) | A silently broken engine is reported as `INIT_FAIL` instead of failing later. |
| `runTest()` shared by `selfTest` and new **`selfTestAll()`** | Tests Hindi + English with your exact sentences. `ok` requires samples > 0, sampleRate > 0, duration > 0, peak > 0.01 **and** no phonemizer error in logcat. |
| Logcat is read only from the start of each test (`-T`) | Old messages cannot be mistaken for new ones. Exact phonemizer error strings are reported as `phonemizerErrors`. |
| `speak()` NO_AUDIO message now includes the phonemizer error | You see the reason, not just "no audio". |
| `stop()` during playback no longer reported as GEN_FAIL | Releasing the AudioTrack could throw inside the player loop; that is now treated as an interruption. |
| AudioTrack state check | Clear error if the track cannot initialize. |
| `engines` is a `ConcurrentHashMap` | `status()` runs on the UI thread while loading runs on the worker thread. |
| Model re-copied if the `.onnx` size differs from the APK asset | Safe after an APK update. |
| Hindi test string written with `\u` escapes | Immune to source-file encoding problems. |

## Sherpa version
**sherpa-onnx 1.13.8** (Android AAR, static-linked ONNX Runtime).

## Dependencies
- Removed: `sherpa-onnx-static-link-onnxruntime-2.0.3.aar`
- Added: `sherpa-onnx-static-link-onnxruntime-1.13.8.aar`
- Unchanged: `kotlin-stdlib:1.8.22`, all Capacitor packages (6.2.0 — not touched).
- CI only (not shipped): Python `sherpa-onnx==1.13.8` for the runner test.

## Preserved
Capacitor 6.2.0 and all plugins, speech recognition and text-to-speech plugins, voice bridge and all `va-*.js` files, app ID/package `com.rohanchauhan.tradesjournal`, permissions, launcher icon step, signing key process, model names and folder layout, plugin name `SherpaTts` and the methods `status`, `preload`, `selfTest`, `speak`, `stop`.

## Not changed on purpose
Model names, asset paths, espeak copy marker, AudioTrack streaming design, caching and sentence splitting.

## Later fixes (after the first on-device test)
| Change | Why |
|---|---|
| APK is now signed with `rc-debug.keystore` through a `signingConfigs` block patched into `android/app/build.gradle` | The first runs showed Gradle ignored the keystore copied to `~/.android` and signed with a new random key every build (signer fingerprints differed between runs). Such APKs cannot update each other. The post-build check now compares the APK signer with every key in `rc-debug.keystore`. |
| AudioTrack buffer is now `max(2 x minBuffer, 1 second)` rounded to an even number of bytes | `sampleRate/2` = 11025 bytes is odd; AudioTrack threw `Invalid audio buffer size` as soon as playback started. |

## v4 — smooth, professional playback (after "words, long pause, words" report)
Cause: on the test phone (32-bit, `armeabi-v7a`) one Piper "medium" voice needs almost as long to synthesize as it takes to play (RTF about 0.96, 2 threads). Playback started after the first sentence, then ran out of audio and waited for the next one — pauses and cut-off words. Unclear speech was mostly these cuts.

| Change | Effect |
|---|---|
| **Adaptive pre-buffer** in `SherpaTtsPlugin.java` | Playback starts only when enough audio is ready that the rest can still be produced in time (uses the speed measured on this phone during this reply). Simulated with a fake engine: RTF 0.5 starts after 1.6 s, RTF 0.96 after about 6 s, both with zero stalls; RTF 1.3 starts after 8 s with about 1.3 s of stalls. |
| More CPU threads (4 on 6+ cores, 3 on 4+ cores, else 2) and new `tune()` | `tune()` measures 2/3/4/6 threads on the phone and keeps the fastest. New button **Speed tune** in the Voice Self-check sheet (run it once). Lower RTF = earlier start. |
| Shorter first chunk, shorter later chunks | Speech starts sooner, less waiting. |
| Loudness normalisation, 6 ms fades between chunks, natural pauses after sentences/commas | Even volume, no clicks, easier to follow. |
| Calmer synthesis noise (noise 0.55 / noise-w 0.7, was 0.667 / 0.8), settable with `config()` | Slightly steadier articulation. Judge by ear; `config({reset:true})` restores defaults. |
| Text cleaner (emoji, markdown signs, links, symbols removed, `%` and `&` spoken) | Fewer garbage sounds. Hindi sentences are untouched (tested). |
| Sherpa debug logging off | Less overhead. |
| `speak()` result now has `leadMs`, `rtf`, `threads`, `underruns` | Shown in the Self-check log. |
| `va-piper.js`: Speed tune button, richer log, English voice is also preloaded | JS control flow unchanged (existing 12 mock tests pass). |

Tested by me: the plugin compiles against stub versions of the Android/Capacitor/Sherpa APIs, the cleaner/splitter/pre-buffer maths have unit tests, and a simulation with a fake slow engine covers stop, rapid repeated speak, emoji-only text and Hindi. NOT tested on a real phone or against the real Sherpa AAR: the workflow's `javap` step still checks the real API before the build.

## v5 — branding (launcher icon, opening screen, header logo)
| Where | Image | How |
|---|---|---|
| App drawer / home-screen icon | RC logo (no photo) | Android resources in `native/res/` (all densities, legacy square + round + adaptive foreground, navy background `#010E28`). The workflow copies them into `android/app/src/main/res` after `cap sync`, so they replace the default/generated icon. Adaptive icon: the full framed logo sits at 68% of the canvas so circle / squircle masks do not cut it. |
| First screen when the app opens | "Trades Journals - The Trader's Reflection" | `splash-rc.jpg` shown by an overlay at the top of `index.html` for at least 2.2 s, then it fades out when the app is ready (hard limit 6 s). Also installed as the native launch drawable (`drawable/splash.png`, `drawable-land/splash.png`) for Android 11 and older. |
| Inside the app, next to "Rohan Chauhan Trades Journals" | Photo + RC logo (gold) | `brand-rc.png` (circle crop) replaces the small icon in the header, with a thin gold ring. |
| Web/PWA icons | RC logo | `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` regenerated from the RC logo. `sw.js` cache version v9 -> v10. |
Workflow: new required files, new step "Install RC launcher icon, opening splash screen and header logo" (with checks), APK checks for `splash-rc.jpg` and `brand-rc.png`.
Not verified by me on a phone: how the icon looks under your launcher's mask, and the exact look of the splash on your screen. On Android 12+ the system shows its own short icon splash first; our splash follows it.
Originals are kept in `branding/` (not used by the build).
