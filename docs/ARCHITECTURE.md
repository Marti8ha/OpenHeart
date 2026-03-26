# OpenHeart Architecture

## Overview

OpenHeart is a desktop heartrate monitoring application that connects to multiple ESP32 devices via USB Serial (MQTT-over-Serial) to monitor 30 heartbeat bands (6 ESP32s × 5 bands).

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        OpenHeart Desktop App                    │
├─────────────────────────────────────────────────────────────────┤
│  Frontend (SvelteKit)                                           │
│  ├── Dashboard (30-band grid)                                   │
│  ├── uPlot Charts (real-time)                                   │
│  └── Settings UI                                                │
├─────────────────────────────────────────────────────────────────┤
│  IPC Layer (Tauri Commands/Events)                              │
├─────────────────────────────────────────────────────────────────┤
│  Backend (Rust)                                                 │
│  ├── Serial Port Manager                                        │
│  ├── MQTT Client (rumqttc)                                      │
│  ├── JSON Parser                                                │
│  ├── HRV Calculator                                             │
│  ├── SQLite Database                                            │
│  └── Export Service                                             │
└────────────────────────────┬────────────────────────────────────┘
                             │ USB Serial
                             │ (MQTT-over-Serial)
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  ESP32 Gateway (MQTT Broker)                                    │
│  └── Receives BLE data from 5 heartbeat bands                  │
│      Publishes to serial MQTT                                   │
└────────────────────────────┬────────────────────────────────────┘
                             │ WiFi/BLE
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  5× BLE Heartrate Bands per ESP32 (30 total)                   │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow

1. **BLE Heartbeat Bands** → Send heartrate data via BLE to ESP32
2. **ESP32 Gateway** → Aggregates 5 bands, publishes JSON via MQTT over WiFi
3. **ESP32 Hotspot** → Acts as MQTT broker, connected via USB Serial to app
4. **OpenHeart App** → Reads MQTT messages from serial, parses JSON, displays data

## Data Format

```json
{
  "device": "ESP32-1",
  "band": 1,
  "bpm": 72,
  "rr": 850,
  "timestamp": 1234567890
}
```

- `device`: ESP32 identifier (ESP32-1 through ESP32-6)
- `band`: Band number (1-5)
- `bpm`: Beats per minute
- `rr`: R-R interval in milliseconds
- `timestamp`: Unix timestamp

## HRV Metrics

OpenHeart calculates Heart Rate Variability metrics:

| Metric | Description | Formula |
|--------|-------------|---------|
| SDNN | Standard deviation of R-R intervals | σ(RR) |
| RMSSD | Root mean square of successive differences | √(Σ(RRᵢ₊₁-RRᵢ)²/N) |
| pNN50 | Percentage of successive intervals differing >50ms | (count >50ms / total) × 100 |

## Database Schema

### Tables

**heartrate_records**
- id (INTEGER PRIMARY KEY)
- device_id (TEXT)
- band_id (INTEGER)
- bpm (INTEGER)
- rr_interval (INTEGER)
- timestamp (INTEGER)
- created_at (DATETIME)

**hrv_metrics**
- id (INTEGER PRIMARY KEY)
- device_id (TEXT)
- band_id (INTEGER)
- sdnn (REAL)
- rmssd (REAL)
- pnn50 (REAL)
- sample_count (INTEGER)
- calculated_at (DATETIME)

**band_config**
- id (INTEGER PRIMARY KEY)
- device_id (TEXT)
- band_id (INTEGER)
- name (TEXT)
- color (TEXT)
- created_at (DATETIME)

## Key Dependencies

### Rust (Backend)
- `serialport` v4.9.0 - Serial port communication
- `rumqttc` v0.25.1 - MQTT client
- `rusqlite` - SQLite database
- `tokio` - Async runtime
- `serde` / `serde_json` - Serialization

### Frontend
- Svelte 5 (runes)
- uPlot - Real-time charts
- Tauri 2.x

## Module Structure

```
src-tauri/src/
├── lib.rs        # Tauri app entry, commands
├── models.rs     # Data structures
├── serial.rs     # Serial port handling
├── mqtt.rs       # MQTT client
├── parser.rs     # JSON message parser
├── hrv.rs        # HRV calculations
├── database.rs   # SQLite operations
├── repository.rs # Data access layer
└── export.rs    # CSV/JSON export

src/
├── routes/
│   ├── +page.svelte      # Dashboard
│   └── settings/         # Settings UI
└── lib/
    └── components/       # Svelte components
```

## IPC Commands

| Command | Parameters | Returns | Description |
|---------|------------|---------|-------------|
| `list_serial_ports` | - | `Vec<PortInfo>` | List available serial ports |
| `open_serial_port` | `path: String, baud: u32` | `Result<()>` | Open serial port |
| `start_mqtt_listener` | `topic: String` | `Result<()>` | Start MQTT subscription |
| `get_band_data` | `device: String, band: u32` | `BandData` | Get current band data |
| `export_csv` | `start: i64, end: i64, path: String` | `Result<()>` | Export to CSV |
| `export_json` | `start: i64, end: i64, path: String` | `Result<()>` | Export to JSON |

## Events (Rust → Frontend)

| Event | Payload | Description |
|-------|---------|-------------|
| `heartrate-update` | `HeartrateData` | New heartrate reading |
| `device-connected` | `DeviceInfo` | ESP32 connected |
| `device-disconnected` | `DeviceInfo` | ESP32 disconnected |
| `mqtt-error` | `Error` | MQTT connection error |

## Configuration

- **Serial Port**: Configurable via Settings UI
- **MQTT Topics**: Default `heartrate/#` (subscribes to all band topics)
- **Data Retention**: Configurable (default 30 days)
- **Refresh Rate**: 100ms UI updates, 1s chart updates