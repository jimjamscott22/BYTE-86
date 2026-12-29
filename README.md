# 🖥️ BYTE-86

> Vintage hardware. Modern intelligence. Questionable sarcasm.

**BYTE-86** is a retro-inspired AI desktop companion for Windows that brings the personality and aesthetics of 1980s and 1990s personal computers into the modern era.

Designed to resemble a miniature beige computer with an animated phosphor CRT display, BYTE-86 aims to combine local large language models, synthesized speech, persistent memory, system monitoring, and an interactive personality into a single desktop experience.

## 🚧 Project Status

**Early development — design and architecture phase.**

Features described below represent the planned functionality of the application.

## ✨ Planned Features

### Retro Desktop Experience

- Borderless, draggable vintage computer enclosure
- Animated CRT facial expressions
- Green, amber, and white phosphor themes
- Configurable scanlines, screen glow, and curvature
- Simulated BIOS and POST startup sequences
- Interactive hardware buttons and activity LEDs
- Retro sound effects and screensavers
- Windows system tray integration

### Artificial Intelligence

- Local LLM inference through Ollama
- Alternative inference through LM Studio
- Streaming conversational responses
- Configurable AI personality
- Persistent conversation history
- Long-term memory
- Optional cloud inference providers

### Voice Interaction

- Classic robotic speech synthesis
- Multiple selectable voice profiles
- Offline text-to-speech
- Push-to-talk microphone input
- Local speech recognition
- Audio-synchronized facial animations
- Adjustable pitch, speed, and volume
- Retro audio processing effects

### System Awareness

- CPU, GPU, and memory utilization
- GPU temperature and VRAM monitoring
- Disk space and system uptime
- Configurable proactive announcements
- Git repository and development activity
- Docker container monitoring
- Raspberry Pi and home lab service monitoring

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Platform | Windows 11 |
| Language | C# |
| Desktop Framework | .NET / WPF |
| Architecture | MVVM |
| Graphics | WPF / SkiaSharp |
| LLM Inference | Ollama / LM Studio |
| Default Model | Qwen3 8B |
| Text-to-Speech | eSpeak NG / SAPI / Piper |
| Speech Recognition | Whisper.cpp |
| Audio Processing | NAudio |
| Local Storage | SQLite |
| Hardware Monitoring | Windows APIs / NVIDIA NVML |
| Testing | xUnit |

## 🧠 Architecture

BYTE-86 is designed around a modular, provider-based architecture that allows inference engines, speech synthesizers, recognition engines, and external integrations to be replaced independently.

```mermaid
flowchart TD
    A[BYTE-86 Desktop Interface] <--> B[Companion Engine]
    B <--> C[LLM Provider]
    B <--> D[Memory Service]
    B <--> E[System Telemetry]
    B <--> F[External Integrations]
    G[Microphone] --> H[Speech Recognition]
    H --> B
    B --> I[Speech Synthesis]
    I --> J[Retro Audio Processing]
    J --> K[Speakers]
    J --> A
    C <--> L[Ollama / LM Studio]
    D <--> M[SQLite]
```

## 📁 Proposed Project Structure

```text
BYTE-86/
├── src/
│   ├── Byte86.Desktop/
│   ├── Byte86.Core/
│   ├── Byte86.Inference/
│   ├── Byte86.Audio/
│   ├── Byte86.Memory/
│   ├── Byte86.Telemetry/
│   └── Byte86.Integrations/
├── tests/
├── assets/
│   ├── sprites/
│   ├── sounds/
│   ├── themes/
│   └── fonts/
├── docs/
├── scripts/
├── BYTE-86.sln
├── AGENTS.md
├── README.md
└── LICENSE
```

## 🚀 Getting Started

Installation instructions will be expanded as the application progresses toward its first release.

### Planned Development Prerequisites

- Windows 11 x64
- .NET SDK
- Visual Studio or VS Code
- Git
- Ollama
- eSpeak NG
- Optional NVIDIA GPU for accelerated local inference

### Prepare the Local AI Backend

Install [Ollama](https://ollama.com/) and download the recommended starter model:

```powershell
ollama pull qwen3:8b
```

Test the model:

```powershell
ollama run qwen3:8b
```

The application will communicate with Ollama through its local API:

```text
http://localhost:11434
```

Alternative models and inference providers will be configurable through BYTE-86's BIOS-inspired settings interface.

## 🗺️ Development Roadmap

### Phase 1 — Bring It to Life

- [ ] Scaffold the WPF solution
- [ ] Create the retro computer enclosure
- [ ] Implement CRT graphics and animations
- [ ] Add window dragging and resizing
- [ ] Implement system tray functionality

### Phase 2 — Give It a Brain and Voice

- [ ] Implement the Ollama inference provider
- [ ] Add streaming conversational responses
- [ ] Integrate eSpeak NG
- [ ] Synchronize audio and facial animations
- [ ] Create BIOS-inspired settings

### Phase 3 — Make It a Companion

- [ ] Implement persistent SQLite memory
- [ ] Add configurable personality profiles
- [ ] Integrate local speech recognition
- [ ] Implement proactive announcements
- [ ] Add privacy controls and quiet hours

### Phase 4 — Expand Its Capabilities

- [ ] Implement hardware telemetry
- [ ] Add Git and GitHub integrations
- [ ] Add Docker and home lab monitoring
- [ ] Introduce additional computer skins
- [ ] Introduce additional voice profiles
- [ ] Package a Windows installer

## 🎭 Personality

BYTE-86 is intended to be more than a traditional assistant. Its personality draws inspiration from vintage computers, science-fiction machines, and the playful relationship between humans and technology.

Example interactions:

> "Good morning, administrator. All systems operational. Coffee status unknown."

> "Your GPU temperature is increasing. I assume this is intentional."

> "Another Git repository? Fascinating. Shall we finish this one?"

Personality traits, speech frequency, humor, and verbosity will be configurable.

## 🔒 Privacy and Security

BYTE-86 follows a local-first design philosophy.

- Local inference is the default.
- Cloud services are optional and explicitly enabled.
- Microphone access is user-controlled.
- Conversation history is stored locally.
- Users can inspect and delete stored memories.
- System integrations are read-only by default.
- External actions require explicit authorization.
- Credentials must not be stored in plaintext.

The goal is to provide an intelligent desktop companion without requiring a subscription or sacrificing user control.

## 🎯 Project Goals

BYTE-86 serves as both a practical desktop utility and an exploration of:

- Local artificial intelligence
- Desktop application development
- Human-computer interaction
- Audio synthesis and signal processing
- Modular software architecture
- System monitoring
- Retro computing aesthetics
- Privacy-focused software design

## 🤝 Contributing

Contributions, feature suggestions, bug reports, and retro computer design ideas are welcome as the project evolves.

## 📚 Related Technologies

- [Ollama](https://ollama.com/)
- [LM Studio](https://lmstudio.ai/)
- [.NET](https://dotnet.microsoft.com/)
- [WPF](https://github.com/dotnet/wpf)
- [eSpeak NG](https://github.com/espeak-ng/espeak-ng)
- [Piper](https://github.com/OHF-Voice/piper1-gpl)
- [Whisper.cpp](https://github.com/ggml-org/whisper.cpp)
- [NAudio](https://github.com/naudio/NAudio)
- [SQLite](https://sqlite.org/)

## 📄 License

The original BYTE-86 application code is intended to be released under the MIT License. Third-party libraries, models, voices, and assets remain subject to their respective licenses.

---

**BYTE-86 — Because computers used to have character. Let's give them some again.**

```text
BYTE-86 BIOS v1.0
Initializing memory........ OK
Loading personality........ OK
Initializing sarcasm....... OK
Connecting neural engine... PENDING

READY.
> _
```
