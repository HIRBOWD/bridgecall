<p align="center">
  <a href="README.md">🇺🇸 English</a> •
  <a href="README.fa.md">🇮🇷 فارسی</a>
</p>

<h1 align="center">BridgeCall</h1>

<p align="center">
  <strong>The Security-First Wireless Dual-SIM Bridge for iPhone & Android — End-to-End AES-256-GCM Encrypted, 100% Offline, Zero Cloud, Zero Telemetry.</strong>
</p>

<div align="center">

  [![Release](https://img.shields.io/badge/Release-v1.0.0-007AFF?style=for-the-badge)](https://github.com/HIRBOWD/bridgecall/releases)
  [![Encryption](https://img.shields.io/badge/Security-AES--256--GCM_E2EE-brightgreen?style=for-the-badge&logo=shield&logoColor=white)](#security-architecture)
  [![Privacy](https://img.shields.io/badge/Privacy-Zero_Cloud_%26_Zero_Telemetry-success?style=for-the-badge)](#security-architecture)
  [![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
  [![Platform](https://img.shields.io/badge/Platform-iOS_%7C_Android-lightgrey?style=for-the-badge&logo=apple&logoColor=white)]()
  [![Connection](https://img.shields.io/badge/Link-BLE_%2B_Local_Audio-2CA5E0?style=for-the-badge&logo=bluetooth&logoColor=white)]()

</div>

---

## Security Architecture

**BridgeCall is engineered from the ground up to be one of the most private and secure SMS & call bridges ever built.** Unlike cloud-forwarding apps that route your OTPs, bank alerts, and personal calls through third-party servers, **no data ever leaves your two paired devices.**

| Layer | Implementation | Why It Matters |
| :--- | :--- | :--- |
| **End-to-End Encryption** | **AES-256-GCM** (256-bit key, 12-byte random nonce, 16-byte auth tag) via native Apple `CryptoKit` & Android `BridgeCrypto.kt` | Every message, control command, and audio frame is both encrypted and tamper-proof |
| **Out-of-Band Key Exchange** | **QR Code Pairing** (`bridgecall://pair?k=<32-byte key>`) | Your 256-bit master key is transferred directly camera-to-screen — never broadcast in plaintext over Bluetooth |
| **Encrypted Call Audio** | Authenticated **L2CAP** binary frames carrying encrypted voice payloads | Protects live call audio streaming against eavesdropping and injection |
| **Zero Cloud / Zero Servers** | **100% Direct Local Link** over Bluetooth LE & local network | No accounts, no backend servers, no logs stored in the cloud, nothing to leak or breach |
| **Zero Telemetry** | No analytics SDKs, no trackers, no ad networks | Your SMS messages, contacts, and call history stay strictly on your hardware |
| **Tamper-Verified Releases** | Published **SHA-256** checksums for both IPA & APK | Independently verify every downloaded binary before installing |

> **Your OTPs and bank alerts are never uploaded anywhere.** Pairing keys stay stored locally on your devices and can be cleared at any time.

---

## Direct Download

<div align="center">

<table style="width: 100%; border-collapse: collapse; text-align: center;">
  <thead>
    <tr style="background: rgba(255, 255, 255, 0.05); border-bottom: 2px solid rgba(255, 255, 255, 0.1);">
      <th style="padding: 16px; width: 50%; text-align: center;">iPhone (iOS)</th>
      <th style="padding: 16px; width: 50%; text-align: center;">Android (Companion Server)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 20px 14px; vertical-align: top;">
        <strong>BridgeCall for iOS</strong><br>
        <small style="opacity: 0.75;">iOS 17.0+ • Release IPA (7.8 MB)</small><br><br>
        <a href="https://github.com/HIRBOWD/bridgecall/releases/latest/download/Runner.ipa">
          <img src="https://img.shields.io/badge/Download-Runner.ipa-007AFF?style=for-the-badge&logo=apple&logoColor=white" alt="Download iOS">
        </a><br><br>
        <small style="opacity: 0.85;">Install via AltStore, Sideloadly, or TrollStore</small>
      </td>
      <td style="padding: 20px 14px; vertical-align: top;">
        <strong>BridgeCall for Android</strong><br>
        <small style="opacity: 0.75;">Android • Release APK (137 MB)</small><br><br>
        <a href="https://github.com/HIRBOWD/bridgecall/releases/latest/download/app-release.apk">
          <img src="https://img.shields.io/badge/Download-app--release.apk-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Download Android">
        </a><br><br>
        <small style="opacity: 0.85;">Runs Encrypted BLE GATT Server & Foreground Service</small>
      </td>
    </tr>
  </tbody>
</table>

</div>

---

## Key Features

- **iMessage-Style SMS UI:** Native-feeling chat screen with curved bubbles, Liquid Glass controls, drag-to-switch bottom tab bar, and smooth keyboard tracking.
- **Dual-SIM Control:** See which SIM received a message and choose which Android SIM to use for replies and outgoing calls.
- **Smart OTP Detection:** Automatically extracts Persian & English verification codes (`123-456`, `G-123456`, bank dynamic passwords) with one-tap copy, while filtering out amounts, dates, and tracking codes.
- **Clickable Links in SMS:** Detects URLs in incoming and outgoing messages and opens them directly in Safari.
- **Calls & CallKit Integration:** Incoming/outgoing call alerts on iOS, deduplicated call history, responsive dialpad, and per-contact history sheet (calls & messages).
- **Private & Offline by Design:** Direct QR pairing and encrypted BLE communication between your own devices — no internet or third-party server.

---

## Step-by-Step Setup Guide

### 1. Set Up Android (Sender / Bridge Server)
1. Download and install **`app-release.apk`** on your Android phone (enable *Install unknown apps* if prompted).
2. Open **BridgeCall** and grant the required permissions:
   - **SMS** (read & receive messages)
   - **Phone & Call Log** (detect incoming/outgoing calls & caller ID)
   - **Bluetooth / Nearby Devices** (connect to your iPhone)
   - **Notifications** (keep the background service running)
3. *(Recommended)* Allow **Unrestricted Battery Usage** so Android doesn't kill the service in the background.
4. Tap **Start Service** — a **QR Code** will appear on screen containing your encrypted 256-bit pairing key.

### 2. Install on iPhone (iOS Receiver)
Since `Runner.ipa` is an unsigned Release build, install it using one of these tools:
- **Sideloadly** (Windows / macOS): Connect iPhone → drag `Runner.ipa` → enter your Apple ID → click **Start**.
- **AltStore** (Windows / macOS): Open AltStore on iPhone → tap **+** → select `Runner.ipa`.
- **TrollStore** (supported iOS versions): Share `Runner.ipa` directly to TrollStore to install permanently.

> After installing with a free Apple ID (Sideloadly / AltStore), go to:  
> **Settings → General → VPN & Device Management →** tap your Apple ID → **Trust**.  
> On iOS 16+, also enable **Settings → Privacy & Security → Developer Mode**.

### 3. Pair Both Devices (Secure QR Exchange)
1. Open **BridgeCall** on your iPhone and allow **Bluetooth**, **Notifications**, and **Camera** permissions.
2. Go to the **Connection** tab.
3. Scan the **QR Code** displayed on your Android phone.
4. Wait a few seconds until the status turns **Connected**. Your SMS messages, contacts, and calls will now sync securely over encrypted Bluetooth LE.

### 4. Daily Usage Tips
- **Switching SIMs:** When both SIMs are active on Android, a compact **SIM 1 / SIM 2** pill appears above the chat box and keypad.
- **Copying OTP Codes:** Verification codes automatically show a one-tap **Copy** pill under the message bubble.
- **Opening Links:** Tap any blue underlined URL inside an SMS bubble to open it directly in Safari.
- **Contact History:** Tap a contact's avatar or name at the top of a chat to view their calls and messages.

### Troubleshooting
- **Not connecting?** Make sure Bluetooth is ON on both phones, the Android service is **Active**, and both devices are within range.
- **Free Apple ID expiration?** Apps signed with a free Apple ID expire every 7 days — refresh via AltStore or re-install with Sideloadly.
- **Calls/SMS delayed on Android?** Disable battery optimization for BridgeCall in Android Settings.

---

## File Verification (SHA-256)

```text
Runner.ipa      : bb4a2800ed9d45671a3720e1a462c5f10445d8231c4cdcc5386509dc101e39a2
app-release.apk : 5a1abaaba318e81ed26d78cae098ee426e325554c69ea42279b11a11968c94a6
```
