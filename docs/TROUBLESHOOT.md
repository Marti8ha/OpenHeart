# OpenHeart Troubleshooting Guide

Solutions for common issues when setting up and running OpenHeart.

## Quick Diagnostic Checklist

Before diving into specific issues, run through these checks:

- [ ] ESP32 is powered on and connected via USB
- [ ] Serial port is selected in app settings
- [ ] No other app is using the serial port
- [ ] ESP32 firmware is flashed and running
- [ ] WiFi is configured on ESP32 (if using network mode)

---

## Serial Port Issues

### "No Serial Ports Found"

**Symptoms**: Serial port dropdown is empty

**Solutions**:
1. Check ESP32 is connected via USB
2. Try a different USB cable (some are charge-only)
3. Try a different USB port (preferably USB 2.0)
4. Linux: Add user to dialout group:
   ```bash
   sudo usermod -a -G dialout $USER
   # Then log out and back in
   ```
5. Windows: Install [CP210x drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
6. macOS: Install [CH340 drivers](http://www.wch.cn/downloads/CH341SER_MAC_ZIP.html) if using generic USB-serial adapter

### "Port Already in Use"

**Symptoms**: Error message when trying to connect

**Solutions**:
1. Close other apps using the serial port (Arduino IDE, PlatformIO monitor)
2. Check for background processes:
   - Linux: `lsof | grep ttyUSB`
   - macOS: `lsof | grep cu.`
   - Windows: Check Device Manager for open COM ports
3. Restart the application

### "Permission Denied"

**Symptoms**: Cannot open serial port even as root

**Solutions**:
1. Linux: Fix permissions:
   ```bash
   sudo chmod 666 /dev/ttyUSB0
   # Or add user to dialout group (see above)
   ```
2. Check if another process has the port locked

---

## ESP32 Connection Issues

### "ESP32 Not Responding"

**Symptoms**: Connection status shows "Disconnected"

**Solutions**:
1. Verify ESP32 LED is on (power indicator)
2. Check ESP32 serial output in PlatformIO monitor
3. Verify WiFi credentials in `config.h`
4. Check ESP32 can connect to WiFi (check serial monitor)
5. Verify MQTT broker is running on the correct IP
6. Try restarting ESP32 by pressing EN button

### "MQTT Connection Failed"

**Symptoms**: Error in serial monitor: "MQTT connection failed"

**Solutions**:
1. Verify MQTT broker IP in config matches ESP32 AP IP
2. Check WiFi signal strength
3. Ensure no firewall is blocking MQTT port (1883)
4. Try reducing WiFi interference (move closer to router)
5. Check MQTT broker is actually running on ESP32 AP

### BLE Devices Not Found

**Symptoms**: ESP32 serial shows "No devices found"

**Solutions**:
1. Ensure heartrate band is powered on
2. Put heartrate band in pairing mode (check band manual)
3. Check band battery level
4. Move ESP32 closer to bands (within 3 meters)
5. Verify band is not already connected to another device
6. Some bands only advertise when no connection - try disconnecting from phone

---

## Data Display Issues

### BPM Shows "0" or "--"

**Symptoms**: Band cards show no data

**Solutions**:
1. Verify BLE connection to heartrate band (check ESP32 serial)
2. Ensure heartrate band is actively worn
3. Some bands need a few seconds to start sending data
4. Check band is not in "sleep" mode

### Data Updates Slowly

**Symptoms**: BPM updates more than 1 second apart

**Solutions**:
1. Lower refresh rate in settings (minimum 50ms)
2. Check USB connection quality
3. Reduce number of connected bands if overload
4. Use shorter USB cable to reduce latency

### Charts Not Rendering

**Symptoms**: uPlot charts show blank or error

**Solutions**:
1. Ensure uPlot is installed: `npm install uplot`
2. Check browser console for JavaScript errors
3. Verify data format matches expected structure
4. Try refreshing the page

---

## Database Issues

### "Database Error" on Startup

**Symptoms**: App won't start or shows error

**Solutions**:
1. Delete existing database file:
   - Linux: `~/.local/share/openheart/openheart.db`
   - macOS: `~/Library/Application Support/openheart/openheart.db`
   - Windows: `%APPDATA%\openheart\openheart.db`
2. Check disk space
3. Check write permissions to app data directory

### Export Fails

**Symptoms**: CSV/JSON export produces empty or corrupt file

**Solutions**:
1. Ensure date range has data
2. Check write permissions to export location
3. Try different export location (desktop)
4. Check disk space

---

## Build Issues

### "npm install" Fails

**Solutions**:
1. Clear npm cache: `npm cache clean --force`
2. Delete node_modules: `rm -rf node_modules`
3. Reinstall: `npm install`
4. Check Node.js version: `node --version` (needs 18+)

### "cargo build" Fails

**Solutions**:
1. Update Rust: `rustup update`
2. Check Rust version: `rustc --version` (needs 1.70+)
3. Clear Cargo cache: `cargo clean`
4. Rebuild: `cargo build`
5. Check for missing system dependencies (see INSTALL.md)

### Tauri Build Errors

**Solutions**:
1. Ensure all system dependencies are installed
2. Try building in debug mode first: `npm run tauri build --debug`
3. Check if Antivirus is blocking (Windows)
4. Verify no other Tauri instances are running

---

## Performance Issues

### High CPU Usage

**Solutions**:
1. Reduce chart update frequency
2. Lower number of visible bands
3. Close other applications
4. Check for memory leaks (Task Manager)

### App Freezes

**Solutions**:
1. Check data influx rate isn't too high
2. Increase refresh rate in settings
3. Restart application
4. Check system memory usage

---

## Getting More Help

### Enable Debug Logging

1. Edit `src-tauri/tauri.conf.json`:
   ```json
   {
     "build": {
       "debug": true
     }
   }
   ```
2. Run `npm run tauri dev`
3. Check terminal for debug output

### Collect Debug Information

When reporting an issue, include:

1. **App version**: Check app settings or package.json
2. **Operating system**: e.g., "Ubuntu 22.04"
3. **Hardware**: ESP32 model, USB adapter
4. **Steps to reproduce**: What you did leading up to the error
5. **Error messages**: Full error text from app and console
6. **Logs**: Serial output from ESP32 (if applicable)

### Report Issues

Create an issue on GitHub with the debug information above.
