---
title: Voice Mode Architecture
created: 2026-04-10
updated: 2026-05-31
type: concept
tags: [voice, stt, tts, architecture, provider-registry, ssh-pulseaudio]
sources: [tools/voice_mode.py, tools/tts_tool.py, tools/transcription_tools.py, agent/voice/, cli.py]
---

> **v2026.5.7 increment**:
>
> - **xAI Custom Voices — voice cloning** (@alt-glitch, #18776). Source `tools/tts_tool.py:861` `_generate_xai_tts` + line 875 `voice_id = str(xai_config.get("voice_id", DEFAULT_XAI_VOICE_ID))`, sitting alongside ElevenLabs / MiniMax / Mistral TTS.
> - **`video_analyze` tool** (@alt-glitch, #19301). Native video understanding on multimodal models such as Gemini. Source `tools/vision_tools.py:915` `async def video_analyze_tool`, with the name at line 1123, on a par with line 759 `vision_analyze`.
> - **TUI voice push-to-talk parity restored** (salvage #16189, #20897).

# Voice Mode Architecture

## Overview

Hermes supports push-to-talk voice interaction: the user presses a key to record → STT converts speech to text → the LLM processes it → TTS speaks the reply aloud. The entire chain runs inside the CLI and depends on optional audio libraries. **v2026.5.7+ also supports video understanding** (`video_analyze`) and **voice cloning** (xAI Custom Voices).

## Dependencies

```bash
pip install sounddevice numpy   # or
pip install hermes-agent[voice]
```

Audio libraries are **lazily loaded on demand**; not installing them does not affect text mode. In environments without audio devices (SSH, Docker, WSL), they are automatically detected and disabled.

> WSL improvement (v0.12.0, 081f936): when `sd.query_devices()` returns an empty list but the `PULSE_SERVER` env is set, audio is still judged to be available (previously it was disabled outright, so users running WSL + PulseAudio could not use voice).

## Flow

```text
User presses Ctrl+B to start recording
    ↓
sounddevice captures audio → temporary WAV file
    ↓
Press Ctrl+B again to stop recording
    ↓
STT speech-to-text (5 Providers to choose from):
  - local: faster-whisper (local, no API key needed, default)
  - groq: Whisper via Groq (free quota)
  - openai: Whisper via OpenAI
  - mistral: Voxtral Transcribe via Mistral
  - xai: Grok STT via xAI
    ↓
The transcribed text is sent to the LLM as the user message
    ↓
LLM replies (a concise instruction is auto-injected: "respond concisely, 2-3 sentences max")
    ↓
TTS speaks the reply aloud (10 built-in Providers + a custom command Provider):
  - edge (Edge TTS)
  - elevenlabs (streaming, plays as it generates)
  - openai (OpenAI TTS)
  - gemini (Google Gemini TTS)
  - xai (xAI TTS)
  - minimax (MiniMax TTS)
  - mistral (Mistral TTS)
  - neutts (self-hosted)
  - kittentts (local CPU)
  - piper (local neural TTS)
```

## STT Configuration

```yaml
# config.yaml
stt:
  provider: local   # local | groq | openai | mistral | xai
  model: base       # faster-whisper model size (base ~150MB, auto-downloaded on first use)
```

When no provider is explicitly specified, it is auto-detected in the order `local > groq > openai > xai` (`mistral` is temporarily skipped because the `mistralai` PyPI package was quarantined on 2026-05-12).

```bash
# .env
GROQ_API_KEY=...              # Groq Whisper (free)
VOICE_TOOLS_OPENAI_KEY=...    # OpenAI Whisper
MISTRAL_API_KEY=...           # Mistral Voxtral Transcribe
XAI_API_KEY=...               # xAI Grok STT
```

## TTS Configuration

TTS provider selection and voice settings are managed through `tools/tts_tool.py`, which supports ElevenLabs streaming playback — the LLM generates one sentence and plays it immediately, without waiting for the complete reply.

### TTS Provider Matrix (switched to a registry as of v0.12.0)

v0.12.0 introduced the `tts.providers.<name>` plugin registry (PR #17843, closes #8508). All TTS providers are now registered through the same ABC.

| Provider | Source |
|----------|------|
| ElevenLabs | Original — streaming |
| OpenAI | Original |
| **Google Gemini TTS** | v0.10.0, Gemini API |
| **xAI TTS** | v0.10.0, xAI Responses API |
| **KittenTTS (local)** | v0.10.0+, CPU, no GPU and no API key |
| **Piper (local)** (v0.12.0) | The first native local TTS to land through the new registry (PR #17885) |
| **xAI Custom Voices** (v0.13.0) | TTS provider + **voice cloning** support (@alt-glitch, PR #18776) |
| **xAI TTS speech-tag pauses** (post-v0.14.0) | opt-in, makes SSML-style pause tags work |

These providers can also be accessed uniformly through the Nous Tool Gateway (no need to bring your own API key).

### TTS Provider Registry + Piper (v0.12.0+)

`tools/tts_tool.py:203,349,1475-1607` introduces a **pluggable TTS provider registry** (the `tts.providers.<name>` config namespace) and adds **Piper** as a native local TTS provider:

- Fully local, no network and no API key
- 5000-character output cap (`tools/tts_tool.py:203`)
- Registered as a builtin (`tools/tts_tool.py:349`)

### xAI Custom Voices — Voice Cloning (v0.13.0+)

`tools/tts_tool.py:73,196,969-991` (`DEFAULT_XAI_VOICE_ID` at line 986): xAI Custom Voices joins as a TTS provider, supporting generation that **clones any voice sample**. Subscribers can upload a voice sample and reuse it.

### STT Provider Expansion (v2026.4.18+)

| Provider | Description |
|----------|------|
| `edge` | Edge TTS |
| `elevenlabs` | ElevenLabs, supports streaming playback |
| `openai` | OpenAI TTS |
| `gemini` | Google Gemini TTS (via the Gemini API) |
| `xai` | xAI TTS |
| `minimax` | MiniMax TTS (default model `speech-02`, supports GroupId) |
| `mistral` | Mistral TTS |
| `neutts` | NeuTTS (self-hosted) |
| `kittentts` | KittenTTS, runs locally on CPU, no GPU and no API key needed; default model `KittenML/kitten-tts-nano-0.8-int8` (25MB), default voice `Jasper` |
| `piper` | **Piper (new in v2026-05-15+)**, a fast local neural TTS from the Home Assistant project (OHF-Voice/piper1-gpl), supports 44 languages, zero API key |

Some cloud providers can also be accessed uniformly through the Nous Tool Gateway (no need to bring your own API key).

### Piper Local TTS (v2026-05-15+)

`piper` is added as a native built-in provider (closes #8508 / #17885), on a par with `edge`/`neutts`/`kittentts`, and can be installed in one click via `hermes tools`:

- Lazily imports via `_import_piper()`
- A module-level voice cache keyed by `(model_path, use_cuda)` — switching voices does not invalidate the old cache
- `_resolve_piper_voice_path()` accepts an absolute `.onnx` path or a voice name (auto-downloaded on first use via `python -m piper.download_voices`)
- The voice cache lives at `~/.hermes/cache/piper-voices/` (profile-aware)
- Optional `SynthesisConfig` parameters: `length_scale`, `noise_scale`, `noise_w_scale`, `volume`, `normalize_audio`, `use_cuda`
- The WAV output is converted via ffmpeg (consistent with neutts/kittentts); when ffmpeg is present, Telegram voice bubbles are supported

### Command-type Provider Registry (v2026-05-15+)

The `tts.providers.<name>` registry (#17843) lets users wire in any local/external TTS CLI without adding engine-specific Python code:

```yaml
tts:
  provider: piper-en
  providers:
    piper-en:
      type: command
      command: 'piper -m ~/model.onnx -f {output_path} < {input_path}'
      output_format: wav
```

- Placeholders: `{input_path}`, `{text_path}`, `{output_path}`, `{format}`, `{voice}`, `{model}`, `{speed}`; `{{` / `}}` denote literal braces
- When `command:` is set, `type: command` is the default
- **Built-in provider names always take precedence** — entries such as `tts.providers.openai` cannot shadow a native built-in provider

### STT Providers (5)

`tools/transcription_tools.py` provides 5 STT providers:

| Provider | Description |
|----------|------|
| `local` | faster-whisper running locally, the default, no API key needed, auto-downloads the model |
| `groq` | Groq Whisper API (free quota), requires `GROQ_API_KEY` |
| `openai` | OpenAI Whisper API, requires `VOICE_TOOLS_OPENAI_KEY` |
| `mistral` | Mistral Voxtral Transcribe API, requires `MISTRAL_API_KEY` (temporarily disabled because the `mistralai` package was quarantined on 2026-05-12) |
| `xai` | xAI Grok STT API, requires `XAI_API_KEY`, supports ITN (Inverse Text Normalization) + optional diarization, 21 languages |

## Voice Mode Special Behaviors

- When the LLM receives voice input, the system automatically injects a prefix instruction requesting a short reply
- This prefix is used only for the API call and is **not persisted to the session history** (the original transcribed text is saved via the `persist_user_message` parameter)
- In continuous voice mode, a persistent error (such as 429) causes an automatic stop, preventing an error → recording → error infinite loop

## TUI Voice Mode (v2026.4.30+)

The VAD loop + TTS + crash forensics are all implemented to parity inside the Ink-based TUI (previously only the classic CLI supported push-to-talk). Under `hermes --tui`, Ctrl+B behaves the same as in the classic CLI. The vision cache now uses `HERMES_HOME` rather than cwd (PR #17719), avoiding repeated model downloads across different project directories.

## Related Pages

- [[cli-architecture]] — voice mode integration in the CLI
- [[auxiliary-client-architecture]] — STT/TTS use the auxiliary model configuration

## Key Source

| File | Responsibility |
|------|------|
| `tools/voice_mode.py` (1018 lines) | Recording, STT dispatch, audio playback |
| `tools/tts_tool.py` (2225 lines) | TTS provider routing (10 built-in + command-type custom), streaming playback |
| `tools/transcription_tools.py` (921 lines) | Unified STT provider interface |
| `cli.py` | Push-to-talk key binding (Ctrl+B) |

## 2026-05-31 Increment — Allow Voice over SSH (probe PulseAudio / PipeWire socket)

`fix(voice): allow /voice over SSH when a sound server is reachable` (`d4e7b2fc1`, #35719):

**Problem**: previously an SSH session would **hard-fail** voice mode, refusing it merely because `SSH_*` env vars were present. But in reality many users' workflows are:

- The host runs PulseAudio / PipeWire;
- They enter hermes over SSH but route ffplay/aplay/pw-play directly to the host audio via X11/audio forwarding or a local socket.

Under such a setup, voice mode should be able to work.

**Fix**: after SSH detection, **continue probing** the default sound-server sockets:

- `PULSE_SERVER` (unix path mode)
- `PULSE_RUNTIME_PATH/native` (the default PulseAudio runtime dir)
- the PipeWire socket (`XDG_RUNTIME_DIR/pipewire-*`)

If any one is reachable → allow voice mode; if none are reachable → keep the original fail (with a friendly error message indicating which sockets were probed).
