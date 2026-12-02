# Prompt: Build the iOS port of "Emotion-Aware AI" on Apple Intelligence

Paste everything below the line into Claude Code (or Cursor/Xcode agent) in an empty Xcode project directory. Assumed: Swift 6, Xcode 26, iOS 26 minimum deployment target, SwiftUI, SwiftData. Bump the Foundation Models / Speech API details if you build on a newer SDK.

---

## Role

You are a senior iOS engineer. Build a native iOS app, **Emotion-Aware AI**, a fully on-device, offline, emotion-aware conversational assistant. It is the iOS counterpart of an existing Android app (Compose + Hilt + Room + MediaPipe + llama.cpp via JNI). **Apple Intelligence (Foundation Models framework, `import FoundationModels`) is the ONLY language model in the app and is used for every language task**: chat replies, memory extraction, mood/emotion tagging, diary summaries, goal suggestions, weekly insights, conversation summarisation and evaluation scoring. Do not add, bundle, download or call any other LLM or ML model: no llama.cpp, MLX, Core ML language models, Ollama, OpenAI/Gemini/Claude or any cloud API, no model picker, no Hugging Face token, no JNI. Everything else uses first-party Apple frameworks only (no SwiftPM dependencies).

Work incrementally. After each milestone: build, run unit tests, fix, commit. Do not stub things and call them done; if something can't be verified on a simulator (TrueDepth camera, Apple Intelligence availability), say so explicitly and put it behind a protocol with a test double (test target only, never shipped).

## Product behaviour (mirror the Android app)

1. **Chat**: streaming assistant replies, message bubbles, per-message feedback (thumbs + reason sheet).
2. **Emotion awareness**: front-camera facial emotion (off at launch; user-toggled) + optional voice tone signal feed into the prompt as context. A small emotion indicator is shown in the UI. Camera analysis is opt-in and rate-limited.
3. **Voice**: speech-to-text input, push-to-talk and continuous "voice mode" overlay with auto-restart and error recovery; spoken replies via TTS.
4. **Long-term memory**: extracted memory fragments (keywords/facts) are stored and injected into later prompts.
5. **Diary, Mood check-ins, Goals, Weekly Insights**: tabs mirroring `DiaryScreen`, `GoalsScreen`, `InsightsScreen`, daily check-in sheet, weekly insight generation from stored data.
6. **Evaluation/telemetry tab**: local-only metrics (latency, tokens/sec estimate, feedback ratio). Metrics stay on-device; there is no Langfuse or any third-party telemetry. Response-quality scoring (the Android `AIEvaluationEngine`) is done by Apple Intelligence itself via guided generation.
7. **Settings**: voice style/rate/pitch, voice backend, privacy notice, data export/delete, premium toggles.
8. **Boot flow**: Splash -> Onboarding/Get Started (permissions + privacy notice) -> Model availability screen (replaces the Android `LlmSetupScreen`) -> Main tab navigation.
9. **Premium**: features free-by-default behind a global kill-switch (`premiumFeaturesGloballyEnabled = true`); StoreKit 2 for offers/purchases wired but non-blocking.

## Architecture (mirror the Android layering, Swift-idiomatic)

- **UI**: SwiftUI, `TabView` with Chat / Diary / Insights / Goals / Evaluation / Settings. `@Observable` view models (no Combine unless needed).
- **Orchestrator**: `ChatViewModel` (`@MainActor @Observable`) owns session state, message list, generation lifecycle (cancellable `Task`), permission-triggered analyzer init, voice-mode state.
- **Managers**: `ConversationManager` (builds context), `ResponseEngine` (streams model output + TTS), `MemoryManager` (repository/preferences helpers), `InsightsGenerator`.
- **Engine boundary**: `protocol LLMEngine { func availability() -> LLMAvailability; func stream(prompt: PromptParts) -> AsyncThrowingStream<String, Error> }` with a single production implementation, `AppleIntelligenceEngine`. A scripted `FakeLLMEngine` exists in the test targets only (unit/UI tests; not compiled into the app). Nothing outside the engine imports `FoundationModels`. Every LLM-backed feature (memory extraction, insights, summaries, scoring) goes through this same engine.
- **Data**: SwiftData `@Model` types: Conversation, Message, DiaryEntry, MemoryFragment, MoodCheckIn, SessionGoal, WeeklyInsight, Evaluation, Feedback, UserPreference. Use `VersionedSchema` + `SchemaMigrationPlan` from day one. A `ConversationRepository` maps models <-> domain structs and owns the "active conversation" preference. DAO-equivalent access goes through repositories, not views.
- **DI**: constructor injection with a small `AppContainer` (no third-party DI framework).
- **Security**: no API keys or tokens exist in this app; any user secrets that arise go in Keychain; `NSFileProtectionComplete` on the store.
- **Concurrency**: Swift 6 strict concurrency on. Detectors publish via `AsyncStream` (latest-value / drop-oldest semantic).

## Apple Intelligence integration (the key difference — get this right)

- Use `SystemLanguageModel.default` and check `availability` before any generation. Handle every unavailable reason (`deviceNotEligible`, `appleIntelligenceNotEnabled`, `modelNotReady`, plus unknown future cases via `@unknown default`) with a dedicated `ModelAvailabilityScreen` (explain, deep-link to Settings where possible, generation is disabled while unavailable; no stub or canned-reply mode). Poll/observe availability on foreground.
- Generation via `LanguageModelSession(instructions:)` and `streamResponse(to:)`; map the snapshot stream to token/delta updates for the UI. Support cancellation.
- **Context window is small (~4K tokens)**. This is the biggest design change versus the Android llama.cpp model. Implement a token budget in `ConversationContext`:
  - Budget order: system instructions > emotion/activity context > long-term memory (top-K relevant fragments) > recent messages (newest first until budget) > current user message.
  - Use a rolling summary of older turns stored in SwiftData; regenerate it with a separate short-lived session when the budget is exceeded.
  - Catch `GenerationError.exceededContextWindowSize` and retry once with a trimmed prompt/new session seeded with the summary.
  - Do not rely on `LanguageModelSession`'s internal transcript for persistence; the app's own store is the source of truth. Create a fresh session per turn (or per short window) seeded from `ConversationContext`.
- **Prompt format**: keep the tag-based sections from the Android app (`[SYSTEM]`, `[LONG-TERM MEMORY]`, `[CONTEXT]`, `[USER]`, `[ASSISTANT]`) so behaviour is comparable. Put `[SYSTEM]` into `instructions`, the rest into the prompt. Keep this format in one file and unit-test it.
- **Ordering invariant (carry over)**: build context BEFORE persisting the current user message, so the turn is never duplicated in `[CONTEXT]` and `[USER]`. Recent messages are fetched newest-first and reversed to chronological order in the repository. Add tests for both.
- Use **guided generation** (`@Generable` + `@Guide`) where the Android app parsed free text: memory-fragment extraction, mood/emotion tagging, weekly insight summaries, goal suggestions. Do not parse JSON by hand.
- Consider a `Tool` (Foundation Models `Tool` protocol) for "recall memory" / "log mood" instead of always stuffing memory into the prompt; behind a feature flag, default off, measure before enabling.
- **Guardrails**: handle `GenerationError.guardrailViolation` and refusals gracefully with an empathetic fallback message. The app discusses emotions; it is not a medical or crisis service. Add a visible disclaimer and a crisis-resources path (region-aware) when self-harm language is detected on-device via keyword/NL classification before calling the model.
- Use `prewarm()` on session creation when the chat screen appears to cut first-token latency.
- Language support: respect the model's supported-languages list; show a notice instead of failing silently.

## Emotion / activity signals

- **Facial emotion**: iOS has no built-in emotion classifier. Recommended: `ARKit` `ARFaceTrackingConfiguration` blendshapes on TrueDepth devices, mapped to the same `Emotion` enum as Android via a pure, unit-tested function (`BlendShapeEmotionMapper`). Fallback for non-TrueDepth devices: AVCaptureSession + Vision `VNDetectFaceLandmarksRequest` with a rule-based landmark-geometry mapper (no trained model, no MediaPipe). Put all of this behind `protocol EmotionDetector`; include a test double. Apple Intelligence text models cannot consume images, so camera signals are reduced to a text description (e.g. "user appears tired, low brightness") that is fed to the model as context.
- **Activity/caption**: Vision body pose (`VNDetectHumanBodyPoseRequest`) -> `ActivityAnalyzer` -> `ActivityCaption`, same overlay concept as Android.
- **Camera is OFF every time the app starts.** The camera session must not start, and no preview, overlay, emotion indicator or activity caption may appear, until the user switches the camera on with a toggle on the chat screen (top bar or toolbar button, with an accessibility label and a clear on/off state). Do not persist the "on" state across launches (always initialise to off); the toggle is per-session. Request camera permission lazily on the first switch-on, not at onboarding. When switched off, or when the app backgrounds, stop the `ARSession`/`AVCaptureSession` immediately, release buffers, and clear the emotion/activity context so stale signals never reach the prompt. Without camera signals the prompt simply omits the emotion/activity lines. Add unit tests: initial camera state is off, toggle on/off starts/stops the detector (via the test double), and background transition stops it.
- Rate-limit internally (config `maxFPS`), publish via `AsyncStream` with latest-only buffering. Do not retain or save camera frames; respect buffer ownership (never hold `CVPixelBuffer`s past the callback).
- **Voice tone**: `AudioToneAnalyzer` equivalent using `AVAudioEngine` taps (pitch/energy features), optional.

## Voice

- STT: Speech framework, prefer the iOS 26 `SpeechAnalyzer`/`SpeechTranscriber` on-device pipeline; fall back to `SFSpeechRecognizer` with `requiresOnDeviceRecognition = true`. Expose recognized text as an `AsyncStream<String>`; the view model forwards it to `sendMessage` and handles continuous-mode restart/error flows. Handle audio session interruptions and route changes.
- TTS: `AVSpeechSynthesizer` with voice profile presets (pitch/rate/style) mirroring `TtsVoiceProfile`. System voices only (including Personal Voice if the user has authorised it); no Piper/Sherpa-ONNX or other neural TTS.
- Configure `AVAudioSession` correctly for simultaneous record + playback (`.playAndRecord`, `.voiceChat`/`.spokenAudio`) and avoid the assistant hearing itself (pause STT while speaking).

## Permissions, privacy, App Store

- `Info.plist` strings: `NSCameraUsageDescription`, `NSMicrophoneUsageDescription`, `NSSpeechRecognitionUsageDescription`; each must be specific and honest.
- Privacy Manifest (`PrivacyInfo.xcprivacy`) with required-reason APIs actually used; no tracking.
- All inference, speech and emotion analysis on-device. State this in the privacy notice dialog (port of `PrivacyNoticeDialog`) and verify it is true: no network calls unless the user enables optional telemetry.
- Include in-app data export (JSON) and "delete all data".
- Facial-emotion processing is sensitive biometric-adjacent data: opt-in, explicit consent screen, off by default, easy to revoke. Check App Store Review Guideline 5.1.x implications and list risks in `docs/APP_STORE_NOTES.md`. Add an "AI-generated content" labelling and a report/feedback path.
- Accessibility: Dynamic Type, VoiceOver labels on every control, Reduce Motion alternative for particle/presence animations, sufficient contrast.

## UI details to port

SplashScreen, GetStartedScreen, ModelAvailabilityScreen, ChatScreen (top bar shows model availability status; camera preview overlay; emotion indicator; activity caption overlay), MessageBubble, VoiceInputButton, VoiceModeOverlay, AgentPresenceAnimation, ParticleTextAnimation (use `Canvas`/`TimelineView`, keep it cheap), AIFeedbackSheet, DailyCheckInSheet, TelemetryDashboard (Swift Charts), Diary/Goals/Insights/Evaluation/Settings. Match the Android theme tokens in one `Theme.swift`; support light/dark.

## Testing (required, not optional)

- Swift Testing / XCTest unit tests for: `ConversationContext.buildPrompt` (tag format, ordering, token-budget trimming), the context-before-save ordering invariant, repository recent-message ordering, `BlendShapeEmotionMapper`, `KeywordExtractor`, memory-fragment ranking, insight aggregation, availability state machine, retry-on-context-overflow behaviour (using `FakeLLMEngine`), STT continuous-mode restart logic.
- Keep `ChatViewModel` dependencies injectable via protocols so tests don't need a device. When you add or remove an init dependency, update every test double.
- UI tests: onboarding -> permissions -> chat send/receive with `FakeLLMEngine` injected via a `-UITestFakeLLM` launch argument (honoured only in DEBUG/test builds).
- CI: GitHub Actions on macOS runner running `xcodebuild test` on a simulator; add fastlane or `xcodebuild archive` + TestFlight upload workflow triggered by `v*.*.*` tags. Document required secrets; never commit keys.

## Deliverables

1. Xcode project (Apple first-party frameworks only; zero third-party dependencies) building clean with zero warnings under Swift 6 strict concurrency.
2. `README.md`: prerequisites (Xcode 26, Apple Intelligence-capable device, how to enable Apple Intelligence), build/run/test commands, architecture map, data-flow diagram (text, voice, camera paths), device-vs-simulator capability matrix.
3. `AGENTS.md` for this new repo in the same style as the Android one (architecture map, conventions, change traps).
4. `docs/ANDROID_PARITY.md`: table of every Android feature -> iOS implementation status (done / partial / not applicable, with reason).
5. `docs/APP_STORE_NOTES.md`: privacy labels, review risks, entitlement/permission rationale.
6. Increment `CFBundleVersion` (build number) on every TestFlight/release build and state its new value in the PR/commit message.

## Process rules

- Plan first: output a milestone plan (M0 skeleton + DI + SwiftData, M1 text chat with `FakeLLMEngine`, M2 Apple Intelligence engine + availability + context budget, M3 memory + guided generation, M4 voice, M5 camera emotion/activity, M6 diary/goals/insights/evaluation, M7 settings/privacy/StoreKit, M8 tests/CI/polish). Wait for no confirmation; proceed milestone by milestone and commit after each.
- Do not invent Foundation Models API names. If unsure of a signature in the installed SDK, read the SDK's `.swiftinterface`/documentation in Xcode or search Apple docs first, and note any assumption in a `// ASSUMPTION:` comment.
- Prefer simple, explicit code over clever abstractions. No force-unwraps outside tests. No `print`; use `os.Logger` with privacy-marked interpolation (never log message content at non-debug levels).
- Report honestly: list what was verified on simulator vs what needs a physical Apple Intelligence device.

## Known risks to surface in your final report

- Apple Intelligence requires supported hardware (iPhone 15 Pro and later, M-series iPad/Mac) with the feature enabled; a large share of devices will be unable to use the core feature. Decide deployment target and listing messaging accordingly.
- ~4K token context: long-term memory quality depends on summarisation and retrieval, not window size.
- Guardrails may refuse emotionally sensitive prompts; behaviour differs from an open llama.cpp model and cannot be tuned. Since it is the only model, there is no fallback model when it refuses or is unavailable.
- No model choice/fine-tuning like the Android LLM picker (`LlmOption`); that whole flow is intentionally removed, and so is any non-Apple fallback. When Apple Intelligence is unavailable the app shows the availability screen and disables generation (no canned-reply stub mode).
- Facial-emotion features carry review and regulatory (biometric/GDPR/DPDP) risk; keep opt-in and local.
