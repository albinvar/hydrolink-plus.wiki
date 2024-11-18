# HydroLink Plus Over-the-Air (OTA) Updates

## Table of Contents
1. [Introduction](#introduction)
2. [Key Features](#key-features)
3. [OTA Update Workflow](#ota-update-workflow)
    - [Firmware Update Check](#firmware-update-check)
    - [Firmware Download and Verification](#firmware-download-and-verification)
    - [Update Installation and Rollback](#update-installation-and-rollback)
4. [Implementation Details](#implementation-details)
    - [Firmware Update API](#firmware-update-api)
    - [Configuration for OTA](#configuration-for-ota)
5. [Diagrams](#diagrams)
6. [Testing and Validation](#testing-and-validation)
7. [Conclusion](#conclusion)

---

## Introduction

Over-the-Air (OTA) Updates are a critical feature of HydroLink Plus, allowing firmware updates to be deployed remotely. This eliminates the need for manual interventions, reduces downtime, and ensures that all meters are running the latest and most secure software.

---

## Key Features

1. **Remote Updates**: Apply firmware updates to devices from the central Authority Server.
2. **Secure Transfers**: Updates are encrypted and authenticated to prevent tampering.
3. **Rollback Mechanism**: Automatically reverts to the previous firmware version if the update fails.
4. **Version Management**: Tracks firmware versions to ensure compatibility across devices.
5. **Minimal Downtime**: Devices remain operational during non-critical parts of the update process.

---

## OTA Update Workflow

The OTA update process is divided into three key phases:

### Firmware Update Check

1. The ESP32 periodically sends a request to the Authority Server to check for updates.
2. The server responds with metadata about the latest firmware version, including:
   - Version number
   - Release notes
   - Download URL

Example Request:
```http
GET /api/ota/check HTTP/1.1
Authorization: Bearer <device_token>
```

Example Response:
```json
{
    "status": "update_available",
    "version": "1.1.0",
    "release_notes": "Bug fixes and performance improvements.",
    "update_url": "https://updates.hydrolinkplus.com/firmware/1.1.0.bin"
}
```

### Firmware Download and Verification

1. The ESP32 downloads the firmware from the provided URL in chunks to ensure reliability.
2. The firmware is stored in a secure, temporary partition.
3. A checksum or hash (e.g., SHA-256) is calculated to verify the integrity of the downloaded firmware.

### Update Installation and Rollback

1. After verification, the ESP32 flashes the new firmware to the active partition.
2. The system reboots and runs the new firmware.
3. If the update fails or the device becomes unresponsive, the bootloader reverts to the previous version stored in a backup partition.

---

## Implementation Details

### Firmware Update API

The Authority Server provides an endpoint to manage OTA updates.

- **Endpoint**: `/api/ota/check`
- **Method**: `GET`
- **Headers**:
  - `Authorization: Bearer <device_token>`
- **Response**:
    ```json
    {
        "status": "update_available",
        "version": "1.1.0",
        "update_url": "https://updates.hydrolinkplus.com/firmware/1.1.0.bin"
    }
    ```

### Configuration for OTA

1. **Partition Table**:
   - Ensure the ESP32 partition table includes space for:
     - Factory Firmware
     - OTA_0 (current firmware)
     - OTA_1 (new firmware)
     - NVS (Non-Volatile Storage)

   Example Partition Table:
   ```plaintext
   nvs,      data, nvs,     0x9000,  0x5000
   otadata,  data, ota,     0xe000,  0x2000
   phy_init, data, phy,     0x10000, 0x1000
   factory,  app,  factory, 0x20000, 1M
   ota_0,    app,  ota_0,   0x120000, 1M
   ota_1,    app,  ota_1,   0x220000, 1M
   ```

2. **Firmware Configuration**:
   - Enable OTA features in `menuconfig`:
     ```bash
     idf.py menuconfig
     ```
     Navigate to `Partition Table` and configure OTA partitions.

3. **Secure Boot and Encryption**:
   - Enable flash encryption and secure boot to prevent unauthorized firmware installation.

---

## Diagrams

### OTA Update Workflow Diagram
```mermaid
graph TD;
    A[ESP32 Device] -->|Check for Updates| B[Authority Server];
    B -->|Update Available| C[Send Metadata];
    C --> D[ESP32 Downloads Firmware];
    D --> E[Verify Firmware Integrity];
    E -->|Valid| F[Install Firmware];
    E -->|Invalid| G[Abort and Log Error];
    F --> H[Reboot and Run New Firmware];
    H -->|Failure Detected| I[Rollback to Previous Version];
```

### Partition Layout Diagram
```mermaid
graph TD;
    A[Flash Memory] --> B[NVS Partition];
    A --> C[OTA Data];
    A --> D[OTA_0];
    A --> E[OTA_1];
    A --> F[Factory Firmware];
```

---

## Testing and Validation

### Pre-deployment Testing

1. **Simulated Updates**:
   - Test OTA updates with different firmware versions in a controlled environment.
2. **Network Interruption Simulation**:
   - Verify the system handles incomplete downloads gracefully and retries appropriately.

### Post-deployment Validation

1. **Update Logs**:
   - Check logs for successful updates or errors:
     ```plaintext
     [OTA] Downloading firmware version 1.1.0...
     [OTA] Firmware verified successfully.
     [OTA] Update complete. Rebooting...
     ```
2. **Device Stability**:
   - Monitor devices for consistent operation after updates.