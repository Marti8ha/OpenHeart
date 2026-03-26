# OpenHeart Installation Guide

Step-by-step installation for all supported platforms.

## Prerequisites

### System Requirements

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| OS | Windows 10, macOS 11, Ubuntu 20.04 | Latest |
| RAM | 4 GB | 8 GB |
| Storage | 500 MB | 1 GB |
| USB Port | USB 2.0 | USB 3.0 |

### Required Software

- **Node.js** 18.x or later
- **Rust** 1.70 or later
- **Git** (optional, for version control)

### Platform-Specific Dependencies

#### Linux (Ubuntu/Debian)

```bash
# Install system dependencies
sudo apt update
sudo apt install libudev-dev pkg-config build-essential

# Install Node.js (if not installed)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install nodejs

# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env
```

#### macOS

```bash
# Install Homebrew (if not installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install dependencies
brew install pkg-config openssl node

# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env
```

#### Windows

1. Install [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
   - Select "Desktop development with C++"
2. Install [Node.js 18+](https://nodejs.org/)
3. Install [Rust](https://rustup.rs/)
4. Install [USB Serial drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) (if using CP210x USB adapter)

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/OpenHeart.git
cd OpenHeart
```

### 2. Install Node Dependencies

```bash
npm install
```

### 3. Build the Frontend

```bash
npm run build
```

This creates the production frontend in the `build` directory.

### 4. Build and Run (Development)

```bash
# Start the development server
npm run tauri dev
```

This will:
- Compile the Rust backend
- Start the SvelteKit dev server
- Launch the Tauri application window

### 5. Build Production Binary

```bash
# Build for your current platform
npm run tauri build

# The executable will be in:
# - Windows: src-tauri/target/release/openheart.exe
# - macOS: src-tauri/target/release/openheart.app
# - Linux: src-tauri/target/release/openheart
```

## Hardware Setup

### Connecting ESP32 Gateway

1. **Power on ESP32**: Connect ESP32 to computer via USB
2. **Identify Serial Port**:
   - Linux: `ls /dev/ttyUSB*`
   - macOS: `ls /dev/cu.usbserial-*`
   - Windows: Check Device Manager → Ports (COM & LPT)
3. **Configure in App**:
   - Open OpenHeart
   - Go to Settings
   - Select your serial port from dropdown
   - Click "Connect"

### ESP32 Configuration

If you're using custom ESP32 firmware:

1. Flash the firmware to ESP32 (see FIRMWARE.md)
2. Ensure ESP32 is in hotspot mode or connected to same network
3. Configure MQTT broker IP in the app settings

## First Run Checklist

- [ ] App launches without errors
- [ ] Serial port dropdown shows available ports
- [ ] ESP32 is detected when connected
- [ ] Connection status shows "6 devices connected"
- [ ] Band cards display BPM values

## Updating

```bash
# Pull latest changes
git pull origin main

# Rebuild
npm install
npm run build
npm run tauri build
```

## Uninstalling

#### Linux/macOS

```bash
# Remove the application folder
rm -rf OpenHeart

# Optionally remove Rust (if no other projects use it)
rustup self uninstall
```

#### Windows

1. Delete the `OpenHeart` folder
2. Optionally uninstall Rust via Add/Remove Programs

## Running Without Building

If you just want to test without building:

```bash
# Development mode (requires internet for dev server)
npm run tauri dev
```

The app will download dependencies and run in development mode.

## Docker (Optional)

If you prefer Docker:

```dockerfile
FROM node:18 AS builder
RUN npm install -g pnpm
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install
COPY . .
RUN npm run build

FROM rust:1.70 AS tauri
WORKDIR /app
COPY --from=builder /app/build ./build
COPY src-tauri ./src-tauri
RUN cargo build --release --manifest-path ./src-tauri/Cargo.toml

FROM debian:bullseye-slim
COPY --from=tauri /app/src-tauri/target/release/openheart /usr/bin/openheart
RUN chmod +x /usr/bin/openheart
ENTRYPOINT ["openheart"]
```
