# MissionLink Wiki

**Your messages. Your network. Your mission.**

Welcome to the official MissionLink Wiki — the documentation hub for building, configuring, and using MissionLink, an experimental long-range messaging system built around LoRa radio hardware.

MissionLink aims to provide a local-first, decentralized communication network using compatible radio nodes, with support planned for private direct messages, group channels, relays, and multiple client interfaces.

Unlike internet-dependent messaging platforms, MissionLink is designed to communicate directly between compatible devices over radio, without requiring every message to pass through a central server.

> **Project status:** Under active development. The current firmware is a scaffold with USB serial and Bluetooth Low Energy interfaces. Actual LoRa messaging, production encryption, and relay functionality are not implemented yet. Radio transmission remains deliberately disabled.

---

## What is MissionLink?

MissionLink is an experimental communications project combining embedded firmware, radio hardware, cryptographic protocols, and user-friendly applications.

The primary hardware target is the **Seeed XIAO ESP32-S3 paired with a Wio-SX1262 LoRa radio module**.

The long-term goal is to create a system that can send authenticated messages between nodes, even when ordinary internet connectivity is unavailable.

### Core Goals

- **Long-range communication:** Use LoRa radio for low-bandwidth communication over distances that depend on terrain, antennas, interference, and configuration.
- **Direct messaging:** Address individual nodes instead of broadcasting every message to everyone.
- **Group channels:** Allow authorized members to communicate using shared channel keys.
- **Relay networking:** Forward encrypted packets through intermediate nodes to extend network coverage.
- **End-to-end security:** Protect message contents using authenticated encryption and appropriate key management.
- **Cross-platform clients:** Provide a web dashboard and a native iOS application.
- **Local-first operation:** Keep core communication between local radio nodes rather than relying on a central messaging server.

These are project goals, not all currently available features.

---

## Quick Navigation

- [Getting Started](Getting-Started) — Hardware requirements, software installation, and initial setup.
- [Hardware](Hardware) — Supported boards, radio modules, antennas, and wiring.
- [Firmware](Firmware) — Building, flashing, serial commands, and firmware development.
- [Network Protocol](Network-Protocol) — Packet structure, node addressing, acknowledgements, and relaying.
- [Security](Security) — Cipher suites, device identity, key management, and replay protection.
- [Web Dashboard](Web-Dashboard) — Browser interface and USB serial connectivity.
- [iOS App](iOS-App) — Bluetooth connectivity and Apple app development.
- [Troubleshooting](Troubleshooting) — Common connection, build, and hardware problems.
- [Roadmap](Roadmap) — Planned milestones and implementation status.

*These are recommended wiki sections; create individual pages as the documentation expands.*

---

## System Overview

A typical future MissionLink network is intended to work like this:

1. A user writes a message in a supported client.
2. The client sends the command to a nearby MissionLink node over USB serial or Bluetooth Low Energy.
3. The node prepares an addressed packet and protects the message with authenticated encryption.
4. The radio transmits the packet to the destination or a suitable relay.
5. Intermediate relays forward the encrypted packet without needing to read the message.
6. The destination verifies and decrypts the packet, then returns an acknowledgement where supported.

The exact workflow is still under development. The current firmware does not yet implement this complete messaging pipeline.

---

## Current Development Status

| Component | Status |
|---|---|
| USB serial command interface | Implemented in scaffold |
| Bluetooth Low Energy interface | Implemented in scaffold; physical-device testing remains |
| Versioned packet codec | Implemented with native tests |
| Web dashboard | Available as a preview |
| Native iOS application | Starter project; physical-device testing remains |
| LoRa transmission and reception | Not implemented |
| Direct message delivery | Planned |
| Group messaging and key provisioning | Planned |
| Relay routing | Planned |
| Production encryption and replay protection | Planned |
| Wingdings-style ciphertext representation | Design proposal only |

A successful automated build does not guarantee compatibility with the exact physical hardware. Radio pin mappings, RF configuration, and applicable Canadian requirements must be verified before transmission is enabled.

---

## Applications

### Web Dashboard

The MissionLink web dashboard provides a browser-based interface for connecting to compatible firmware and inspecting device status.

**Open the dashboard:** https://innygr.github.io/Mission-Link/

USB serial access requires a compatible desktop browser, such as a supported Chromium-based browser, and a USB data cable. iOS Safari does not provide the Web Bluetooth support required for direct BLE connections to the node.

### Native iOS App

A SwiftUI application using Apple's Core Bluetooth framework is under development, targeting iOS 18 and later. A successful simulator build is not proof of physical-device compatibility, and the app is not yet an App Store release.

### Firmware

Firmware source, build configuration, tests, and development history are maintained in the main repository.

**Repository:** https://github.com/Innygr/Mission-Link

---

## Security Principles

Security is a core design requirement, not an optional feature to add after messaging works.

MissionLink's planned security architecture includes:

- Authenticated encryption for message confidentiality and integrity.
- Unique nonces and replay protection.
- Authenticated device identities.
- Separate keys for private conversations and group channels.
- A defined process for provisioning, rotating, and revoking keys.
- Relay nodes that can forward encrypted messages without possessing message keys.

The current firmware does **not** yet implement production message encryption or complete key management. Do not treat the present scaffold as secure for sensitive communications.

The planned Wingdings-style representation is a cosmetic encoding layer, not encryption. Security must come from the cryptographic protocol itself.

---

## Project Links

- **GitHub Repository:** https://github.com/Innygr/Mission-Link
- **Live Web Dashboard:** https://innygr.github.io/Mission-Link/
- **Firmware Build Checks:** https://github.com/Innygr/Mission-Link/actions
- **Cipher Suite Design:** [docs/CIPHER_SUITES.md](https://github.com/Innygr/Mission-Link/blob/main/docs/CIPHER_SUITES.md)
- **Client Architecture:** [docs/CLIENT_ARCHITECTURE.md](https://github.com/Innygr/Mission-Link/blob/main/docs/CLIENT_ARCHITECTURE.md)
- **Client Protocol:** [docs/CLIENT_PROTOCOL.md](https://github.com/Innygr/Mission-Link/blob/main/docs/CLIENT_PROTOCOL.md)

---

## Contributing

MissionLink is an actively developing project. Contributions can help improve firmware reliability, protocol design, client usability, documentation, testing, and hardware compatibility.

Before proposing radio-related changes, verify the exact hardware revision and regional radio requirements. Keep experimental RF functionality disabled until the implementation and configuration have been validated.

When reporting a bug, include the affected component, hardware revision, firmware version, reproduction steps, and relevant logs. Never publish private encryption keys or other secrets in an issue.

---

**MissionLink — building a communications network, one node at a time.**