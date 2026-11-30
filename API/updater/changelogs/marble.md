## 2026-11-30

### Highlights
- **Pixel Even Dimmer**: Lower brightness at night directly from the main slider (replaces Extra Dim, works with auto-brightness).
- **30 Hz AOD**: Always-On Display now runs at 30 Hz with OLED idle mode to save battery.
- **HDR10+ & Ultra HDR**: Hardware HDR10+, Ultra HDR, and hardware HDR/Display P3 tone-mapping (instead of falling back to GPU).
- **Auto-brightness**: Smoother brightness changes and screen-light compensation for the under-display sensor.
- **Smoothness & Touch**: Better 120 Hz tuning from boot, smoother notification shade and launcher, higher native touch precision, lower latency, and faster touch wake.
- **Charging & Battery**: Added 3 charging speed modes (`Settings > Battery`) and real battery health reporting.
- **Vibrations**: Stock-matched haptic effects, scroll/text feedback, and keyboard vibration slider.

### Other changes
- **Touchscreen**: Added charger anti-interference mode, proper deep sleep in pocket mode, and gesture fixes.
- **Display**: Added LiveDisplay Picture adjustment (`Settings > Display`), reduced refresh-rate flicker on `36-02-0a` panels, synced `36-0d-0b` panel init with stock, and fixed unnecessary CPU/GPU high-frequency locks for better battery life.
- **Wi-Fi**: Enabled Dual-STA for faster network switching.
- **GPS**: Aligned GPS config with stock for faster and more accurate locks.
- **Fingerprint & Sensors**: Improved AOD/screen-off power handling for the fingerprint sensor and minor sensor fixes.

### Notes
- **OTA / Dirty flash**: Available via `Settings > System > System update` from the 25/11 build, or via dirty flash.
- **Clean flash**: Required from other ROMs (use the latest PixelOS Recovery).

---

## 2026-11-25

### Highlights
- **OTA Updates**: Added built-in PixelOS Updater (`Settings > System > System update`) with streaming A/B updates.
- **Dolby Vision**: Added hardware-accelerated Dolby Vision AIDL decoding and advertised Dolby Vision HDR capability to apps.
- **Smoothness & Performance**: Added ADPF CPU hints and FlingBoost scroll boost in Power HAL, re-enabled SurfaceFlinger HWC prediction and auto-latching, tuned 120 Hz phase offsets, WALT/input boost, ZRAM (6 GB cap, swappiness 60) and UFS (`mq-deadline`), fixed missing `ukee` perf/power configs, and enabled `armv8-5a` + `cortex-a76` ART optimization.
- **Bypass Charging UI**: Now shows the native Pixel Battery Defender shield icon and status card while bypass charging is active.

### Fixes & Improvements
- **Dolby Atmos**: Updated app to Material 3 Expressive UI, fixed Dolby OFF bypass toggle, bypassed DAP during calls/VoIP, and fixed Stereo Widening slider.
- **Bluetooth Audio**: Fixed A2DP offload crash and muted playback when switching between AAC and SBC codecs.
- **Display**: Preserved Picture Adjustment settings across color mode changes and synced upstream display HAL fixes.
- **Cleanup**: Removed unused init services, `thermal-engine-v2`, and 21 unused debug kernel modules.

### Notes
- **Clean flash users**: Use the latest PixelOS Recovery image provided with this release.
- **Dirty flash / OTA**: Supported directly from previous builds without wiping data.
