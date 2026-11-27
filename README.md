# 🍲 Potluck Android

Serverless peer-to-peer screen-time pact app for Android that lets friend groups share daily app budgets, enforce focus locks, and chat over encrypted direct links with zero central servers.

[![Release](https://img.shields.io/github/v/release/Imagiyy/Potluck-Android?style=for-the-badge&color=15803d)](https://github.com/Imagiyy/Potluck-Android/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Imagiyy/Potluck-Android/releases)
[![Transport](https://img.shields.io/badge/Sync-Iroh%20P2P%20QUIC-0f766e?style=for-the-badge)](#architecture--privacy)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge)](#license--contact)

| Dashboard | App Picker | Lock Overlay |
| :---: | :---: | :---: |
| ![Potluck Dashboard](https://github.com/Imagiyy/Potluck-Android/releases/download/v1.0.42/potluck-dashboard.png) | ![Potluck App Picker](https://github.com/Imagiyy/Potluck-Android/releases/download/v1.0.42/potluck-app-picker.png) | ![Potluck Block Screen](https://github.com/Imagiyy/Potluck-Android/releases/download/v1.0.42/potluck-block-screen.png) |

<details>
<summary>📸 Preview in-pact group chat &amp; serverless P2P architecture diagram</summary>

![Potluck Chat Feed](https://github.com/Imagiyy/Potluck-Android/releases/download/v1.0.42/potluck-chat.png)

![Potluck Architecture Diagram](https://github.com/Imagiyy/Potluck-Android/releases/download/v1.0.42/potluck-architecture.png)

</details>

---

## ⚡ Quickstart & Downloads

Download the latest signed APK from [GitHub Releases](https://github.com/Imagiyy/Potluck-Android/releases) (`v1.0.42` is tagged `latest` for Iroh P2P stability):

| Release | Asset | Size | Highlights | Download |
| :--- | :--- | ---: | :--- | :--- |
| **`v1.0.42`** *(Latest)* | `app-release.apk` | 14.85 MiB | Iroh P2P relay `online()` startup fix + midnight usage fixes | [Download v1.0.42](https://github.com/Imagiyy/Potluck-Android/releases/download/v1.0.42/app-release.apk) |
| **`v1.2.0`** *(UPI-Safe)* | `app-release.apk` | 14.81 MiB | Removes Accessibility Service for UPI/banking compatibility | [Download v1.2.0](https://github.com/Imagiyy/Potluck-Android/releases/download/v1.2.0/app-release.apk) |

<details>
<summary>🛠️ Installation steps, permissions setup, and SHA-256 verification checksums</summary>

### Installing on Android
1. Download `app-release.apk` on your Android 8.0+ device.
2. Tap the downloaded `app-release.apk` file and allow **Install unknown apps** if prompted.
3. Grant **Usage Access**, **Display over other apps**, and **Battery Optimization Exemption** so P2P background sync remains active.
4. Create a pact and share the invite code, or join an existing group.

### Official SHA-256 Checksums
| Release Tag | Asset | SHA-256 Digest |
| :--- | :--- | :--- |
| `v1.0.42` | `app-release.apk` | `4a8315b52ade1f2b39491a25a3f328e10e1d2b62f62cc7b53986c683690ed724` |
| `v1.2.0` | `app-release.apk` | `405712c04659907ab77627074cd0271fa3ea9a07676557e0452c345e4299e157` |

</details>

---

## ✨ Key Features

- **Serverless P2P Sync:** Direct encrypted peer-to-peer state exchange via Iroh QUIC relays — zero accounts, cloud databases, or hosting cost.
- **Shared Daily Budget Pool:** Friends contribute to a collective screen-time pool; monitored apps lock automatically when the shared pool runs out.
- **Real-Time Breakdown & Group Chat:** Live per-member usage tracking alongside an in-pact encrypted chat feed.
- **Accurate Rollover Tracking:** Handles local midnight resets and Samsung `UsageStatsService` rollover alignment reliably.

---

## 🛡️ Architecture & Privacy

- **Zero Cloud Storage:** Pact logs and messages stay inside encrypted SQLCipher storage on-device and sync directly between pact peers.
- **Cryptographic Signatures:** All events are sealed and signed with Ed25519 device keys via Google Tink.
- **Release-Only Repository:** This public repository hosts compiled Android APKs and release notes only.

---

## 📄 License & Contact

Licensed under the **Apache License 2.0** © 2026 [Imagiyy](https://github.com/Imagiyy).

- **Bug Reports & Support:** Open an issue in [Imagiyy/Potluck-Android/issues](https://github.com/Imagiyy/Potluck-Android/issues)
- **Direct Contact:** [zuwiabrar@gmail.com](mailto:zuwiabrar@gmail.com)
