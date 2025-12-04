# 🦷 Blacktooth Project: Next Steps

## ✅ Current Status (v0.3)
- **Client:** Fully functional PWA with "Cyberpunk" aesthetics.
- **Features:**
  - 💬 Encrypted P2P Chat
  - 📁 File Transfer
  - 🎤 Voice Chat
  - 📟 Retro UI (Typing effects, SFX, Matrix Rain)
  - 🆔 Identity Glitch Art
- **Testing:** Verified working via "Manual Mode" (Copy/Paste JSON) over the internet.

## 🚧 Hardware Implementation (Pending)
The software logic is proven. The next phase is replacing the "Manual Copy/Paste" with the "Physical Handshake" using ESP32 dongles.

### 1. Acquire Hardware
- **Recommended:** ESP32-C3 or ESP32-S3 (Better BLE 5.0 support).
- **Quantity:** 2 units (for full "Magic Hop" testing), or 1 unit (for "Dead Drop" testing).

### 2. Flash Firmware
- **Source:** `firmware/main.cpp`
- **Tools:** Arduino IDE or PlatformIO.
- **Dependencies:**
  - `BLEDevice` (Standard ESP32 lib)
  - `esp_now` (Standard ESP32 lib)
  - `WiFi` (Standard ESP32 lib)
- **Action:** Flash the *same* code to both ESP32 units. They will automatically peer with each other via ESP-NOW.

### 3. Field Test (The "Magic Hop")
1.  Power up both ESP32s (USB bank or battery).
2.  Open Client on Device A -> Connect to Dongle A.
3.  Open Client on Device B -> Connect to Dongle B.
4.  **Device A:** Click "Create Offer".
    - *Data Path:* Browser -> BLE -> Dongle A -> **ESP-NOW (Wireless)** -> Dongle B -> BLE -> Browser B.
5.  **Device B:** App should automatically detect the Offer and send the Answer back the same way.
6.  **Result:** "Cosmic Channel Open" without typing a single character.

### 4. Deployment
- Host the `client/` folder on a static site provider (GitHub Pages, Vercel, Netlify).
- **Requirement:** Must be served over **HTTPS** for Web Bluetooth and WebRTC to work.
- **Goal:** Load the page once on your phone, then use it offline in the field (PWA capability).

## 🔮 Future Ideas
- **OLED Screen on Dongle:** Display the "Glitch Art" fingerprint directly on the hardware.
- **LoRa Layer:** Replace ESP-NOW with LoRa (SX1262) for kilometer-range signaling.
- **Mesh Networking:** Allow the signal to hop through multiple Blacktooth dongles to find the target.
