# JARVIS — Legacy Desktop Automation Research

This repository preserves an earlier Windows-focused exploration of **voice automation, desktop control, tool orchestration, memory, browser interaction, and ESP32 integration**.

> **Status:** legacy research/learning repository. It is no longer the primary representation of my autonomous-systems work and is not presented as a production assistant, AGI system, or fully integrated autonomous agent.

## Why this repository remains public

JARVIS documents an earlier stage of my work and the engineering lessons that led to a more disciplined architecture. The useful parts are the concrete automation experiments and the retrospective record of where large agent architectures became difficult to verify.

For my current executive-runtime and autonomous-systems work, see:

**[Universal Brain](https://github.com/VivekVRobo/universal-brain)**

## Concrete implementation

The clearest runnable implementation here is `simple_voice_assistant.py`, a speech/keyword-driven Windows automation utility using speech recognition, text-to-speech, and explicit command mappings.

On Windows, from the repository root in PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r simple_requirements.txt
.\venv\Scripts\python.exe simple_voice_assistant.py
```

A working microphone and text-to-speech device are needed. Speech recognition uses local Whisper with the `base` model; the first transcription may download model weights. The minimal script does not require a cloud LLM API key. Try `what time` first; press Ctrl+C to exit.

Opening applications depends on their availability on Windows. Volume commands additionally require the standalone NirCmd utility on PATH; it is not installed by pip. The current script does not check NirCmd's exit status, so a spoken confirmation alone is not proof that the volume changed.

## Experimental areas

The repository also contains experiments around:

- Python desktop automation and subprocess control;
- speech input and text-to-speech;
- intent and command routing;
- browser and GUI automation;
- SQLite/vector-memory prototypes;
- WebSocket/dashboard experiments;
- ESP32 integration concepts;
- permission, audit, and tool-orchestration ideas.

These modules have different maturity levels and should not be interpreted as one production-tested integrated system.

## What this repository does not claim

- AGI or human-level reasoning;
- production reliability;
- enterprise security certification;
- verified 24/7 deployment;
- complete hardware validation;
- that every documented subsystem is integrated simultaneously.

## Engineering takeaway

This project reinforced a principle that now guides my newer work: **architecture should not outrun evidence**. Small explicit automation paths are often easier to reason about, test, and trust than broad agent claims.

## Historical documentation

- [`HONEST_README.md`](HONEST_README.md) — retrospective on practical vs over-engineered parts
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — broader architecture experiment
- [`GETTING_STARTED.md`](GETTING_STARTED.md) — setup notes
- [`AGI_RESEARCH_PATH.md`](AGI_RESEARCH_PATH.md) — historical research notes, not product claims

## License

MIT — see [`LICENSE`](LICENSE).
