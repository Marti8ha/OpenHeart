# OpenHeart API Reference

## Tauri Commands

### Serial Port Management

#### `list_serial_ports`

List all available serial ports on the system.

```typescript
import { invoke } from "@tauri-apps/api/core";

interface PortInfo {
  name: string;
  port_type: string;
  manufacturer: Option<string>;
  serial_number: Option<string>;
  vid: Option<string>;
  pid: Option<string>;
}

const ports = await invoke<PortInfo[]>("list_serial_ports");
```

**Returns**: `PortInfo[]` - Array of available serial ports

---

#### `open_serial_port`

Open a serial port with specified baud rate.

```typescript
await invoke("open_serial_port", { path: "/dev/ttyUSB0", baud: 115200 });
```

**Parameters**:
- `path: string` - Serial port path (e.g., `/dev/ttyUSB0`, `COM3`)
- `baud: number` - Baud rate (default: 115200)

**Returns**: `Result<(), String>`

---

#### `close_serial_port`

Close the currently open serial port.

```typescript
await invoke("close_serial_port");
```

**Returns**: `Result<(), String>`

---

### MQTT Operations

#### `start_mqtt_listener`

Start listening to MQTT messages from the serial-connected broker.

```typescript
await invoke("start_mqtt_listener", { topic: "heartrate/#" });
```

**Parameters**:
- `topic: string` - MQTT topic pattern to subscribe to

**Returns**: `Result<(), String>`

---

#### `stop_mqtt_listener`

Stop the MQTT listener.

```typescript
await invoke("stop_mqtt_listener");
```

**Returns**: `Result<(), String>`

---

### Data Retrieval

#### `get_band_data`

Get current data for a specific band.

```typescript
interface BandData {
  device: string;
  band: number;
  bpm: number;
  rr_interval: number;
  timestamp: number;
  hrv: Option<HRVMetrics>;
}

const data = await invoke<BandData>("get_band_data", {
  device: "ESP32-1",
  band: 1
});
```

**Parameters**:
- `device: string` - Device identifier (e.g., "ESP32-1")
- `band: number` - Band number (1-5)

**Returns**: `BandData`

---

#### `get_all_bands`

Get data for all 30 bands.

```typescript
const allData = await invoke<BandData[]>("get_all_bands");
```

**Returns**: `BandData[]` - Array of all band data

---

#### `get_hrv_metrics`

Get HRV metrics for a band over a time range.

```typescript
interface HRVMetrics {
  sdnn: number;
  rmssd: number;
  pnn50: number;
  sample_count: number;
}

const metrics = await invoke<HRVMetrics>("get_hrv_metrics", {
  device: "ESP32-1",
  band: 1,
  start_time: 1700000000,
  end_time: 1700100000
});
```

**Parameters**:
- `device: string` - Device identifier
- `band: number` - Band number
- `start_time: number` - Start Unix timestamp
- `end_time: number` - End Unix timestamp

**Returns**: `HRVMetrics`

---

### Export Operations

#### `export_csv`

Export heartrate data to CSV file.

```typescript
await invoke("export_csv", {
  start_time: 1700000000,
  end_time: 1700100000,
  path: "/path/to/export.csv"
});
```

**Parameters**:
- `start_time: number` - Start Unix timestamp
- `end_time: number` - End Unix timestamp
- `path: string` - Output file path

**Returns**: `Result<(), String>`

---

#### `export_json`

Export heartrate data to JSON file.

```typescript
await invoke("export_json", {
  start_time: 1700000000,
  end_time: 1700100000,
  path: "/path/to/export.json"
});
```

**Parameters**:
- `start_time: number` - Start Unix timestamp
- `end_time: number` - End Unix timestamp
- `path: string` - Output file path

**Returns**: `Result<(), String>`

---

### Configuration

#### `get_config`

Get application configuration.

```typescript
interface AppConfig {
  serial_port: Option<string>;
  mqtt_topic: string;
  data_retention_days: number;
  refresh_rate_ms: number;
}

const config = await invoke<AppConfig>("get_config");
```

**Returns**: `AppConfig`

---

#### `save_config`

Save application configuration.

```typescript
await invoke("save_config", {
  serial_port: "/dev/ttyUSB0",
  mqtt_topic: "heartrate/#",
  data_retention_days: 30,
  refresh_rate_ms: 100
});
```

**Parameters**:
- `serial_port: Option<string>` - Serial port path
- `mqtt_topic: string` - MQTT topic pattern
- `data_retention_days: number` - Days to retain data
- `refresh_rate_ms: number` - UI refresh rate in milliseconds

**Returns**: `Result<(), String>`

---

## Events (Frontend Listeners)

### `heartrate-update`

Emitted when new heartrate data arrives.

```typescript
import { listen } from "@tauri-apps/api/event";

await listen<HeartrateData>("heartrate-update", (event) => {
  console.log("New reading:", event.payload);
});
```

**Payload**:
```typescript
interface HeartrateData {
  device: string;    // "ESP32-1" to "ESP32-6"
  band: number;     // 1-5
  bpm: number;      // Current BPM
  rr: number;       // R-R interval in ms
  timestamp: number; // Unix timestamp
}
```

---

### `device-connected`

Emitted when an ESP32 device connects.

```typescript
await listen<DeviceInfo>("device-connected", (event) => {
  console.log("Device connected:", event.payload);
});
```

**Payload**:
```typescript
interface DeviceInfo {
  id: string;
  name: string;
  bands: number; // Usually 5
}
```

---

### `device-disconnected`

Emitted when an ESP32 device disconnects.

```typescript
await listen<DeviceInfo>("device-disconnected", (event) => {
  console.log("Device disconnected:", event.payload);
});
```

---

### `mqtt-error`

Emitted when MQTT connection encounters an error.

```typescript
await listen<string>("mqtt-error", (event) => {
  console.error("MQTT Error:", event.payload);
});
```

---

## Data Types

### HeartrateData

```typescript
interface HeartrateData {
  device: string;      // Device identifier (e.g., "ESP32-1")
  band: number;       // Band number (1-5)
  bpm: number;        // Beats per minute
  rr: number;        // R-R interval (milliseconds)
  timestamp: number;  // Unix timestamp (seconds)
}
```

### HRVMetrics

```typescript
interface HRVMetrics {
  sdnn: number;       // Standard deviation of NN intervals (ms)
  rmssd: number;     // Root mean square of successive differences (ms)
  pnn50: number;     // Percentage of successive intervals >50ms (%)
  sample_count: number; // Number of samples in calculation
}
```

### BandConfig

```typescript
interface BandConfig {
  id: number;
  device: string;
  band: number;
  name: string;
  color: string;     // Hex color for UI
  enabled: boolean;
}
```

### PortInfo

```typescript
interface PortInfo {
  name: string;           // Port name (e.g., "/dev/ttyUSB0")
  port_type: string;     // "usb", "serial", etc.
  manufacturer: Option<string>;
  serial_number: Option<string>;
  vid: Option<string>;    // USB Vendor ID
  pid: Option<string>;   // USB Product ID
}
```