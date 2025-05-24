# Unreal-NG: High-Performance ZX Spectrum Emulator

Unreal-NG is a complete re-engineering of the popular Unreal Speccy emulator, designed for accuracy, performance, and modern development practices. It provides a robust platform for running and debugging ZX Spectrum software across multiple platforms.

## 🌟 Key Features

### 🎮 Core Emulation
- Cycle-accurate Z80 CPU emulation
- Memory paging and bank switching
- Accurate timing and interrupt handling
- Support for multiple ZX Spectrum models:
  - ZX Spectrum 48K
  - ZX Spectrum 128K
  - Pentagon 128K/512K
  - ZX Spectrum +2 (partial)
  - ZX Spectrum +3 (partial)
- Planned future support:
  - ZX Evolution: BaseConf and TS-Conf
  - ATM Turbo
  - Profi
  - Scorpion ZS-256/512
  - ZX Next
  - Configurable CPU clock speeds (3.5MHz, 7MHz, 14MHz, 28MHz)


### 🖥️ Video & Audio
- Accurate ULA timing emulation
- Multiple display modes (standard, timex, etc.)
- Configurable color palettes (partial support)
- AY-3-8912 precise sound chip emulation with ayumi DSP integrated and DC rejection filter
- Beeper sound emulation
- Tape loading sounds
- Planned future support:
  - Information overlay
  - CRT shader support
  - Other video post-processing effects
  - Sound post-processing, probably as VST server (will allow to use professional compressors and effect plugins)

### 🛠️ Advanced Debugging
- Built-in debugger with:
  - Breakpoints (memory, execution, I/O)
  - Memory inspection/editing
  - Disassembler
  - Register inspection
  - Execution tracing
- Save states
- Realtime memory monitoring / changed regions
- Screen capture functionality

## 🎛️ Supported Peripherals

### Storage Devices
- Tape interface (read-only for now)
- Beta Disk Interface (in progress)
- Various disk image formats:
  - TRD
  - SCL
- Planned future support:
  - IDE interface for hard disk emulation
  - More disk image formats
    - FDI
    - UDI
    - SCP (and other flux transitions capture from GreaseWeasle and KryoFLux devices)


### Input Devices
- Planned future support:
  - Kempston joystick
  - Sinclair joystick
  - Cursor joystick
  - Kempston mouse


### Sound & Music
- Beeper
- AY-3-8910/12
- TurboSound (dual AY chips)
- Planned future support:
  - General Sound
  - Covox
  - ZX-Next triple AY

## 🤖 Automation & Scripting

Unreal-NG provides a comprehensive automation framework designed for both testing and advanced integration scenarios. The emulator's automation capabilities make it an ideal platform for:
- Software runtime analysis and debugging
- Dynamic breakpoint management and conditional execution
- Automated testing and quality assurance
- Integration with IDEs and development tools
- AI/LLM-assisted development and testing
- Performance profiling and optimization
- Automated gameplay and bot development
- Educational/reverse engineering tools and interactive learning environments

### Lua Scripting
- Full Lua 5.4+ integration for high-performance scripting
- Direct access to emulator internals and hardware state
- Event-driven programming model with hooks for key emulation events
- Memory and register manipulation
- Peripheral emulation and control
- Real-time debugging capabilities
- Seamless integration with existing Lua libraries
- Ideal for rapid prototyping and automation tasks

### Web API
- RESTful API for remote control and monitoring
- WebSocket support for real-time bidirectional communication
- JSON-RPC 2.0 protocol for structured remote procedure calls
- Cross-platform compatibility with any HTTP client
- Secure authentication and access control
- Swagger/OpenAPI documentation
- Perfect for web-based frontends and remote management
- Enables integration with cloud services and distributed systems

### Command Line Interface (CLI)
- Interactive shell with command history and completion (partially done)
- Remote control via telnet protocol (TCP) using any clientL
  - Windows telnet
  - Linux telnet
  - Putty
  - etc.
- Full emulator instances control:
  - Start/Stop/Pause/Resume
  - CPU step / frame step / until interrupt handler
  - Real-time emulator state inspection
  - Breakpoint management
  - Register and memory manipulation

### Python Integration
- Comprehensive Python API
- Memory inspection and modification
- CPU state control
- Peripheral emulation
- Test automation framework

### Debugging Features
- Step-by-step execution
- Breakpoint conditions
- Memory access monitoring
- CPU state inspection
- Disassembly view

## 📋 Requirements

### Build Dependencies
- CMake v3.16 or newer
- C++17 compatible compiler (GCC 8+, Clang 7+, MSVC 2019+)
- Qt 6.x (with 5.x compatibility) for GUI components
- Python 3.6+ (for scripting support)
- Google Test (included as submodule)
- Google Benchmark (included as submodule)

## 🏃‍♂️ Running the Emulator

### Basic Usage
```bash
# Start the emulator with GUI
./unreal-ng

# Start in headless mode
./unreal-ng --headless

# Load a ROM file
./unreal-ng /path/to/rom.rom

# Load a tape image
./unreal-ng /path/to/tape.tap
```

## 📚 Documentation

For detailed documentation, please visit our [Wiki](https://github.com/alfishe/unreal-ng/wiki).

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guidelines](CONTRIBUTING.md) for details.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Original Unreal Speccy team
- ZX Spectrum community
- All contributors and testers
