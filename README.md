# Awesome Stream Deck [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

USB HID LCD keypads from Elgato used as programmable control surfaces for streaming, broadcast, and productivity.

Software falls into two stacks that do not mix. Only one USB host can own a deck at a time.

1. **USB HID** — Open the device over USB HID (or Network Dock TCP) and drive keys, images, dials, and brightness yourself. This replaces the official Stream Deck app.
2. **Stream Deck app plugins** — The official Stream Deck app owns the hardware. Your code is a plugin process the app launches and talks to over WebSocket.

## Contents

- [Official](#official)
- [USB HID](#usb-hid)
  - [Protocol](#protocol)
  - [Libraries](#libraries)
  - [Applications](#applications)
- [Companion related](#companion-related)
  - [Companion](#companion)
  - [Related products](#related-products)
- [Stream Deck app plugins](#stream-deck-app-plugins)
  - [Plugin SDKs](#plugin-sdks)
  - [Plugins](#plugins)
- [Hardware and firmware](#hardware-and-firmware)
- [Tools](#tools)
- [Compatible hardware](#compatible-hardware)
- [Community](#community)

## Official

- [Stream Deck HID API](https://docs.elgato.com/streamdeck/hid/) - Official USB HID protocol. Advanced use; Elgato disclaims responsibility for misuse.
- [Stream Deck SDK docs](https://docs.elgato.com/streamdeck/sdk/introduction/getting-started) - Official plugin guide for Node.js 24+ and Stream Deck 7.1+.
- [elgatosf/streamdeck](https://github.com/elgatosf/streamdeck) - Official TypeScript plugin SDK (`@elgato/streamdeck`).
- [elgatosf/cli](https://github.com/elgatosf/cli) - CLI (`@elgato/cli`) for scaffolding, validating, packing, and restarting plugins.
- [elgatosf/streamdeck-plugin-samples](https://github.com/elgatosf/streamdeck-plugin-samples) - Sample plugins for keys, dials, layouts, i18n, and profiles.
- [Elgato Marketplace](https://marketplace.elgato.com) - Official distribution for plugins, icon packs, and profiles.
- [Maker Console](https://help.elgato.com/hc/en-us/articles/360028243711-Elgato-Stream-Deck-SDK-Software-Version-6-4-and-newer) - Publishing and updates for Marketplace makers.
- [Virtual Stream Deck](https://www.elgato.com/us/en/explorer/products/stream-deck/virtual-stream-deck-beta-overview/) - On-screen deck unlocked by a physical device or Stream Deck Mobile Pro.
- [Network Dock setup](https://www.elgato.com/us/en/explorer/products/stream-deck/how-to-set-up-stream-deck-network-dock/) - Ethernet / PoE adapter that exposes a deck on the LAN.

## USB HID

Talk to the hardware directly. The official Stream Deck app must not be using the same device.

### Protocol

- [HID introduction](https://docs.elgato.com/streamdeck/hid/) - Report types, VID/PID, and the detect / open / poll / close workflow.
- [General Reference](https://docs.elgato.com/streamdeck/hid/general/) - Shared v2 (“Expanded”) report layouts: brightness, sleep, serial, firmware, unit info.
- [Mini family](https://docs.elgato.com/streamdeck/hid/module-6/) - Mini, Mini 2022, Mini Discord, and 6-key Module. Distinct protocol: BMP images and Mini-specific feature IDs.
- [Classic / 15-key family](https://docs.elgato.com/streamdeck/hid/module-15_32) - Original V2, MK.2, and 15-key Module. JPEG, 180° rotation. PID `0x0060` is not this protocol.
- [XL family](https://docs.elgato.com/streamdeck/hid/stream-deck-xl/) - XL, XL 2022, and 32-key Module. JPEG, 180° rotation, 96×96 keys.
- [Stream Deck +](https://docs.elgato.com/streamdeck/hid/stream-deck-plus/) - Keys, 4 encoders, and an 800×100 touch strip. No image rotation.
- [Stream Deck + XL](https://docs.elgato.com/streamdeck/hid/stream-deck-plus-xl/) - 9×4 keys, 6 encoders, 1200×100 touch strip. Rotate images 90° counterclockwise.
- [Stream Deck Neo](https://docs.elgato.com/streamdeck/hid/stream-deck-neo/) - 4×2 keys, info bar, two capacitive sensors mapped as extra buttons.
- [Cliff Rowley HID gist](https://gist.github.com/cliffrowley/d18a9c4569537b195f2b1eb6c68469e0) - 2018 reverse engineering of Original (`0x0060`): BMP chunks and 8191-byte packets.
- [Reverse Engineering The Stream Deck](https://den.dev/blog/reverse-engineering-stream-deck/) - USBPcap / Wireshark walkthrough of XL (`0x006C`) JPEG chunk headers.
- [Vibe codingでStreamDeck互換機を自作した](https://zenn.dev/hiiraginil/articles/396fb53521d8d8) - Building an RP2040 Stream Deck-compatible device (Japanese).
- [StreamDeck StudioのTCPプロトコルの調査](https://zenn.dev/hiiraginil/scraps/b1822330818616) - Notes on Studio / Network Dock CORA over TCP (Japanese).

### Libraries

#### Python

- [python-elgato-streamdeck](https://github.com/abcminiuser/python-elgato-streamdeck) - Reference HID library (`pip install streamdeck`). Mini through Studio / Plus XL, including Modules and Pedal.

#### JavaScript / TypeScript

- [Julusian/node-elgato-stream-deck](https://github.com/Julusian/node-elgato-stream-deck) - `@elgato-stream-deck/node`, `/webhid`, `/tcp`, and `/core`. Used by Bitfocus Companion. [WebHID demo](https://julusian.github.io/node-elgato-stream-deck/).

#### Rust

- [ryankurte/rust-streamdeck](https://github.com/ryankurte/rust-streamdeck) - hidapi driver and CLI (`streamdeck` crate). Mini, Original, V2, XL, and Modules.
- [RudolfVonKrugstein/streamdeck-hid-rs](https://github.com/RudolfVonKrugstein/streamdeck-hid-rs) - Thin hidapi layer, originally tested on Original-family devices.

#### Go

- [SKAARHOJ/go-streamdeck](https://github.com/SKAARHOJ/go-streamdeck) - Maintained fork of magicmonkey covering all models.
- [muesli/streamdeck](https://github.com/muesli/streamdeck) - Go library and CLI for Linux. Backend for Deckmaster.
- [rafaelmartins/streamdeck](https://github.com/rafaelmartins/streamdeck) - Pure Go HID (no libusb/hidapi). Mini, V2, MK.2, Plus, and Neo.
- [magicmonkey/go-streamdeck](https://github.com/magicmonkey/go-streamdeck) - Original Go HID library (XL-oriented). Prefer the SKAARHOJ fork for new work.

#### C# / .NET

- [OpenMacroBoard/StreamDeckSharp](https://github.com/OpenMacroBoard/StreamDeckSharp) - .NET device provider for OpenMacroBoard.SDK.
- [HakanL/Haukcode.StreamDeck](https://github.com/HakanL/Haukcode.StreamDeck) - USB HID and Network Dock / Studio CORA behind one API, with mDNS (`_elg._tcp`) discovery.

#### C++

- [drepper/streamdeckpp](https://github.com/drepper/streamdeckpp) - C++ HID wrapper with ImageMagick rendering.

### Applications

Hosts that open the device themselves. Do not run these alongside the official Stream Deck app (or Companion / Buttons) on the same deck.

- [StreamController](https://github.com/StreamController/StreamController) - Linux app with a plugin store, built on python-elgato-streamdeck.
- [nekename/OpenDeck](https://github.com/nekename/OpenDeck) - Cross-platform HID host that can also run many official Stream Deck SDK plugins.
- [FlowingSPDG/integratedeck](https://github.com/FlowingSPDG/integratedeck) - Desktop host that integrates Companion with official Stream Deck plugins.
- [muesli/deckmaster](https://github.com/muesli/deckmaster) - Linux service: pages, widgets, short/long press, YAML decks.
- [basnijholt/home-assistant-streamdeck-yaml](https://github.com/basnijholt/home-assistant-streamdeck-yaml) - YAML + Jinja2 Home Assistant front-end over HID.
- [tangentaudio/deckard](https://github.com/tangentaudio/deckard) - Stream Deck as a LinuxCNC HAL panel.
- [streamdeck-linux-gui](https://github.com/streamdeck-linux-gui/streamdeck-linux-gui) - Historical Linux GUI. Sunset; maintainers recommend StreamController or OpenDeck.

## Companion related

Bitfocus Companion is the usual USB HID host in broadcast and live events. It opens Stream Deck hardware itself (including Network Dock / Studio). Companion modules talk to mixers, playback, and lighting; they are not Stream Deck app plugins.

Buttons, Listener, and the Marketplace plugin share that ecosystem. Buttons is commercial; Companion stays open source.

### Companion

- [bitfocus/companion](https://github.com/bitfocus/companion) - Open-source shotbox. Stream Deck, Network Dock, Studio, virtual surfaces, and hundreds of device modules.
- [Companion product page](https://bitfocus.io/companion) - Downloads and overview.
- [Companion user guide](https://companion.free/) - Installation, surfaces, buttons, and module usage.
- [bitfocus/companion-satellite](https://github.com/bitfocus/companion-satellite) - Lightweight agent that attaches local Stream Decks to a remote Companion instance over TCP 16622.
- [bitfocus/companion-pi](https://github.com/bitfocus/companion-pi) - Raspberry Pi image / packaging for running Companion on Pi hardware.
- [bitfocus/companion-surface-elgato-stream-deck](https://github.com/bitfocus/companion-surface-elgato-stream-deck) - Stream Deck surface module; useful HID / CORA reference.
- [Companion connections](https://bitfocus.io/connections) - Catalog of 700+ device and software modules shared with Buttons.
- [companion-module-base](https://github.com/bitfocus/companion-module-base) - API for writing Companion connection modules (`@companion-module/base`).
- [companion-module-template-ts](https://github.com/bitfocus/companion-module-template-ts) - TypeScript template for a new Companion module.
- [Companion module development](https://companion.free/for-developers/module-development/home) - Official guide for module authors.

### Related products

- [Bitfocus Buttons](https://bitfocus.io/buttons) - Commercial unified control software. Drives the full Stream Deck lineup (including Studio) and shares Companion’s connection catalog.
- [Bitfocus Listener](https://support.bitfocus.io/hc/en-us/articles/35257549885458-Bitfocus-Listener-Quick-Start) - Agent that lets Companion or Buttons remote-control a Mac or Windows machine.
- [companion-module-bitfocusas-listener](https://github.com/bitfocus/companion-module-bitfocusas-listener) - Companion / Buttons connection module for Listener.
- [Bitfocus Companion Plugin](https://marketplace.elgato.com/product/companion-button-a7db5477-c76c-49b1-bce1-b6039f2d41d2) - Official Stream Deck app plugin that maps Companion buttons while the Elgato app owns USB (Satellite API).
- [josephdadams/screendeck](https://github.com/josephdadams/screendeck) - On-screen keypad that talks to Companion over TCP.
- [bitfocus on GitHub](https://github.com/bitfocus) - Companion, Satellite, surface modules, and 700+ connection module repos.

## Stream Deck app plugins

The official app owns USB. Plugins never open HID; they register over WebSocket when the app starts them.

### Plugin SDKs

- [elgatosf/streamdeck](https://github.com/elgatosf/streamdeck) - Official TypeScript SDK. Start here for Marketplace plugins.
- [elgatosf/streamdeck-plugin-template](https://github.com/elgatosf/streamdeck-plugin-template) - Legacy JavaScript plugin starter. Prefer the TypeScript SDK for new work.
- [elgatosf/streamdeck-javascript-sdk](https://github.com/elgatosf/streamdeck-javascript-sdk) - Legacy JavaScript plugin library. Superseded by `@elgato/streamdeck`.
- [BarRaider/streamdeck-tools](https://github.com/BarRaider/streamdeck-tools) - C# wrapper around the plugin protocol, with helpers, NLog, and a Visual Studio template.
- [BarRaider/streamdeck-easypi-v2](https://github.com/BarRaider/streamdeck-easypi-v2) - Property Inspector helper that syncs HTML fields with plugin settings (`sdtools.common.js`).
- [TyrenDe/streamdeck-client-csharp](https://github.com/TyrenDe/streamdeck-client-csharp) - Early C# WebSocket client; merged into streamdeck-tools.
- [FritzAndFriends/StreamDeckToolkit](https://github.com/FritzAndFriends/StreamDeckToolkit) - .NET plugin template (`dotnet new streamdeck-plugin`).
- [mdonoughe/streamdeck-rs](https://github.com/mdonoughe/streamdeck-rs) - Rust plugin SDK (registration args and WebSocket), not a HID driver.
- [gri-gus/streamdeck-python-sdk](https://github.com/gri-gus/streamdeck-python-sdk) - Python plugin SDK with project scaffolding and Property Inspector generation.

### Plugins

- [elgatosf/streamdeck-plugin-samples](https://github.com/elgatosf/streamdeck-plugin-samples) - Official samples for keys, dials, layouts, i18n, and profiles.
- [MikanseiLaboratory/streamdeck-atem-rs](https://github.com/MikanseiLaboratory/streamdeck-atem-rs) - Cross-platform Rust plugin for Blackmagic ATEM (cut, auto, program/preview, fade to black).
- [FlowingSPDG/streamdeck-newtek](https://github.com/FlowingSPDG/streamdeck-newtek) - Native plugin for NewTek TriCaster, 3Play, and VMC1.
- [FlowingSPDG/streamdeck-advanced-http](https://github.com/FlowingSPDG/streamdeck-advanced-http) - HTTP client plugin with press/release URLs, Basic auth, and Stream Deck + dial actions.
- [cgiesche/streamdeck-homeassistant](https://github.com/cgiesche/streamdeck-homeassistant) - Live Home Assistant entity state on keys and encoders.
- [BarRaider OBS Tools](https://barraider.com/obs.html) - Advanced OBS control from the Stream Deck app.
- [BarRaider plugins](https://barraider.com/) - Large set of Marketplace plugins (WinTools, text, audio, and more).
- [VibeDeck](https://getvibedeck.com/) - Local Stream Deck plugin for 16 AI coding agents (Claude Code, Codex, Cursor, OpenCode, Copilot CLI, and more) on macOS and Windows with live session keys, local hook approvals, usage limits, and WSL/SSH support.

## Hardware and firmware

Open firmware that enumerates as a Stream Deck so a HID host or the official app can drive it.

- [MikanseiLaboratory/productiondeck](https://github.com/MikanseiLaboratory/productiondeck) - RP2040 / Embassy firmware aiming for Mini and broader model compatibility, plus a Studio / Network Dock CORA TCP emulator.
- [DDRBoxman/picodeck](https://github.com/DDRBoxman/picodeck) - tinyusb firmware that presents a Raspberry Pi Pico as a Stream Deck Pedal.

## Tools

- [Wireshark USB capture](https://wiki.wireshark.org/CaptureSetup/USB) - USB HID snooping. On Windows, pair with USBPcap. Filter `usb.idVendor == 0x0fd9`.
- [todbot/hidpytoy](https://github.com/todbot/hidpytoy) - Interactive HID report inspector.
- [todbot/mac-hid-dump](https://github.com/todbot/mac-hid-dump) - Dump HID descriptors on macOS.
- [USB Descriptor Request Parser](https://eleccelerator.com/usbdescreqparser/) - Parse raw USB descriptors.
- [systemd 70-av-production.hwdb](https://github.com/systemd/systemd/blob/main/hwdb.d/70-av-production.hwdb) - Upstream VID/PID tags for Stream Deck models.

Linux udev (non-root HID access):

```
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0fd9", TAG+="uaccess", GROUP="plugdev"
```

Reload with `sudo udevadm control --reload-rules` and replug the device. See also the [Julusian udev rules](https://github.com/Julusian/node-elgato-stream-deck/tree/main/packages/node/udev).

## Compatible hardware

Not Elgato. Protocols usually differ from Stream Deck HID.

- [MiraBox Stream Dock](https://mirabox.net/) - LCD macro pads. Companion has a Stream Dock surface. Plugin SDK: [MiraboxSpace/StreamDock-Plugin-SDK](https://github.com/MiraboxSpace/StreamDock-Plugin-SDK).
- [python-elgato-streamdeck#155](https://github.com/abcminiuser/python-elgato-streamdeck/issues/155) - Tracking thread for FHOOU / MiraBox / Ajazz-style knockoffs (not drop-in HID compatible).
- [Macro Deck](https://github.com/Macro-Deck-App/Macro-Deck) - Open-source macro pad using phones, tablets, or a web client instead of Elgato hardware.

## Community

- [Marketplace Makers Discord](https://discord.gg/GehBUcu627) - Official Elgato plugin maker Discord.
- [StreamController Discord](https://discord.gg/MSyHM8TN3u) - Linux HID host and its plugin store.
- [Bitfocus Companion](https://bitfocus.io/companion/) - Companion docs, Slack, and module ecosystem.
- [elgatosf on GitHub](https://github.com/elgatosf) - Official SDK, CLI, samples, and legacy plugin examples.

## Contributing

See [contributing.md](contributing.md).
