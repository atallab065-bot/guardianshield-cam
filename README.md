# GuardianShield — Women & Children Safety Device & ESP32-CAM SD Viewer

A web dashboard for monitoring safety alerts, pulse data, location tracking, Wi-Fi disconnect warnings, and ESP32-CAM SD card images over Wi-Fi.

## Live Website
- **Main URL:** `https://muthugowdasm-afk.github.io/<your-repo-name>/`
- **ESP32-CAM SD Gallery (if separate):** `https://muthugowdasm-afk.github.io/<your-repo-name>/esp-sd.html`

## Features
- **Account Sign-In:** Demo login (`98765` / `12345`) to access the dashboard.
- **Health & Push Button Monitor:** Real-time pulse rate display with live waveform and Arduino Uno panic button simulation.
- **ESP32-CAM Wi-Fi & SD Card Viewer:** Connect to an ESP32-CAM over local Wi-Fi, view live stream or simulated feed, and browse SD card images in **Small (Thumbnail)** or **Large (Full View)** mode with download support.
- **Location Access (PIN Protected):** Displays hardware GPS coordinates and unlocks phone geolocation with PIN `123456`.
- **AI Risk Check & 30s SOS Timer:** Multi-sensor alert check with a 30-second countdown to cancel or dispatch immediately.
- **Wi-Fi Scanner & Disconnect Alarm:** Lists surrounding networks and triggers an audio alert on disconnection.

## Setup on GitHub Pages
1. Place `index.html` (and `esp-sd.html`, if used) in the root of your repository.
2. Go to **Settings** -> **Pages** in your GitHub repository.
3. Under **Build and deployment** -> **Source**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, and save.
4. Wait 1–2 minutes for the site to publish, then open the live URL.

## Connecting ESP32-CAM Over Wi-Fi
- Ensure your computer or phone and the ESP32-CAM are connected to the same local Wi-Fi network.
- Enter your ESP32-CAM IP address (for example, `http://192.168.1.50`) in the camera/SD card section.
- Note: Because GitHub Pages runs over `https://` while local ESP32-CAM servers usually run over `http://`, your browser may require allowing insecure/mixed content for the site or testing locally.
