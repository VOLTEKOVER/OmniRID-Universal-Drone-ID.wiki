# OmniRID — Universal Drone ID

**OmniRID** is an open-source **Drone Remote ID transmitter** written in **Rust** for **ESP32** (S3 / C6 / C3).

- **Any protocol in:** reads GPS/telemetry from any flight controller (MAVLink, MSP, NMEA, DroneCAN).
- **Any standard out:** broadcasts over ASTM F3411-22a / ASD-STAN prEN 4709-002 / GB 42590-2023 via WiFi Beacon + NAN and BLE 4.0/5.0.
- **Security hardened:** Ed25519 signing, multi-level lock, authenticated OTA, rate limiting.

## Wiki Pages

- [[Technical-Guide]] — Protocols, installation, configuration, OTA, security, hardware, troubleshooting
- [[Development-Status]] — Port summary, completed work, roadmap, build matrix
- [[Web-UI]] — Ground station / web configuration interface status

## Features

### Input (GPS from flight controller)

| Protocol | Format | Details |
|---|---|---|
| **MAVLink v2** | ArduPilot/PX4 | `GPS_RAW_INT`, `GLOBAL_POSITION_INT`, `HEARTBEAT`, `OPEN_DRONE_ID_*` |
| **MSP** | Betaflight/iNAV | `MSP_RAW_GPS` (106), `MSP_ATTITUDE` (108), `MSP_STATUS` (101) |
| **NMEA 0183** | Direct GPS module | `$GPGGA`, `$GNGGA`, `$GPRMC`, `$GNRMC`, `$GPVTG`, `$GNVTG` |
| **DroneCAN** | CAN bus | `uavcan.equipment.gnss.Fix2` (TWAI decode) |

### Output (RID broadcast)

| Medium | Standard | Range |
|---|---|---|
| **WiFi Beacon** | IEEE 802.11 Mgmt | ~100 m (typical) |
| **WiFi NAN** | Service Discovery | ~100 m |
| **BLE 4.0** | Legacy advertising | ~50 m |
| **BLE 5.0** | Coded PHY (S3/C6) | ~200+ m (LR mode) |
| **LoRa** | (planned) | ~1000 m |

## Web UI / Demo

A live configuration demo is available that simulates GPS, battery, counters and logs — no hardware required. See the [[Web-UI]] page for details.

### CLI commands (after flashing)

```
> status              # Show GPS, TX rates, identity state
> config get uas_id   # Check config
> transmit 10         # Force 10 packets
> patrol              # Start demo GPS patrol
```

## Hardware

### Minimum wiring (ESP32 + flight controller)

```
Flight Controller    ESP32 (or variant)
─────────────────    ─────────────────
TX (UART)       ->   GPIO16 (UART2 RX)
GND             ->   GND
5V (BEC)        ->   5V / VIN
```

> **NMEA tap:** add a **1 kΩ series resistor** on the tap line to prevent backfeed.

### Recommended: Seeed XIAO ESP32-C6 (zero-solder kit)

| Feature | Benefit |
|---|---|
| **21 × 17.8 mm** | Fits in any enclosure |
| **USB-C + LiPo charger** | Battery-ready, no soldering |
| **WiFi 6 + BT 5.3** | Better range & throughput |
| **802.15.4 capable** | Future mesh support |
| **U.FL + ceramic antenna** | Switchable antenna, multi-band |
| **Stackable with L76K GNSS** | Direct GPS module option |
| **~$15 total cost** | Best value |

See the [[Technical-Guide]] for the full hardware comparison table and wiring details across all ESP32 variants.

## Build

```bash
git clone https://github.com/VOLTEKOVER/OmniRID-Universal-Drone-ID.git
cd OmniRID-Universal-Drone-ID

# Host build + tests
cargo build --workspace
cargo test --workspace
cargo clippy --workspace -- -D warnings

# ESP32 cross-build (nightly + ESP-IDF toolchain)
cargo +esp build --target xtensa-esp32-none-elf    --manifest-path firmware/Cargo.toml
cargo +esp build --target xtensa-esp32s3-none-elf  --manifest-path firmware/Cargo.toml
cargo +esp build --target riscv32imc-esp-none-elf   --manifest-path firmware/Cargo.toml
```

Every push to `main` triggers CI for all targets via GitHub Actions.

## Security & Compliance

| Feature | Details |
|---|---|
| **Authentication** | Ed25519 signing (ASTM F3411-22a compliant), 4 pages per broadcast cycle |
| **Lock levels** | 3 tiers: Normal / Ed25519 signed / eFuse permanent |
| **OTA updates** | SHA-256 verification (Web Crypto) + Ed25519 signature, dual-partition with rollback |
| **Hardening** | Safe JSON parsing, rate limiting (10 failed attempts/60 s), bounded strings |
| **Configuration** | 70+ parameters: UAS ID, rates, power, public keys, auth, lock, lighting |

---

## ⚠️ Status: BETA — not for production

> **This firmware has not been security tested yet.** No official release will be published until a full security audit (penetration testing, firmware analysis, protocol fuzzing) is complete and all critical/high findings are resolved.
>
> **Do not use on production aircraft.** Development and ground testing only.

---

## Contributing

1. Use Rust edition 2024 and follow `rustfmt` defaults.
2. Run `cargo test --workspace` and `cargo clippy --workspace -- -D warnings` before submitting.
3. Test on at least one target.
4. Update documentation for significant changes.

"OmniRID — Open Drone ID transmitter for ESP32. Copyright (C) 2024-2026 VOLTEKOVER. Based on Intel Open Drone ID (https://github.com/opendroneid). Licensed under the Apache License, Version 2.0."
