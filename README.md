# Stepping Stones — Tensor Optimized (GLES 3.2)

A ground-up native **Kotlin + OpenGL ES 3.2 (EGL14) + Jetpack Compose** rewrite of the iconic Pixel 5 **Stepping Stones** live wallpaper — engineered for modern Pixel Tensor devices (Mali & PowerVR / ANGLE-over-Vulkan) running **Android 13–18**.

👉 **[Download Latest Release (`v1.0.release`)](https://github.com/authorpavel-prog/stepping-stones-tensor/releases/latest)**

---

## 🇺🇸 Highlights & Features

- **Zero legacy `libGDX` overhead:** Pure Kotlin + native `EGL14` / `GLES 3.2` engine with zero custom `.so` binaries in the wallpaper service (full 16 KB page-size compatibility).
- **True `0 FPS` idle & LTPO `0–120 Hz` pacing:** Completely unschedules rendering when still, hidden, or on AOD; unregisters the gyroscope sensor immediately in the background; smoothly scales between `1 Hz` idle, `60 Hz` tilt parallax, and `120 Hz` unlock/swipe animations via `Surface.setFrameRate()`.
- **Lazy 4-stone VRAM caching:** Loads only the 4 active portrait stones (~28.3 MB ETC2 textures instead of ~58 MB) and uses FIFO swapchain + `glInvalidateFramebuffer` to keep GPU memory tight on ANGLE-over-Vulkan and Mali TBDR GPUs.
- **Authentic Pixel 5 visuals & physics:**
  - Original 2K stone textures and 3D meshes with banding-free high-precision OLED shading and highlight roll-off.
  - Exact cascading unlock jump (`1.7 s`) and balancing sway (`5.7 s`), weighted `ABSOLUTE` gyro inertia, and straight `0°` profile framing on Home Page 0.
  - Always-on anti-clipping framing guard so stone stacks never drift off-screen over days/weeks.
- **Material 3 Settings UI (isolated `:settings` process):**
  - Automatic **Light & Dark theme** switching for both the 3D wallpaper and the Settings UI following the system theme.
  - 4 curated palettes (*Graphite*, *Warm Clay*, *Sage*, *Slate*) with real-time **Monet / Material You** system color extraction (`WallpaperColors` + `HINT_SUPPORTS_DARK_THEME`).
  - Choice of *Balanced* or *Original Pixel 5* proportions, selectable MSAA (`Optimal 0x` / `2x` / `4x`), tilt sensitivity slider, manual stone shuffle, and collapsible GPU/VRAM telemetry.
  - Google Material 3 Expressive adaptive icon with Light & Dark **Minimal** monochrome support.

### Preview

<p align="center">
  <img src="docs/images/wallpaper_dark.jpg" alt="Stepping Stones Live Wallpaper — Dark Theme" width="220" />
  &nbsp;&nbsp;
  <img src="docs/images/wallpaper_light.jpg" alt="Stepping Stones Live Wallpaper — Light Theme" width="220" />
  &nbsp;&nbsp;
  <img src="docs/images/settings_top.png" alt="Settings UI" width="220" />
</p>
<p align="center">
  <img src="docs/images/settings_bottom.png" alt="Settings Controls & Telemetry" width="220" />
  &nbsp;&nbsp;
  <img src="docs/images/icon_preview.png" alt="Stepping Stones Adaptive and Minimal Icons" width="460" />
</p>

### Installation & Compatibility

- **Supported devices:** Google Pixel 6 – Pixel 11 series (Tensor G1–G6, Mali & PowerVR), Android 13 – Android 18 (`minSdk 33`).
- Installs cleanly **side-by-side** with stock Pixel Live Wallpapers (`com.steppingstones.wallpaper`).
- **Steps:**
  1. Download `stepping-stones-1.0.release.apk` from [Releases](https://github.com/authorpavel-prog/stepping-stones-tensor/releases/latest) and install it.
  2. Open **Stepping Stones**, pick your palette/settings, and tap **Set as live wallpaper**.
  3. *(Optional for automatic Monet colors)* Open **Wallpaper & style → Colors** and pick one of the dynamic wallpaper color swatches.

---

## 🇷🇺 Описание (RU)

**Stepping Stones (Tensor Optimized)** — переработанная с нуля нативная версия культовых 3D-обоев Pixel 5 на чистом Kotlin и OpenGL ES 3.2 (без устаревшего `libGDX`). Живая скульптура из сбалансированных камней реагирует на наклоны телефона, перелистывание рабочих столов и разблокировку с аутентичной физикой оригинала и современной энергоэффективностью.

### Преимущества
- **Бережное отношение к батарее и памяти:** честные `0 FPS` в покое, на AOD и при скрытых обоях, полная отписка от гироскопа в фоне, адаптивный LTPO `0–120 Гц` и ленивая загрузка только 4 активных камней (~28.3 МБ текстур вместо ~58 МБ).
- **Аутентичный вид и физика Pixel 5:** оригинальные 2K-текстуры и 3D-меши без потери деталей, точный каскадный прыжок (`1.7 с`) и покачивание (`5.7 с`) при разблокировке, естественная инерция гироскопа, прямой профиль `0°` на первом экране и плавное освещение без полос на OLED.
- **Защита от разрастания башни:** всегда включённый контроль кадрирования — камни не уходят за края экрана со временем, плюс выбор между сбалансированными и оригинальными пропорциями.
- **Удобные настройки без нагрузки на обои:** 4 фирменные палитры (*Графит*, *Тёплая глина*, *Шалфей*, *Сланец*), смена камня вручную, выбор MSAA (`0x / 2x / 4x`) с подсказками по памяти и чувствительность наклона — UI изолирован в процессе `:settings`.
- **Интеграция с Android 13–18:** автоматическая смена светлой и тёмной темы для самих 3D-обоев и интерфейса настроек, динамическая передача палитры Monet в систему, адаптивный значок (включая светлый и тёмный варианты для схемы *Minimal*) и совместимость со всеми Pixel 6–11 на Tensor (Mali и PowerVR / ANGLE Vulkan).

---

## Disclaimer & Attribution

Original **Stepping Stones** 3D artwork, textures, and visual concept were created by **Google LLC / B-Reel** for Pixel 5 (*Pixel Live Wallpapers*). This repository distributes a free, non-commercial community optimization and does not host proprietary binary game/wallpaper assets in the Git source tree. All original trademarks and assets belong to their respective owners.
