# AURORA AT-1 V1.3 — Installed Firmware Backup

## Build Identification

**Build:** `2026-12-27 10:48:24 · IDF v6.1-dirty`

**Firmware:** AURORA AT-1 V1.3  
**Application version:** 1.3.1  
**Main processor:** ESP32-P4  
**Wi-Fi coprocessor:** ESP32-C5  
**ESP-HOSTED version:** 3.1.0

This repository contains a backup of the installed AURORA AT-1 firmware build, captured from the ESP32-P4 main board.

The December 27, 2026 build includes an update of the ESP-HOSTED communication subsystem on both the main processor and the Wi-Fi coprocessor.

## 1. Main Board — ESP32-P4 Update

The ESP32-P4 host firmware was updated and rebuilt with **ESP-HOSTED 3.1.0**.

The updated host firmware includes:

- ESP-HOSTED 3.1.0 host-side integration.
- ESP32-C5 coprocessor communication over SDIO.
- Four-bit SDIO data interface operating at 40 MHz.
- RPC V2 communication.
- Wi-Fi Remote integration.
- Updated network initialization and coprocessor detection.

The P4 host successfully boots with the updated firmware and detects the ESP32-C5 coprocessor.

Runtime diagnostics confirm:

`host=3.1.0 coprocessor=3.1.0 (match)`

This confirms that both sides of the ESP-HOSTED connection are running matching 3.1.0 firmware versions.

## 2. Wi-Fi Coprocessor — ESP32-C5 Update

The ESP32-C5 coprocessor firmware was updated to **ESP-HOSTED 3.1.0**.

The update brings the coprocessor firmware into version alignment with the ESP32-P4 host.

The relevant software components are:

| Component | Version |
|---|---:|
| ESP-HOSTED | 3.1.0 |
| ESP Wi-Fi Remote | 1.6.5 |
| EPPP Link | 1.1.6 |

The active P4–C5 communication interface is SDIO. EPPP Link is present in the dependency environment but is not the active transport for this configuration.

Runtime verification confirmed:

- ESP32-C5 detection by the P4 host.
- Successful ESP-HOSTED initialization.
- Matching host and coprocessor versions.
- Successful Wi-Fi station connection.
- Successful network initialization and IP address acquisition.

## 3. Hardware and Runtime Verification

The installed firmware was tested on the actual ESP32-P4 hardware.

Verified startup and runtime functions include:

- ESP32-P4 hardware detection.
- PSRAM initialization at 200 MHz.
- PSRAM self-test passed.
- ESP-HOSTED initialization completed successfully.
- ESP32-C5 Wi-Fi coprocessor detected.
- Wi-Fi station connection established.
- MicroSD successfully mounted.
- Storage Manager entered the READY state.
- Web interface resources served over HTTP.

The Ethernet IP101 driver was initialized and started. Full Ethernet link, network traffic and automatic Ethernet/Wi-Fi failover still require dedicated validation.

## 4. Network Services Observed

The following services were observed during runtime testing:

**AirPlay 2**
- Receiver initialization completed.
- AirPlay service advertised through mDNS.
- Device name: AURORA AT-1.
- Secure pairing and RTSP session establishment verified.
- Event Channel communication acknowledged.
- PTP clock synchronization achieved.
- AAC stereo 48 kHz audio session decoded and forwarded to the audio output path.

**UPnP**
- SSDP service initialized.
- SSDP available on UDP port 1900.
- HTTP control service initialized on port 1400.

**Bonjour / mDNS**
- AirPlay service advertisement observed.
- Device hostname advertised as `aurora-at1.local`.

These observations confirm startup and selected operational paths. They do not, by themselves, establish complete protocol compliance or full interoperability.

## 5. Storage and Web Interface

The MicroSD subsystem was successfully mounted during startup.

The Storage Manager reported the READY state, and the web interface successfully served its resources.

This build provides a runtime baseline for further development of:

- Unified Storage Manager.
- Web-based file management.
- WebDAV.
- Network storage access.
- Network management and control APIs.

The complete functionality and security of these services require separate feature-level verification.

## 6. Development Status and Verification Boundaries

This firmware image represents an updated and operational AURORA AT-1 V1.3 development build.

The ESP-HOSTED 3.1.0 update on both the ESP32-P4 and ESP32-C5 is confirmed by runtime version matching.

The following areas remain subjects of further implementation, testing or interoperability validation:

- Full Ethernet/Wi-Fi AUTO operation and failover.
- Comprehensive Bonjour / mDNS behavior.
- Complete UPnP AV / DLNA Digital Media Renderer functionality.
- Full OpenHome service implementation.
- Network storage and WebDAV functionality.
- Complete Web API behavior and network lifecycle handling.

The presence of source files or initialized services is not treated as proof of complete protocol implementation.

## 7. Backup Scope

**Backup type:** ESP32-P4 full-flash image  
**Flash capacity:** 16 MiB (16,777,216 bytes)  
**Flash address range:** `0x00000000 – 0x00FFFFFF`  
**Interface:** UART / COM9

The image is intended to preserve the installed ESP32-P4 firmware state associated with the build identifier above.

**Important:** This P4 flash image does not constitute a separate readout of the ESP32-C5 internal flash.

---

**AURORA AT-1 V1.3**  
*Advanced Network Audio Renderer*  
*High-resolution network audio · AirPlay 2 · Native stereo I²S*

Build reference: `2026-12-27 10:48:24 · IDF v6.1-dirty`
