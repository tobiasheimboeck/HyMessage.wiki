# HyMessage Documentation

Welcome to the HyMessage documentation! HyMessage is a powerful message formatting library for Hytale server plugins.

## Architecture

HyMessage is a **standalone Hytale mod** that can be used independently or as a dependency for other plugins like HyLib. It consists of three modules:

- **hymessage-api**: Interfaces and Provider (API layer)
- **hymessage-common**: Implementation (common layer)
- **hymessage-plugin**: Hytale plugin (runtime)

**Important:** If you're using [HyLib](https://github.com/tobiasheimboeck/HyLib), you don't need to install the `hymessage-plugin` separately - HyLib includes `hymessage-common` and handles initialization automatically.

## Getting Started

- [Quick Start Guide](Quick-Start)
- [Installation](Installation) - Learn about the architecture and installation options
- [Basic Usage](Basic-Usage)

## Features

- [Formatting Tags](Formatting-Tags)
- [Placeholders](Placeholders)
- [Custom Parsers](Custom-Parsers)
- [API Reference](API-Reference)

## Advanced Topics

- [Integration with HyLib](Integration-with-HyLib)
- [Best Practices](Best-Practices)

## Resources

- [Web UI](https://webui.developertobi.net) - Interactive message preview tool
- [GitHub Repository](https://github.com/tobiasheimboeck/HyMessage)
- [Issue Tracker](https://github.com/tobiasheimboeck/HyMessage/issues)
