<div align="center">

# ⚡ Loki

**Open-source, offline-first AI assistant for Android**

*Local-first. Private by default. Zero telemetry. Internet only when requested.*

[![Platform](https://img.shields.io/badge/platform-Android_10%2B_(API_29%2B)-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3_Expressive-4285F4?logo=android&logoColor=white)](https://developer.android.com/compose)
[![LiteRT-LM](https://img.shields.io/badge/On--Device_LLM-LiteRT--LM-F9AB00)](https://ai.google.dev/edge/litert)
[![Hardware Acceleration](https://img.shields.io/badge/Acceleration-NPU_%7C_GPU_%7C_CPU-FF6F00)](#-on-device-intelligence--hardware-acceleration)
[![Build](https://img.shields.io/badge/build-Gradle_KTS-02303A?logo=gradle&logoColor=white)](#-getting-started)
[![OpenSpec](https://img.shields.io/badge/specs-OpenSpec_Canonical-6C5CE7)](#-openspec--architecture)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](#-contributing)

</div>

---

Loki is a privacy-focused, offline-first voice and chat assistant that runs **entirely on your Android device**. Powered by on-device LLM inference (**LiteRT-LM** with **NPU/GPU/CPU** acceleration) and local speech recognition, Loki understands your natural requests and performs real actions on your phone — phone calls, timers, alarms, media playback, device toggles, contact lookup, and persistent memory — without sending a single byte of voice, text, or personal data to the cloud.

> Invoke Loki hands-free from your lock screen, speak to it naturally via a responsive voice overlay with live audio visualizer, or converse in a modern, Gemini-style Material 3 chat interface. **It works completely in airplane mode.**

---

## ✨ Features (OpenSpec Aligned)

### 🧠 On-Device Intelligence & Hardware Acceleration
- **LiteRT-LM Primary Runtime**: Pure Kotlin on-device LLM inference consuming native LiteRT-LM directly — no cloud servers, no API keys, and no telemetry.
- **Secondary llama.cpp Runtime**: GBNF grammar-constrained execution supported for secondary workflows.
- **Hardware Acceleration Pipeline**: Dynamic backend selection (`AUTOMATIC`, `NPU`, `GPU`, `CPU`) featuring an ordered fallback candidate chain:
  $$\text{NPU (Qualcomm QNN)} \longrightarrow \text{GPU} \longrightarrow \text{CPU}$$
  Includes hardware capability probing, transactional release between attempts, and detailed init diagnostics.
- **Dynamic Context Validation**: Dynamic KV-cache capacity validation and clamping tailored to model bounds.
- **Token-Level Streaming & Native Cancellation**: Real-time token streaming with instant native cancellation (`cancelProcess()`) when interrupted.

### 🗣️ Offline Voice Pipeline & Multimodal Overlay
- **System Assistant Integration**: Registered as an official Android `VoiceInteractionService`, triggerable via system assistant gestures (long-press power / home button) and lock screen.
- **DSP Audio Capture Front-End**: Audio reader requesting `AudioSource.VOICE_RECOGNITION` with hardware-level platform DSP effects (`NoiseSuppressor` and `AcousticEchoCanceler`) attached directly to the audio session (falling back to raw mic if unsupported).
- **Offline Speech Recognition (Whisper)**: On-device speech-to-text with calibrated energy-based Voice Activity Detection (VAD).
- **Multilingual Support**: Auto-detects spoken language per utterance or targets explicit BCP-47 language tags (e.g. Hindi, Spanish, English) across Whisper STT, TTS locale, and system prompt mirroring directives.
- **Gemini-Style Voice Overlay**: Non-intrusive Compose overlay rendering a live 30fps amplitude equalizer visualizer, vector icons, and persistent response text.
- **Attention Start Cue**: Runtime-synthesized, non-speech rising attention tone (~250 ms) played on voice activation.
- **LLM-First Turn Control**: Dynamic turn coordination via the `ask_user` tool for natural, multi-turn voice sessions without premature cut-offs.

### 🔒 Device Lock Access Control & Security
- **Lock-Screen Action Matrix Policy**: Real-time device keyguard evaluation (`LOCKED` vs `UNLOCKED`) via `DeviceLockStateProvider`.
- **Sensitive Tool Gating**: Restricts access to sensitive features (launching arbitrary apps, modifying WiFi/Bluetooth settings, searching past conversations, or accessing long-term memory) when the device is locked, presenting contextual unlock guidance (e.g., *"Please unlock your phone to open YouTube"*).
- **Public Utility Whitelist**: Permitted tools on the lock screen include flashlight toggling, setting timers, alarms, querying battery/time status, and placing confirmed calls.

### 🛡️ Destructive Action Safety & Confirmation Resolver
- **Two-Step Action Confirmation**: High-impact or irreversible actions (e.g., placing outgoing calls) declare `requiresConfirmation = true` and provide a concrete repeat-back summary.
- **Chat Confirmation**: Interactive in-chat confirmation card allowing the user to approve or cancel with a single tap.
- **Voice Confirmation Resolver**: Model-driven, grammar-constrained mini-inference classifier (`ConfirmationResolver`) that evaluates spoken replies across any phrasing or language (*"yes"*, *"sure"*, *"haan call karo"*, *"no"*, *"cancel"*, *"nahi"*) into `CONFIRMED`, `DECLINED`, or `UNKNOWN` — zero regex or brittle keyword matching.
- **Contact Disambiguation & Privacy Protection**: Resolves ambiguous contact names by name only, and speaks/renders only masked phone suffixes (e.g., *"ending in 95"*) to keep raw phone numbers private.

### 💾 Persistent Long-Term Memory & History Search
- **Durable On-Device Memory Store**: Private, synchronized JSON store for user facts and preferences that survives app restarts.
- **Scoped Visibility**: Memories tagged with `GLOBAL`, `VOICE`, or `CHAT` scopes — keeping voice interactions fast and action-oriented while allowing chat to be conversational and contextual.
- **Dynamic Character Budget**: Memories injected into system prompts under a strictly budgeted cap to prevent context window overflow.
- **"What Loki Remembers" Screen**: Dedicated UI in the navigation drawer to view, manually create, edit, individually delete, or clear all stored memories.
- **History Retrieval Tools**: `remember_fact` to persist facts from conversation turns, and `search_chat_history` to retrieve snippets from prior conversations on demand.

### 🛠️ 17 Built-in On-Device Android Tools
Loki executes actions directly on the device using structured, schema-validated tool calling with on-demand runtime permissions:

| Category | Tools | Description |
|---|---|---|
| **Calls & Contacts** | `lookup_contact`<br>`call_contact`<br>`dial_number` | Search contacts by name, initiate confirmed voice calls, or open the dialer with pre-filled numbers. |
| **Hardware & Utilities** | `toggle_flashlight`<br>`get_battery_status`<br>`get_current_time`<br>`get_ram_usage` | Toggle the torch via CameraManager, check battery level/charging status, read system time, and inspect RAM usage. |
| **Timers & Alarms** | `set_timer`<br>`set_alarm` | Create countdown timers and alarms using native Android system clock intents. |
| **Media Playback** | `media_control` | Control playback on active media sessions (Play, Pause, Next, Previous). |
| **System Settings** | `get_wifi_state`<br>`get_bluetooth_state`<br>`open_wifi_settings`<br>`open_bluetooth_settings` | Read radio states without prompts, or open system setting panels for user adjustment. |
| **Apps & Launcher** | `open_app` | Resolve installed packages and launch applications by common name. |
| **Memory & History** | `remember_fact`<br>`search_chat_history` | Store user facts and query historical conversation turns offline. |
| **Turn Coordination** | `ask_user` | Voice-mode turn control tool for multi-turn conversational input. |

### 🎨 Modern Gemini-Style Chat Surface & App Shell
- **Material 3 Expressive Design**: Edge-to-edge layout with Dynamic Color (Material You) on Android 12+ (API 31+) and custom brand palette fallback for Android 10–11.
- **Bubble-less Markdown Stream**: Clean, modern chat stream with rich Markdown, code blocks, copy actions, blinking cursor, and animated thinking indicators.
- **Expandable Tool Cards**: Interactive UI cards showing executed tools, input parameters, execution status, and structured outputs.
- **Floating Pill Composer**: Auto-expanding text input with IME `adjustResize` support and a morphing Send / Mic / Stop button.
- **Time-Aware Home Greeting**: Personalized greeting (*"Good morning"*, *"Good afternoon"*, *"Good evening"*) with quick prompt suggestion chips.
- **Navigation Drawer & Recents**: Switch between conversations, start a new chat, view model status, and access Settings, Memory, and Playground.

### 🧪 Agent Playground & Model Library
- **Interactive Agent Playground**: Developer and power-user screen for fine-tuning temperature (0.0–2.0), top-K (1–100), top-P (0.0–1.0), seed, max output tokens, KV capacity, and backend engine overrides.
- **Response Behavior Presets**: One-tap presets (`Fast`, `Balanced`, `Precise`) that automatically map hyperparameters for optimal inference.
- **Model Library**: Complete lifecycle management (`NOT_DOWNLOADED` → `DOWNLOADING` → `DOWNLOADED` → `LOADED`) with SHA-256 integrity checks, atomic manifest persistence, bundled catalog, and manual `.litertlm` / `.gguf` file import.

### 📊 Turn Observability & Diagnostics
- **Structured Turn Logging**: `TurnLogger` tags every conversation turn with a unique UUID under logcat tag `LokiTurn`.
- **Latency & Stage Breakdown**: Step-by-step performance metrics across audio capture, VAD, STT, LLM time-to-first-token, generation tokens-per-second, tool execution, and TTS.
- **Debug-Only Inspection**: Detailed prompt inspection enabled strictly in debug builds (`BuildConfig.DEBUG`) — release builds strip prompt contents to maintain absolute privacy.

---

## 🏗️ Architecture

Loki is built with modular Gradle modules adhering to clean architecture and strict separation of concerns:

```
Loki/
├── app/                          Application entry, MainActivity, Hilt DI wiring, navigation
├── core/
│   ├── assistant/                Android VoiceInteractionService & VoiceInteractionSession
│   ├── conversation/             ConversationManager, session scoping, prompt assembly
│   │   ├── memory/               Durable JSON memory store & dynamic character budget cap
│   │   ├── confirmation/         Grammar-constrained ConfirmationResolver
│   │   └── observability/        TurnLogger, per-turn UUIDs, pipeline latency metrics
│   ├── llm/                      LlmEngine abstraction, LiteRT-LM (primary), llama.cpp (secondary)
│   │   └── backend/              NPU (Qualcomm QNN) → GPU → CPU candidate fallback chain
│   ├── models/                   Model library: catalog, download manager, SHA-256 validation
│   ├── sound/                    Runtime synthesized attention cue tone generator
│   ├── theme/                    Material 3 Expressive tokens, Dynamic Color (API 31+), typography
│   ├── tools/                    ToolRegistry, permission gating, LockScreenActionMatrixPolicy
│   │   └── local/                17 built-in on-device tools (100% offline actions)
│   ├── ui/                       Jetpack Compose UI: chat surface, composer, drawer, settings, playground
│   └── voice/                    Voice pipeline: AudioFrontEnd (DSP NoiseSuppressor/AEC), VAD, Whisper STT, TTS
└── openspec/                     OpenSpec specifications, change archives, and roadmap
```

### End-to-End Pipeline

```
 ┌──────────────────────┐         ┌────────────────────────────────────────────────────────┐
 │   Input Triggers     │         │                   ConversationManager                  │
 │ ──────────────────── │         │ ────────────────────────────────────────────────────── │
 │ • Floating Composer  │ text    │  • Modality Prompt Assembly (Voice vs Chat)            │
 │ • Voice Mic Button   │───────▶ │  • Memory Retrieval (Scoped, Character Budget)         │
 │ • Assistant Gesture  │ audio   │  • Capability-Driven Tool Policy Intersection          │
 │ • Lock Screen Keyguard│        │  • TurnLogger Observability (UUID, Pipeline Latency)    │
 └──────────────────────┘         └───────────────────────────┬────────────────────────────┘
            │                                                 │
   [AudioFrontEnd DSP]                                        ▼
   (NoiseSuppressor/AEC)                         ┌──────────────────────────┐
            │                                    │        LLM Engine        │
    [Whisper Offline STT]                        │ ──────────────────────── │
                                                 │ • LiteRT-LM (Primary)    │
                                                 │ • Backend Fallback Chain:│
                                                 │   NPU ──▶ GPU ──▶ CPU    │
                                                 │ • llama.cpp (Secondary)  │
                                                 └────────────┬─────────────┘
                                                              │
                                     ┌────────────────────────┴────────────────────────┐
                                     │                                                 │
                                 streaming text                                    tool calls
                                     │                                                 │
                                     ▼                                                 ▼
                       ┌───────────────────────────┐                     ┌───────────────────────────┐
                       │       Output Surface      │                     │       ToolRegistry        │
                       │ ───────────────────────── │                     │ ───────────────────────── │
                       │ • Markdown Stream (Chat)  │                     │ • LockScreenActionMatrix  │
                       │ • Animated Equalizer (UI) │                     │ • Permission Gating       │
                       │ • Offline TTS (Voice)     │ ◀─── tool results   │ • ConfirmationResolver    │
                       └───────────────────────────┘                     │ • 17 Local Device Tools   │
                                                                         └───────────────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites

- Android Studio (Ladybug / Meerkat or newer)
- Android SDK 35 (compileSdk 35, minSdk 29)
- Physical Android device or emulator running **Android 10 (API 29)+**
  *(Note: Material You Dynamic Color requires Android 12+ / API 31+; NPU acceleration requires compatible Qualcomm hardware).*

### Build & Run

```bash
git clone git@github.com:aryany9/Loki.git
cd Loki
./gradlew :app:installDebug
```

Or open the project in Android Studio and click **Run** (`Shift + F10`).

### Model Setup

1. Launch Loki — the setup wizard guides you through model provisioning.
2. Download a recommended model from the bundled catalog or import an existing `.litertlm` / `.gguf` file from your device storage.
3. Grant requested tool permissions (Contacts, Alarms, Phone) on demand.

### Default Assistant Configuration (Lock Screen Voice Invocation)

To use Loki hands-free and invoke it over the lock screen:
1. Open **System Settings** → **Apps** → **Default Apps** → **Digital assistant app**.
2. Select **Loki**.
3. Long-press your power button or swipe from the navigation corner to activate Loki's voice overlay anytime!

For step-by-step device validation instructions, see [`docs/SPIKE_1_VALIDATION.md`](docs/SPIKE_1_VALIDATION.md).

---

## 🗺️ OpenSpec Roadmap

Loki's evolution is driven and documented through canonical [OpenSpec specifications](openspec/specs/) and tracked in [`openspec/ROADMAP.md`](openspec/ROADMAP.md):

### ✅ Implemented Capabilities
- [x] **LiteRT-LM Engine**: Pure Kotlin inference, dynamic KV capacity, native cancellation
- [x] **Multi-Backend Acceleration**: NPU (Qualcomm QNN) → GPU → CPU candidate fallback chain
- [x] **DSP Audio Capture Front-End**: `VOICE_RECOGNITION` input with native `NoiseSuppressor` and `AcousticEchoCanceler`
- [x] **Offline Speech Pipeline**: Whisper STT, calibrated energy VAD, TTS, runtime-synthesized attention cue tone
- [x] **Multilingual Voice**: Auto-detection & explicit BCP-47 targeting across STT, TTS, and prompt mirroring
- [x] **17 Local Android Tools**: Calls, contacts, flashlight, battery, RAM, timers, alarms, media, settings, memory, history
- [x] **Security & Access Control**: `LockScreenActionMatrixPolicy` gating sensitive tools while keyguard is active
- [x] **Action Safety & Confirmation**: Two-step gating with grammar-constrained LLM `ConfirmationResolver`
- [x] **State-Scoped Contact Disambiguation**: Resolves ambiguous contacts by name; masked number repeat-backs
- [x] **Persistent Long-Term Memory**: Scoped JSON store (`GLOBAL`, `VOICE`, `CHAT`) with budget capping & dedicated management UI
- [x] **Modality-Scoped Conversation**: Spoken concise voice mode vs rich Markdown chat mode
- [x] **Gemini-Style UI & Shell**: Dynamic Color, bubble-less messages, floating pill composer, live equalizer, drawer recents
- [x] **Agent Playground**: Interactive tuning for temperature, top-K, top-P, seed, tokens, backend, and presets
- [x] **Model Library**: Manifest management, SHA-256 integrity checks, custom artifact imports
- [x] **Turn Observability**: `TurnLogger` with UUID tracking, per-stage latency timings, and debug prompt inspection

### 📋 Open Backlog
- [ ] Model-switcher dropdown directly inside the chat top bar
- [ ] Conversation rename UI inside the drawer
- [ ] Conversation retention cap & export options
- [ ] Online tools for optional web-dependent queries (hybrid search mode)
- [ ] Continuous voice barge-in commit window gated on `tts.isSpeaking`
- [ ] Silero on-device neural model for enhanced VAD

---

## 📚 Documentation & Specifications

| Document | Description |
|---|---|
| [`openspec/specs/`](openspec/specs/) | Canonical OpenSpec requirement specifications for all 33 capabilities |
| [`openspec/ROADMAP.md`](openspec/ROADMAP.md) | OpenSpec roadmap, archived changes, and open backlog items |
| [`docs/loki-assistant-openspec-context.md`](docs/loki-assistant-openspec-context.md) | Architectural decision context and source-of-truth requirements |
| [`docs/architecture_decision_voice_vs_chat_scoping.md`](docs/architecture_decision_voice_vs_chat_scoping.md) | Architectural rationale for voice vs chat modality scoping |
| [`docs/CAPABILITY_SCOPED_PROMPTING.md`](docs/CAPABILITY_SCOPED_PROMPTING.md) | Capability-driven and modality-scoped prompt assembly |
| [`docs/MODEL_LIBRARY.md`](docs/MODEL_LIBRARY.md) | Model lifecycle, manifest specification & SHA-256 validation |
| [`docs/Loki_LiteRT_LM_From_Scratch_Implementation.md`](docs/Loki_LiteRT_LM_From_Scratch_Implementation.md) | LiteRT-LM runtime implementation deep dive |
| [`docs/SPIKE_1_VALIDATION.md`](docs/SPIKE_1_VALIDATION.md) | Device validation guide for Assistant sessions |
| [`docs/SPIKE_2_VALIDATION.md`](docs/SPIKE_2_VALIDATION.md) | Device validation guide for Audio and VAD |
| [`docs/SPIKE_3_VALIDATION.md`](docs/SPIKE_3_VALIDATION.md) | Device validation guide for LLM inference & tools |

---

## 🤝 Contributing

Contributions are welcome! Loki is built for the community to advance private, offline-first personal AI on mobile devices.

1. Fork the repository
2. Review the relevant capability specification in [`openspec/specs/`](openspec/specs/) before making changes
3. Create a feature branch (`git checkout -b feature/my-feature`)
4. Commit your changes and open a Pull Request

---

<div align="center">

**Built with ⚡ for a private, offline AI future**

</div>
