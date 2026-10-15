# 🚀 VOID STRYKER — Browser Edition

**VOID STRYKER** is a browser-based 2D space combat game built with **HTML5 Canvas, CSS, and JavaScript**. This version is a web-native adaptation of the original Python/Pygame + PyOpenGL project, redesigned to run directly in modern browsers with no installation required.

It supports **desktop, laptop, tablet, and mobile screens**, including responsive scaling, touch controls, fullscreen mode, and safe-area handling for modern phones.

---

## 🎮 Features

- Fast-paced arcade-style space combat
- 5-wave progression system
- Multiple enemy types:
  - Scout
  - Tank
  - Sniper
  - Swarmer
  - Boss
- Boss battle on Wave 5
- Player health / hull system
- Score and combo system
- Enemy health bars
- Particle and explosion effects
- Animated starfield background
- Background music with mute/unmute control
- Pause and restart system
- Fullscreen support
- Responsive desktop and mobile layout
- Touch controls for phones and tablets
- Portrait and landscape mobile support
- Safe-area support for devices with notches

---

## ⚡ Power-Ups

| Power-Up | Effect |
|---|---|
| **SHD** | Shield — absorbs a hit |
| **RPD** | Rapid Fire — increases firing speed |
| **SPR** | Spread Shot — fires multiple projectiles |
| **LZR** | Laser — stronger piercing shot |
| **BMB** | Bomb — clears enemy bullets |
| **HP+** | Health — restores player hull |

---

## 🕹️ Controls

### Desktop

| Action | Control |
|---|---|
| Move | `WASD` or Arrow Keys |
| Shoot | `Space` |
| Pause / Resume | `P` or `Esc` |
| Start / Restart | `Enter` |
| Fullscreen | Fullscreen button |
| Audio | Audio button |

### Mobile / Tablet

Touch controls appear automatically on touch devices:

- **Directional pad** — movement
- **FIRE** — shoot
- **Fullscreen button** — enter fullscreen mode
- **Audio button** — mute/unmute background music

---

## 📱 Responsive Design

The game is optimized for different screen sizes while preserving its original **9:7 game aspect ratio**.

Responsive improvements include:

- Automatic scaling based on viewport width and height
- No horizontal overflow on smaller screens
- Compact mobile interface
- Touch controls that resize on small phones
- Landscape optimization for short mobile screens
- Fullscreen scaling without stretching the game
- CSS safe-area support for notched devices
- Input reset after tab switching or orientation changes to prevent stuck movement

---

## 🛠️ Built With

- **HTML5**
- **CSS3**
- **JavaScript**
- **Canvas 2D API**
- **Web Audio / HTML Audio**
- **Fullscreen API**
- **Pointer Events API**

No external framework or game engine is required.

---

## 📁 Project Structure

```text
Void_Stryker_Web/
├── index.html      # Main game page
├── style.css       # UI, responsive layout, and mobile styling
├── game.js         # Game logic, rendering, enemies, waves, and controls
├── bgm.mp3         # Background music
└── README.md       # Project documentation
```

---

## ▶️ Run Locally

You can open `index.html` directly in a browser, but using a local web server is recommended.

### Using Python

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

---

## 🌐 Play Online

Play **VOID STRYKER** directly in your browser:

**https://voidstrykerwebversion.vercel.app**
