# Médiathèque de Vénissieux — Interactive 3D, WebXR VR & AR

Interactive architectural model of Dominique Perrault's **Médiathèque de Vénissieux (2001)**, featuring a redesigned **Floating Glass Pill Dock** HUD built for unobstructed viewing across desktop, mobile, VR headsets, 1:1 AR walkthroughs, and 1:200 tabletop AR.

- **Live WebXR Viewer:** `https://spinorama.github.io/MediathequeVenissieux/`
- **Dedicated Native AR Launcher (iOS USDZ & Android Scene Viewer):** `https://spinorama.github.io/MediathequeVenissieux/ar.html`

![Médiathèque de Vénissieux Hero SE](./assets/poster.png)

## Reimagined UI Architecture

Designed to give 92%+ of desktop and mobile viewports back to the architecture:

- **Top-Left Minimal Badge** — Compact smoked-glass title mark with live load dot (no crowded header toolbar).
- **Top-Right Zen Toggle (`H`)** — Single circular control to fade all UI away for clean photography or unobstructed walking.
- **Bottom-Center Floating Glass Pill Dock** — Four essentials in one compact capsule:
  1. **Orbit / Walk (`N`)** — Seamless switch between 360° Orbit (drag, scroll/pinch zoom, pan) and First-Person Walk (WASD + drag look on desktop; translucent dual-thumb virtual joystick + elevation/turn pad on mobile & 1:1 AR).
  2. **Viewpoints (`[` / `]`)** — Floating popover with 9 curated architectural views across Exterior & Site, Perimeter Reading Gallery, Central Entrance Axis, SE Oak Auditorium Hall, Rooftop Skylights, and the elevated Administrative Tower R+1.
  3. **XR Spatial Modes** — One-tap sheet launching:
     - **VR Walkthrough (`immersive-vr`)**: Parabolic floor teleport arc (ground, skylight rooftop & tower decks), thumbstick walking with floor step-following, snap turn, and a sleek dark-glass auto-following 3D VR HUD (`Y/B` to summon).
     - **AR 1:1 Walk**: Full-scale walkthrough via WebXR AR on Android/Quest (with virtual touch walk & elevation controls) or native Apple AR Quick Look (`assets/mediatheque_1to1.usdz`) on iOS/iPadOS/visionOS.
     - **AR Tabletop**: 1:200 architectural maquette (`0.85 m × 0.75 m`) via WebXR hit-test (1-finger spin, 2-finger pinch scale & pan) or native Apple AR Quick Look (`assets/mediatheque_tabletop.usdz`).
  4. **Studio & Layers** — Single popover consolidating:
     - **Lighting Moods (`F`)**: *Daylight*, *Golden Hour*, and *Dusk Glow* (activating warm reading lamps, perimeter gallery tubes, pendant fixtures & illuminated frosted tower offices).
     - **Visual Looks (`V`)**: *Editorial Whisper-Ink* (Soft-PBR + subtle graphite edge lines), *Soft-PBR*, and *Monochrome CAD Paper*.
     - **Layer Cutaways (`1` / `2` / `3`)**: Toggle *Roof Deck*, *Admin Tower*, and *Site Context* independently.

## Assets

| File | Description | Size |
|---|---|---|
| `mediatheque_venissieux.glb` | Full WebXR architectural model with semantic cutaway groups & mesh signage | 6.82 MB |
| `assets/mediatheque_1to1.glb` | 1:1 life-size building export for Android Scene Viewer | 6.33 MB |
| `assets/mediatheque_1to1.usdz` | 1:1 life-size building export for Apple AR Quick Look | 1.68 MB |
| `assets/mediatheque_tabletop.glb` | 1:200 full-site maquette for Android Scene Viewer | 6.81 MB |
| `assets/mediatheque_tabletop.usdz` | 1:200 full-site maquette for Apple AR Quick Look | 1.92 MB |
| `assets/poster.png` | 1280×720 hero EEVEE render (`Cam_Hero_SE`) | 1.20 MB |
