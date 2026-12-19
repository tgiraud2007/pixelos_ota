# PixelOS marble — Previous Changelogs

## 2026-12-11

- **December 2026 Security Patch**: Updated to the latest December 2026 (`2026-12-01`) security fixes.
- **Linux Kernel `6.6.164` LTS**: Updated from `6.6.144` to `6.6.164` for better security and overall stability (storage, memory, Bluetooth, USB), while keeping `android15-6.6` GKI compatibility and KernelSU-Next `v3.4.2` hardening.
- **Smoother 120 Hz Outdoors & Brightness**: Fixed scroll stutters during auto-brightness ramps and High Brightness Mode in direct sunlight.
- **Smoothness & Touch Latency**: Improved 120 Hz frame pacing, scrolling/60→120 Hz boost responsiveness, and Goodix touch latency with zero extra idle battery drain.
- **Wi-Fi & Idle Battery**: Improved Wi-Fi roaming stability, reduced background log spam, and stopped unnecessary screen-off charger polling.
- **Dolby Vision**: Enabled hardware composition (no GPU fallback), fixed crashes on fast seeking, and added 4K60 HEVC support.
- **Haptics & UI Polish**: Added all stock vibration effects, softened `LOW_TICK` feedback, improved status bar padding around the punch-hole camera, fixed Quick Settings editor stutters, and fixed in-app OTA changelog loading.

---

## 2026-12-05

### Highlights
- **120 Hz Smoothness & Responsiveness**: Fixed `perfd` getting stuck at 60 Hz after idle, fixed scroll/launch boost hijacking (restoring GPU 324 MHz scroll / 364 MHz launch boosts with clean 220 MHz idle ramp-down), switched SurfaceFlinger to calibrated 3-vsync `WorkDuration` for much smoother heavy scrolling (Instagram, X/Twitter) and QS/shade blur, and converted the Adreno GPU dispatcher lock to `rt_mutex` to eliminate priority-inversion stutters.
- **Screen Recording Colors**: Fixed dark/washed-out hardware screen recordings by enabling encoder VUI color signaling (`SIGNAL_COLOR_INFO`) and proper BT.709 limited-range colorimetry.
- **Widevine L1 Streaming & Dolby**: Restored `ro.netflix.bsp_rev` (`Q8450-34634-1`) and dropped secure Dolby Vision decoders so Netflix and protected streaming apps stay on Widevine L1 HD/HDR instead of falling back to L3 SD (Dolby Vision remains enabled for local playback).
- **Vulkan Games & Game Mode**: Properly disabled Adreno 725 Concurrent Binning in `vulkan.adreno.so` to fix rendering glitches in Vulkan games (e.g. Genshin Impact), and wired Android's automatic Game Mode Power HAL hooks (`Mode::GAME` thermal profile and `Mode::GAME_LOADING` boosts).
- **AOD Wallpaper & Display**: Enabled lockscreen wallpaper preview with a smooth 600 ms fade-out on short AOD pulses (lift/tap) even without permanent Always-On Display, lowered Night Display minimum color temperature to 1000K, and added HBM sunlight calibration.
- **Dual-SIM**: Fixed disabled physical SIM cards automatically re-enabling after reboot.
- **System Updater**: Fixed in-app OTA changelog display, A/B streaming updates, and background update notifications.

### Fixes & Improvements
- **Audio & 3.5 mm Jack**: Unlocked Hi-Res 3.5 mm jack playback (up to 192 kHz / 24-32 bit) with WCD938x HD2 distortion cancellation, fixed muted headset mic after quick jack plug/unplug bounce, and hardened Bluetooth A2DP capture and low-latency mic switching.
- **Thermal, Memory & Battery**: Added dedicated SM7475 (`ukee`) Thermal HAL skin sensor config (`quiet_therm`), fixed `mi_thermald` boot screen-state and GPU BCL cooling order, enabled `mmd` ZRAM (`lz4` + idle `zstd` recompression), removed per-IRQ PM QoS wakeup storms in the Goodix touch driver, and cleaned up orphaned background services (`QCC`, `SoterService`, `vppservice`, `mlipay`, `qcc-trd`).
- **Android 17 UX & Polish**: Enabled one-tap Do Not Disturb QS tile, Notes QS tile and default Notes role, 2-line collapsed message notifications, status bar chip animations, public Battery State of Health API, Smart Battery, and thermal overheat warning.
- **Camera & Flashlight**: Fixed camera flash brightness after turning off the torch, restored `vidhance` stabilization, patched Android 17 `GraphicBuffer` sizing, and extended the C++ ABI shim for camera blobs.
- **Display & AOD Stability**: Fixed `36-02-0a` AOD exit command, `DOZE ↔ OFF` transitions and ESD IRQ recovery, and refined UDALS auto-brightness stability during DRM L1 playback and dimming.
- **Fingerprint, Haptics, Storage & Network**: Fixed `fpc1540`/`goodix_tee` panel notifier conflict (`-EEXIST`), calibrated `SLOW_RISE`/`LOW_TICK` haptics, tuned F2FS/UFS/Wi-Fi 6E latency, disabled idle TCP slow start, enabled VoNR, and optimized the boot animation for smoother playback and faster loading bar start.
- **Dolby Atmos & Kernel Hardening**: Replaced Dolby app background polling with event-driven `TaskStackListener`, fixed Dolby Codec2 Android 17 sizing and `DolbyC2Client` handling, and hardened Binder RT inheritance, `input-boost`, and battery/thermal sysfs paths.

### Notes
- **OTA / Dirty flash**: OTA or dirty flash.
- **Clean flash**: Required from other ROMs (use the latest PixelOS Recovery).

---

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
