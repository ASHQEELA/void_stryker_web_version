# 🚀 VOID STRYKER — Browser Edition

**Enter the void. Survive the waves. Dominate the battlefield.**

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Responsive-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&logo=vercel)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero-success?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Cross_Platform-blue?style=for-the-badge)

[![Play Now](https://img.shields.io/badge/🎮_PLAY_NOW-VOID_STRYKER-red?style=for-the-badge)](https://voidstrykerwebversion.vercel.app)

---

## 📖 Overview

#### Screenshot Gallery

---

**VOID STRYKER** is a fast-paced, cross-platform 2D arcade
space shooter built entirely with vanilla JavaScript,
HTML5 Canvas, and CSS3 - without any external frameworks,
libraries, or game engines.

Originally developed using Python, Pygame, and PyOpenGL,
this browser edition reimagines the original experience
as a lightweight, web-native game accessible directly
through modern browsers.

Battle enemy spacecraft, collect powerful upgrades,
survive increasingly challenging waves, and face the
final boss in an action-packed space combat experience.

**No downloads. No installation. Just play.**

[![VOID STRYKER Gameplay](screenshots/void-stryker-gameplay.gif)](https://voidstrykerwebversion.vercel.app)

**Click the gameplay preview to play now!**

## ✨ Key Features

### 🎮 Gameplay

- Fast-paced 2D arcade space combat
- Progressive five-wave combat system
- Multiple enemy classes with distinct combat behaviors
- Final boss battle on Wave 5
- Player health and hull management
- Dynamic scoring and combo system
- Enemy health indicators
- Six unique combat power-ups
- Pause, resume, and instant restart

### Main Menu

![Main Menu](screenshots/main-menu.png)

### 🎨 Visual & Audio Experience

- Animated starfield background
- Dynamic particle effects
- Explosions and combat animations
- Background music
- Audio mute and unmute controls
- Fullscreen gameplay experience

| Desktop Gameplay                                      | Combat Gameplay                               |
| ----------------------------------------------------- | --------------------------------------------- |
| ![Desktop Gameplay](screenshots/desktop-gameplay.png) | ![Combat](screenshots/desktop-gameplay-2.png) |

### 📱 Cross-Platform Support

- Desktop and laptop compatibility
- Mobile and tablet support
- Keyboard and touchscreen controls
- Portrait and landscape orientations
- Responsive game scaling
- Safe-area support for notched devices
- Automatic input reset when switching tabs
- Zero external dependencies

### Mobile Gameplay

![Mobile](screenshots/mobile-gameplay.png)

## 👾 Enemy Classes

| Enemy   | Description                            |
| ------- | -------------------------------------- |
| Scout   | Fast-moving enemy spacecraft           |
| Tank    | Heavily armored enemy                  |
| Sniper  | Long-range combat enemy                |
| Swarmer | Enemy designed for swarm-based attacks |
| Boss    | Final challenge encountered on Wave 5  |

## ⚡ Power-Up System

Collect power-ups during combat to enhance your
firepower, survivability, and battlefield control.

| Power-Up | Name        | Effect                         |
| -------- | ----------- | ------------------------------ |
| SHD      | Shield      | Absorbs an incoming hit        |
| RPD      | Rapid Fire  | Increases firing speed         |
| SPR      | Spread Shot | Fires multiple projectiles     |
| LZR      | Laser       | Fires a stronger piercing shot |
| BMB      | Bomb        | Clears enemy projectiles       |
| HP+      | Health      | Restores player hull           |

## 🕹️ Game Controls

### Desktop / Laptop

| Action          | Control           |
| --------------- | ----------------- |
| Move Up         | W / ↑             |
| Move Down       | S / ↓             |
| Move Left       | A / ←             |
| Move Right      | D / →             |
| Shoot           | Space             |
| Pause / Resume  | P / Esc           |
| Start / Restart | Enter             |
| Fullscreen      | Fullscreen button |
| Toggle Audio    | Audio button      |

### Mobile / Tablet

Touch controls automatically appear on supported
touchscreen devices.

| Control         | Action                          |
| --------------- | ------------------------------- |
| Directional Pad | Control spacecraft movement     |
| FIRE            | Shoot projectiles               |
| Fullscreen      | Toggle fullscreen mode          |
| Audio           | Mute or unmute background music |

## 📱 Responsive Architecture

VOID STRYKER is designed to deliver a consistent gaming
experience across different screen sizes while preserving
its original 9:7 game aspect ratio.

The responsive system includes:

- Dynamic viewport-based canvas scaling
- Adaptive user interface components
- Compact mobile layouts
- Responsive touchscreen controls
- Landscape viewport optimization
- Fullscreen scaling without distortion
- CSS safe-area inset handling
- Prevention of horizontal overflow
- Input-state reset during orientation changes
- Input-state reset when switching browser tabs

## 🛠️ Technology Stack

| Technology             | Purpose                          |
| ---------------------- | -------------------------------- |
| HTML5                  | Application structure            |
| CSS3                   | Styling and responsive layouts   |
| Vanilla JavaScript     | Core game logic                  |
| Canvas 2D API          | Rendering and visual effects     |
| Web Audio / HTML Audio | Background audio management      |
| Fullscreen API         | Immersive fullscreen gameplay    |
| Pointer Events API     | Touch and pointer input handling |
| Vercel                 | Web deployment and hosting       |

The entire game is implemented using native web
technologies, demonstrating how an interactive gaming
experience can be developed without relying on external
game engines or JavaScript frameworks.

## 🧩 Game Architecture

The project incorporates several fundamental game
development concepts:

- Game loop and real-time rendering
- Player and enemy management
- Projectile management
- Collision detection
- Wave progression
- Boss battle mechanics
- Health and damage systems
- Power-up management
- Particle systems
- Score and combo tracking
- Keyboard and touchscreen input handling
- Responsive canvas rendering

## 📁 Project Structure

```text
void_stryker_web_version/
│
├── index.html       # Main application entry point
├── style.css        # Styling and responsive interface
├── game.js          # Game engine logic and rendering
├── bgm.mp3          # Background music
└── README.md        # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- A modern web browser
- Git (optional, for cloning the repository)
- Python (optional, for running a local development server)

No package manager, build process, or dependency
installation is required.

### 1. Clone the Repository

```bash
git clone https://github.com/ASHQEELA/void_stryker_web_version.git
```

### 2. Navigate to the Project

```bash
cd void_stryker_web_version
```

### 3. Start a Local Server

```bash
python -m http.server 8000
```

### 4. Launch the Game

Open the following address in your browser:

```text
http://localhost:8000
```

Alternatively, open `index.html` directly in a browser.

## 🌐 Live Deployment

VOID STRYKER is deployed on Vercel and can be played
directly from any compatible modern browser.

**Play Online:**

https://voidstrykerwebversion.vercel.app

## 🗺️ Development Roadmap

Potential future enhancements:

- [ ] Additional enemy classes
- [ ] More challenging combat waves
- [ ] Multiple boss battles
- [ ] Difficulty selection
- [ ] Persistent high-score system
- [ ] Global online leaderboard
- [ ] Additional weapons and power-ups
- [ ] Customizable spacecraft
- [ ] Additional sound effects
- [ ] Progressive Web App (PWA) support
- [ ] Offline gameplay support
- [ ] Achievement system
- [ ] Gamepad support
- [ ] Multiplayer game mode

## 🤝 Contributing

Contributions, feature suggestions, bug reports, and
performance improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Commit your changes.
5. Push to your branch.
6. Open a pull request.

For bugs or feature requests, please use the
[GitHub Issues](https://github.com/ASHQEELA/void_stryker_web_version/issues)
section.

## 👨‍💻 Developer

**ASHQEELA**

[![GitHub](https://img.shields.io/badge/GitHub-ASHQEELA-181717?style=for-the-badge&logo=github)](https://github.com/ASHQEELA)

## ⭐ Support the Project

If you enjoy VOID STRYKER or find its implementation
helpful:

- ⭐ Star this repository
- 🍴 Fork the project
- 🐛 Report bugs
- 💡 Suggest new features
- 📢 Share the game with others

Your support helps improve the project and encourages
future development.

---

**Built with passion for game development, creative
programming, and the open web.**

**Survive. Upgrade. Conquer. 🚀**
