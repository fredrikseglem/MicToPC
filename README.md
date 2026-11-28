# MicToPC

Ever used your favorite pair of headphones in an online class or meeting?

Chances are that they couldn't hear you particularly well. Unless you have an actual mic boom on your headset (like a gamer or a call-center employee), the microphones on regular headphones and earbuds are placed far away from your mouth—because they are built for music quality, active noise canceling (ANC), and portability 95% of the time. Plus, using a Bluetooth headset's built-in mic forces Windows into low-quality Hands-Free audio mode.

With **MicToPC**, you can speak right into the microphone on your Android phone *(with Wear OS smartwatch support coming in v1.1)*—giving you clear voice quality and reliable connectivity while letting you keep using your favorite headphones as pure listening devices with full stereo sound and ANC enabled.

---

## Features (v1.0)

- **Automatic Transport Failover:** Seamlessly switches between **USB** (lowest latency), **Wi-Fi UDP** (wireless), and **Bluetooth RFCOMM** (fallback) without dropping audio.
- **Zero-Config Windows Installer:** Automatically installs the required virtual audio driver (**VB-Audio Virtual Cable**), configures Windows Firewall rules, and manages USB tunneling.
- **48 kHz PCM Audio:** Streams clear, uncompressed microphone audio directly into Discord, OBS, Zoom, Teams, or any Windows app.
- **Live Monitoring & Device Status:** Real-time connection status, active transport badge, and audio level feedback on both PC and Android.

---

## Downloads

Go to the [**Releases**](../../releases) page and download:

1. **Windows PC:**
   - **`MicToPC-Setup.exe`** *(Recommended)* – Full installer that sets up the receiver, VB-Audio Virtual Cable, and firewall rules automatically.
   - **`MicToPC-Receiver.exe`** *(Portable)* – Standalone executable (requires manual VB-Cable installation and firewall permission).
2. **Android Phone:**
   - **`app-release.apk`** – Android app (Android 10+ recommended).

---

## Quick Start Guide

### 1. Set Up Your Windows PC
1. Download and run **`MicToPC-Setup.exe`**.
   - Follow the on-screen prompts. The installer will automatically install **VB-Audio Virtual Cable** and allow **MicToPC** through Windows Firewall.
   - *(Note: If Windows asks you to reboot after installing the virtual audio driver, restart your PC before continuing.)*
2. Launch **MicToPC Receiver** from your Start Menu or Desktop.
3. Verify that the output device is set to **`CABLE Input (VB-Audio Virtual Cable)`**.

### 2. Install & Pair Your Android Phone
1. Transfer **`app-release.apk`** to your Android phone and tap to install it *(enable "Install from unknown sources" if prompted)*.
2. Pair your phone and Windows PC via **Bluetooth** once in Windows Settings *(used for automatic discovery and handshake)*.
3. Open **MicToPC** on your phone, grant **Microphone** and **Nearby Devices / Bluetooth** permissions, and select your PC from the paired devices list.

### 3. Start Streaming Audio
1. Tap **Start Microphone** in the Android app.
2. On your PC, the **Phone (Android)** status card will turn green and show the active connection type:
   - **Wi-Fi UDP:** Default wireless mode (requires phone and PC to be on the same Wi-Fi network).
   - **USB:** Automatically engages if you plug in a USB cable *(requires **USB Debugging** enabled in Android Developer Options)*.
   - **BT RFCOMM:** Automatic fallback if Wi-Fi is unavailable.
3. Open **Discord, OBS, Zoom, Teams, or Windows Sound Settings** and select **`CABLE Output (VB-Audio Virtual Cable)`** as your microphone input.

---

## Connection Modes Explained

| Mode | Requirements | Best For |
| :--- | :--- | :--- |
| **USB** | USB cable + Android USB Debugging enabled | Lowest possible latency and zero wireless interference |
| **Wi-Fi UDP** | Phone and PC on the same local network | Everyday wireless use with high audio quality |
| **Bluetooth RFCOMM** | Standard Bluetooth pairing | Quick use on the go when no Wi-Fi or cable is available |

---

## Troubleshooting

- **Stuck on Bluetooth (`BT RFCOMM`) instead of Wi-Fi UDP:**
  - Make sure both your phone and PC are connected to the same Wi-Fi network (not Guest Wi-Fi or mobile hotspot isolation).
  - If you used the portable `.exe`, ensure **UDP port `50005`** is allowed in Windows Defender Firewall.
- **USB mode does not activate when plugging in a cable:**
  - Enable **Developer Options** on your Android phone (*Settings → About phone → tap Build number 7 times*), turn on **USB Debugging**, and accept the *"Allow USB debugging"* prompt on your phone screen.
- **No sound in Discord / OBS / Zoom:**
  - Confirm that **MicToPC Receiver** outputs to **`CABLE Input`**, and your voice/recording app listens to **`CABLE Output`**.
  - Check that the Windows volume level for `CABLE Output` is not muted in *Windows Sound Settings → More sound settings → Recording*.
