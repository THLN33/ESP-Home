# ESPHome OpenThread Experiments (ESP32-H2 & ESP32-C6)

This repository contains basic [ESPHome](https://esphome.io/) configuration files to test **OpenThread** connectivity on Espressif's 802.15.4-capable SoCs: the **ESP32-H2** and **ESP32-C6**.

Both configurations use the `esp-idf` framework and have IPv6 enabled to support native Thread networking.

---

## 🛠️ Hardware Overview

| Feature | ESP32-H2 (Generic) | ESP32-C6 (DevKitM-1) |
| :--- | :--- | :--- |
| **Connectivity** | Thread, Zigbee, BLE | Wi-Fi 6, Thread, Zigbee, BLE |
| **Status LED (Blue)** | `GPIO13` | `GPIO15` |
| **Addressable RGB LED** | `GPIO08` (1x WS2812) | `GPIO08` (1x WS2812) |
| **Boot Button (BP BOOT)**| `GPIO09` (Inverted) | `GPIO09` (Inverted) |

---

## 📂 Files Included

* **`test-esp32h2-thread.yaml`**: Configuration for a generic ESP32-H2 Supermini board.
* **`test-esp32c6-thread.yaml`**: Configuration for the Espressif ESP32-C6 Supermini board.

---

## 🔑 Configuration & Setup Details

Before compiling, you must replace the placeholders in the YAML files for **API Encryption** and **OpenThread TLV**.

### 1. API Encryption Key
The `api.encryption.key` secures communication between ESPHome and Home Assistant.
* **How to generate one:** You can generate a random 32-byte base64 key using the ESPHome dashboard or via terminal:
  ```bash
  openssl rand -base64 32


* Ensure you have your secrets configured in a `secrets.yaml` file in the same directory:

```yaml
MySecretKey: "your_ota_password_here"


