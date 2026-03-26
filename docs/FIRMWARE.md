# OpenHeart ESP32 Firmware

This document describes the ESP32 firmware for collecting BLE heartrate data and forwarding it via MQTT.

## Hardware Setup

### Required Components
- ESP32 development board (ESP32-WROOM-32 or similar)
- USB cable for programming and serial connection
- 5 BLE heartrate bands per ESP32

### Pin Connections
```
ESP32 GPIO Pin    Function
-----------       --------
GPIO1 (TX)        Serial TX → USB
GPIO3 (RX)        Serial RX ← USB
```

## Architecture

There are TWO ESP32 devices in this setup:

### 1. ESP32 Collector (one per 5 bands)
Collects BLE heartrate data and sends via WiFi to the AP.

```
┌─────────────┐     BLE      ┌──────────────┐     WiFi(MQTT)
│ Heartrate  │ ───────────► │              │                   ┌─────────────┐
│ Band 1     │              │              │                   │             │
│            │              │    ESP32     │ ─────────────────► │   ESP32 AP  │
│ Heartrate  │ ───────────► │  Collector   │                   │  (Hotspot)  │
│ Band 2     │              │              │                   │  + MQTT     │
│            │              │              │                   │             │
│ ...        │              │              │                   └──────┬──────┘
│            │              │              │                          │
│ Heartrate  │ ───────────► │              │                          │ USB Serial
│ Band 5     │              └──────────────┘                          ▼
                                                                      │
┌─────────────┐                                                     ┌─────────────┐
│   PC        │                                                     │   OpenHeart │
│  OpenHeart  │ ◄───────────────────────────────────────────────────│    App      │
└─────────────┘                                                     └─────────────┘
```

### 2. ESP32 AP (Hotspot + MQTT Broker)
Acts as WiFi access point and MQTT broker. Connected via USB to PC.

- **WiFi**: Creates hotspot (SSID: `OpenHeart-ESP32AP`)
- **MQTT Broker**: Listens for heartrate data, forwards to serial
- **Serial**: Sends all data to PC via USB

## MQTT Topics

### Subscribe
- `heartrate/config` - Configuration commands

### Publish
- `heartrate/ESP32-X/band-Y` - Heartrate data from band Y on ESP32 X

### Message Format

**Outgoing (to OpenHeart):**
```json
{
  "device": "ESP32-1",
  "band": 1,
  "bpm": 72,
  "rr": 850,
  "timestamp": 1700000000
}
```

**Incoming (configuration):**
```json
{
  "command": "restart",
  "device": "ESP32-1"
}
```

## Building the Firmware

### Using PlatformIO

```bash
# Install PlatformIO
pip install platformio

# Navigate to firmware directory
cd esp32-firmware

# Build
pio run

# Upload
pio run --target upload

# Monitor serial output
pio device monitor
```

### Using Arduino IDE

1. Install ESP32 board support via Arduino Board Manager
2. Install required libraries:
   - PubSubClient
   - NimBLE-Arduino
3. Open `src/main.cpp`
4. Configure WiFi and MQTT settings in `config.h`
5. Upload to ESP32

## Configuration

You need TWO ESP32 devices:

### ESP32 #1: Collector (wears the bands)
Edit `src/config.h`:

```cpp
// WiFi - connect to ESP32 AP
#define WIFI_SSID "OpenHeart-ESP32AP"
#define WIFI_PASSWORD "yourpassword"

// MQTT - ESP32 AP IP (default for SoftAP is 192.168.4.1)
#define MQTT_SERVER "192.168.4.1"
#define MQTT_PORT 1883

// This device ID
#define DEVICE_NAME "ESP32-1"
#define MAX_BANDS 5
```

### ESP32 #2: AP + MQTT Broker (USB to PC)
Configure as access point + MQTT broker:

```cpp
// Create WiFi Access Point
#define AP_SSID "OpenHeart-ESP32AP"
#define AP_PASSWORD "yourpassword"
#define AP_IP "192.168.4.1"

// MQTT Broker
#define MQTT_PORT 1883
```

## BLE Heart Rate Service

The firmware implements the BLE Heart Rate Profile (HRP):

| Characteristic | UUID | Description |
|----------------|------|-------------|
| Heart Rate Measurement | 0x2A37 | Contains BPM + RR intervals |
| Body Sensor Location | 0x2A38 | Sensor placement |

### Supported Heart Rate Bands
Any BLE device advertising the Heart Rate Service (0x180D) should work:
- Polar H10 / H9
- Xiaomi Mi Band (with custom firmware)
- Generic BLE heartrate chests straps

## Data Flow

```
Heartrate Band ──BLE──► ESP32 Collector ──WiFi(MQTT)──► ESP32 AP
                                                            │
                                                        USB Serial
                                                            │
PC OpenHeart App ◄───────────────────────────────────────────┘
```

**ESP32 Collector Side:**
1. **BLE Scan**: Scan for nearby heartrate devices
2. **Connect**: Establish BLE connection to up to 5 bands
3. **Subscribe**: Subscribe to Heart Rate Measurement notifications (0x2A37)
4. **Parse**: Extract BPM and R-R intervals from BLE packets
5. **Publish**: Send JSON to MQTT broker over WiFi

**ESP32 AP Side:**
1. **WiFi AP**: Create access point (SoftAP)
2. **MQTT Broker**: Run lightweight MQTT broker (esp-mqtt or similar)
3. **Receive**: Listen on `heartrate/ESP32-X/band-Y` topics
4. **Serial Forward**: Forward all MQTT messages to serial USB

**OpenHeart App Side:**
1. **Serial Read**: Read MQTT messages from serial port
2. **Parse**: Parse JSON payload
3. **Display**: Update UI with BPM/HRV data

## Troubleshooting

### No BLE Devices Found (ESP32 Collector)
- Ensure heartrate band is powered on
- Put heartrate band in pairing mode (check band manual)
- Check battery level
- Move ESP32 Collector closer to bands (within 3 meters)
- Verify BLE is not disabled on bands

### Can't Connect to ESP32 AP WiFi
- Verify ESP32 AP is powered on and running
- Check you're using correct SSID and password
- Ensure no other device is already connected to the AP

### MQTT Connection Failed (ESP32 Collector)
- Verify ESP32 Collector can reach the AP IP (192.168.4.1)
- Check WiFi signal strength between ESP32s
- Ensure ESP32 AP MQTT broker is running
- Check firewall is not blocking port 1883

### Serial Output Issues (ESP32 AP to PC)
- Check USB cable has data lines (not charge-only)
- Verify correct serial baud rate (115200)
- Try a different USB port
- Check which serial port the ESP32 AP is on (Device Manager)

## Complete Source Code Structure

```
esp32-firmware/
├── collector/                    # ESP32 #1 - BLE collector (wears bands)
│   ├── platformio.ini
│   └── src/
│       ├── main.cpp
│       ├── config.h
│       ├── ble_scanner.cpp
│       └── mqtt_client.cpp
│
└── ap_broker/                    # ESP32 #2 - AP + MQTT broker
    ├── platformio.ini
    └── src/
        ├── main.cpp
        ├── config.h
        ├── wifi_ap.cpp
        └── mqtt_broker.cpp
```

## Performance Notes

- Supports up to 5 simultaneous BLE connections
- Typical latency: <100ms from band to MQTT
- Memory usage: ~40KB RAM
- Flash usage: ~500KB
