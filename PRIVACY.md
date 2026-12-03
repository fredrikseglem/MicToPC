# Privacy Policy for MicToPC

**Last updated:** December 3, 2026

MicToPC ("the App", "we", "our") is developed and operated by Fredrik Seglem. This Privacy Policy explains how MicToPC handles information when you use the MicToPC Android/Wear OS application and the MicToPC Windows Receiver.

## 1. No External Data Collection or Cloud Storage
MicToPC is designed to operate strictly locally between your mobile device and your Windows PC.
- **Audio Data:** Microphone audio is captured solely while you actively start streaming and is transmitted directly to your paired Windows PC over your local USB connection, local Wi-Fi network, or direct Bluetooth link. Audio is never recorded, stored on disk, or sent to any external server or third party.
- **No Accounts or Tracking:** MicToPC does not require user accounts, does not collect personally identifiable information (PII), and contains no third-party analytics, advertising SDKs, or behavioral tracking.

## 2. Permissions Used and Why
To establish a direct local connection and stream microphone audio, MicToPC requests the following device permissions:
- **Microphone (`RECORD_AUDIO` & `FOREGROUND_SERVICE_MICROPHONE`):** Required to capture real-time audio from your device microphone and stream it to your Windows PC while the foreground service notification is active.
- **Bluetooth (`BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN`):** Used to pair with and stream audio over RFCOMM/SPP to your Windows PC when selected or used as a fallback link.
- **Local Network & Wi-Fi (`INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE`):** Used exclusively for local network discovery (mDNS) and encrypted/authenticated local streaming (UDP/TCP) between your phone and PC on the same local network.
- **Notifications (`POST_NOTIFICATIONS`):** Required on Android 13+ to display the persistent status notification while microphone streaming is active.

## 3. Local Pairing Configuration
Pairing details (such as your PC's local IP address, Bluetooth MAC address, and a locally generated cryptographic authentication key) are stored exclusively in private app storage on your devices to allow automatic reconnection. You can clear this data at any time by clearing the app's storage or uninstalling the app.

## 4. Third-Party Services
MicToPC does not share any data with third parties. App distribution and crash diagnostics (if opted in through your device settings) are governed by Google Play and Microsoft Store platform policies.

## 5. Children's Privacy
MicToPC does not knowingly collect any personal data from anyone, including children under the age of 13.

## 6. Changes to This Privacy Policy
We may update this Privacy Policy if new features are added. Any updates will be posted at this URL with an updated revision date.

## 7. Contact
If you have any questions about this Privacy Policy, you can contact the developer via GitHub:
- **Developer:** Fredrik Seglem
- **GitHub:** https://github.com/fredrikseglem/MicToPC
