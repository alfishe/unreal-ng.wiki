# ZX-Spectrum Emulator Project

This document outlines the development roadmap and TODO list for the ZX-Spectrum Emulator.

## Current Status (Features Already Implemented)

*   **Core Emulation:**
    *   [x] Basic emulation for 48k, 128k, Pentagon 128k, and 512k models.
*   **Sound Emulation:**
    *   [x] AY8910/12 sound chip emulation, including Turbosound support (high-quality sound rendering via ayumi DSP + DC rejection filter)

## Near-Term Goals / Finishing Up (Unfinished Features)

These are features currently in development and nearing completion.

*   **Beta Disk Interface (TR-DOS):**
    *   [ ] Finalize full track read/write operations. (Currently ~90% complete)
    *   [ ] Implement "force interrupt" functionality.
*   **Disk Image Support (TRD, SCL):**
    *   [x] Read-only support for TRD and SCL disk images.
    *   [ ] Write support for TRD and SCL
    *   [ ] Read support for FDI / UDI
    *   [ ] Write support for FDI / UDI
    *   [ ] Read support for .scp (flux transition) format. No write planned.
*   **Tape Emulation:**
    *   [x] Read-only support for tape images.
    *   [ ] Implement tape write functionality.
    *   [ ] Add support for compressed tape formats.
*   **Debugger API:**
    *   [x] Methods for creating/deleting breakpoints (memory access, execution, port I/O).
    *   [x] CPU step-by-step execution.
    *   [ ] Implement **frame step** (step to the beginning of the next frame or an equivalent t-state offset within the current frame).
    *   [ ] Implement **run until interrupt** (stop at the interrupt handler entry or immediately after it).

---

## Development Roadmap

This roadmap outlines the major phases and features planned for the emulator.

### Phase 1: Core Feature Completion & Stability
*Goal: Finalize essential features and ensure a stable core emulation experience.*
*   Complete Beta Disk Interface (TR-DOS) functionality.
*   Implement full Tape Emulation (read/write, compressed formats).
*   Finalize Debugger API core features (frame step, run until interrupt).

### Phase 2: Core Enhancements & Automation
*Goal: Expand core capabilities with multi-instance support and scripting.*
*   Implement multi-instance support within a single process.
*   Develop instance synchronization (cycle-accurate).
*   Integrate automation/scripting (Lua, Python, REST API + Websockets).

### Phase 3: User Interface & Peripherals
*Goal: Provide user-friendly interfaces and support for common peripherals.*
*   Develop a cross-platform GUI (Qt 6).
*   Implement platform-specific GUI integrations (macOS, iOS, Android, Unreal/Unity plugins).
*   Add support for essential peripherals (RTC, Kempston Mouse, Game Controllers).

### Phase 4: Advanced Disk & Clone Support
*Goal: Broaden compatibility with more disk formats, HDD controllers, and ZX clones.*
*   Extend disk image support (3DOS, FDI, UDI, SCP; read/write).
*   Implement write support for all previously read-only disk formats.
*   Add HDD controller emulation.
*   Integrate with GreasleWeasel and KryoFlux.
*   Implement emulation for popular ZX clones (ATM, Profi, ZX Next, ZX Evolution).

### Phase 5: Advanced Debugging & Analysis
*Goal: Provide powerful debugging and analysis tools for developers and enthusiasts.*
*   Develop GDB/LLDB compatible debugging interface.
*   Create a VS Code debugger interface.
*   Implement a configurable execution analyzer.

---

## TODO List

### Generic / Core Engine
*   **Multi-Instance Support:**
    *   [ ] Support multiple emulator instances in one process (each with its own video/audio buffer, I/O).
        *   [ ] Global message center for system-wide notifications.
        *   [ ] Message center per emulator instance.
*   **Instance Synchronization:**
    *   [ ] Synchronize instances with cycle-accurate precision (e.g., for video walls).
*   **Automation & Scripting:**
    *   [x] CLI via telnet.
    *   [ ] Lua 5.4.7 integration.
    *   [ ] Python 3 integration.
    *   [ ] REST API.
    *   [ ] WebSocket API.

### GUI (Graphical User Interface)
*   **Cross-Platform:**
    *   [ ] Qt 6 based GUI.
*   **Platform Specific:**
    *   [ ] Native macOS interface.
    *   [ ] Native iOS interface.
    *   [ ] Native Android interface.
    *   [ ] Unreal Engine plugin.
    *   [ ] Unity Engine plugin.

### Disk System
*   **Disk Formats & Interfaces:**
    *   [ ] 3DOS support.
    *   [ ] FDI image format support (read/write).
    *   [ ] UDI image format support (read/write).
    *   [ ] SCP (SuperCard Pro) image format support (read/write).
    *   [ ] Implement write support for all currently read-only disk formats (e.g., TRD, SCL if not covered by BDI completion).
*   **HDD Support:**
    *   [ ] Emulation of common HDD controllers for ZX Spectrum.
*   **Hardware Integration:**
    *   [ ] Integration with GreasleWeasel (for real floppy disk access).
    *   [ ] Integration with KryoFlux (for real floppy disk access).

### Peripherals
*   [ ] Real-Time Clock (RTC) emulation.
*   [ ] Kempston Mouse emulation.
*   [ ] Generic Game Controller support (mapped to Interface 1 / Kempston Joystick in the emulated system).

### Clone Support
*   [ ] ATM.
*   [ ] Profi.
*   [ ] ZX Next.
*   [ ] ZX Evolution:
    *   [ ] BaseConf.
    *   [ ] TSConf.

### Debugger Enhancements
*   **External Debugger Interfaces:**
    *   [ ] GDB / LLDB compatible remote debugging interface (exposing Z80 state, custom chip registers, memory).
    *   [ ] VS Code debugger extension/interface.

### Execution Analyzer
*   [ ] Configurable execution/performance analyzer.
    *   (Define metrics: instruction counts, memory access patterns, timing, etc.)

---

**Legend:**
*   `[x]` - Completed Task
*   `[ ]` - Incomplete Task

*(This document will be updated as the project progresses.)*