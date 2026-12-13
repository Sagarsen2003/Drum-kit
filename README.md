<div align="center">

<img src="./logo.png" alt="Drum Kit Logo" width="88" />

# 🥁 Drum Kit

**Interactive Browser-Based Virtual Drum Kit with Dual Mouse/Keyboard Triggers, Custom Instrument Artwork, and Real-Time Press Animations**

Built with vanilla **HTML5**, **CSS3**, and **JavaScript** — click any of the seven on-screen drum pads or press **`w`**, **`a`**, **`s`**, **`d`**, **`j`**, **`k`**, **`l`** on your keyboard to play dedicated MP3 percussion samples with synchronized `100 ms` visual feedback.

### [Live Demo — Play Drum Kit](https://sagarsen2003.github.io/Drum-kit/)

[![Live Site](https://img.shields.io/badge/LIVE_DEMO-Drum_Kit-DA0463?style=for-the-badge&logo=githubpages&logoColor=white)](https://sagarsen2003.github.io/Drum-kit/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

Developed by **[Sagar Sengupta](https://github.com/Sagarsen2003)**

</div>

---

## Demo

### Live Working Site & Walkthrough

> **Live Website:** https://sagarsen2003.github.io/Drum-kit/  
> Live browser capture showing clicking **`w`** (Tom 1), sweeping across all seven drum pads via keyboard (**`a`** → **`s`** → **`d`** → **`j`** → **`k`** → **`l`**), playing a Kick-Snare groove (**`l`** → **`j`** → **`l`**), and landing a simultaneous **`k` + `l`** Crash & Kick Bass combo with `.pressed` highlight animations.

<div align="center">
  <img src="./docs/demo/drum-kit-demo.gif" alt="Drum Kit Mouse and Keyboard Gameplay Walkthrough Demo" width="100%" />
</div>

### Visual Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Full Drum Kit Interface</strong><br />
      <img src="./docs/screenshots/01-initial-state.png" alt="Initial Drum Kit interface displaying Drum Kit heading and seven instrument pads" />
    </td>
    <td width="50%" align="center">
      <strong>Mouse Click Feedback (<code>w</code> — Tom 1)</strong><br />
      <img src="./docs/screenshots/02-click-tom-pressed.png" alt="Tom 1 pad w dimmed with pressed glow shadow after click" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Keyboard Trigger (<code>j</code> — Snare)</strong><br />
      <img src="./docs/screenshots/03-keyboard-snare-pressed.png" alt="Snare pad j showing pressed animation from keyboard keypress" />
    </td>
    <td width="50%" align="center">
      <strong>Simultaneous Combo (<code>k</code> + <code>l</code> — Crash &amp; Kick)</strong><br />
      <img src="./docs/screenshots/04-combo-crash-kick.png" alt="Crash cymbal k and kick bass l showing simultaneous pressed highlight" />
    </td>
  </tr>
</table>

---

## How It Works

The entire instrument runs client-side in the browser using the Web `Audio` API and DOM event listeners inside [`index.js`](./index.js), wired to the seven `.drum` buttons in [`index.html`](./index.html) and styled in [`styles.css`](./styles.css).

### Step-by-Step Working

1. **Pad Markup & Instrument Artwork (`index.html` & `styles.css`)**
   - Renders the `#title` heading (`Drum 🥁 Kit`) and a `.set` container holding seven `<button class="<key> drum">` pads (`w`, `a`, `s`, `d`, `j`, `k`, `l`).
   - Each key selector (`.w` through `.l`) maps a custom background image (`tom1.png`–`tom4.png`, `snare.png`, `crash.png`, `kick.png`) onto a `150×150px` pad styled with `#404B69` borders, `#DBEDF3` / `#DA0463` accents, and Google Font `'Arvo'` over a `#283149` canvas.
2. **Dual Input Listeners (`index.js`)**
   - **Mouse Click**: Loops through `document.querySelectorAll(".drum")` and attaches a `"click"` listener to every pad, reading `this.innerHTML` and invoking both `makeSound(buttonInnerHTML)` and `buttonAnimation(buttonInnerHTML)`.
   - **Keyboard Press**: Attaches a `document.addEventListener("keypress", ...)` handler that reads `event.key` and passes it to both `makeSound(event.key)` and `buttonAnimation(event.key)`.
3. **Sample Playback (`makeSound(key)`)**
   - Matches `key` in a `switch` statement (`"w"`, `"a"`, `"s"`, `"d"`, `"j"`, `"k"`, `"l"`), instantiates a fresh `new Audio("<sample>.mp3")` object per hit so rapid or overlapping hits play without cutting off prior sounds, and calls `audio.play()`.
4. **Synchronized Hit Animation (`buttonAnimation(currentKey)`)**
   - Queries `document.querySelector("." + currentKey)` and adds the `.pressed` class (`opacity: 0.5` and `box-shadow: 0 3px 4px 0 #DBEDF3`).
   - Schedules `setTimeout(..., 100)` to remove `.pressed` after `100 ms`, producing a crisp flash on every beat.

### Drum Pad & Audio Mapping

| Key / Button | Instrument | Background Asset | Audio Sample (`makeSound`) |
| :---: | :--- | :--- | :--- |
| `w` | Tom 1 | [`tom1.png`](./tom1.png) | [`tom-1.mp3`](./tom-1.mp3) |
| `a` | Tom 2 | [`tom2.png`](./tom2.png) | [`tom-2.mp3`](./tom-2.mp3) |
| `s` | Tom 3 | [`tom3.png`](./tom3.png) | [`tom-3.mp3`](./tom-3.mp3) |
| `d` | Tom 4 | [`tom4.png`](./tom4.png) | [`tom-4.mp3`](./tom-4.mp3) |
| `j` | Snare Drum | [`snare.png`](./snare.png) | [`snare.mp3`](./snare.mp3) |
| `k` | Crash Cymbal | [`crash.png`](./crash.png) | [`crash.mp3`](./crash.mp3) |
| `l` | Kick Bass | [`kick.png`](./kick.png) | [`kick-bass.mp3`](./kick-bass.mp3) |

### Logic Flow

```mermaid
flowchart TD
    A["Page loads index.html, styles.css & index.js"] --> B["Register click listeners on all 7 .drum buttons"]
    A --> C["Register document keypress listener"]
    B --> D["User clicks a .drum pad -> read this.innerHTML"]
    C --> E["User presses keyboard key -> read event.key"]
    D --> F["Invoke makeSound(key) & buttonAnimation(key)"]
    E --> F
    F --> G{"switch(key) matches w, a, s, d, j, k, or l?"}
    G -- "Yes" --> H["Instantiate new Audio('*.mp3') & call audio.play()"]
    G -- "No (default)" --> I["Skip audio playback"]
    F --> J["buttonAnimation(): add .pressed class to '.' + currentKey"]
    J --> K["After 100 ms (setTimeout), remove .pressed class"]
```

---

## Key Features

- **7-Piece Percussion Kit**: Play four tom drums (`w`, `a`, `s`, `d`), a snare (`j`), a crash cymbal (`k`), and a kick bass (`l`).
- **Mouse & Keyboard Support**: Trigger sounds either by clicking pads directly or typing lowercase keys (`w`–`l`) on a physical keyboard.
- **Polyphonic Overlapping Hits**: Creates a new `Audio` instance per hit so fast rolls and multi-pad combos layer cleanly.
- **Instant `100 ms` Visual Feedback**: Every hit toggles `.pressed` (`opacity: 0.5` + `#DBEDF3` glow shadow) for clear rhythmic feedback.
- **Custom Visual Theme**: Pairs dedicated instrument PNG illustrations with the `'Arvo'` typeface, `#283149` navy backdrop, and `#DA0463` accents.
- **Zero External Dependencies**: Pure HTML5, CSS3, and ES6+ JavaScript — runs natively in any modern browser.

---

## Project Structure

```text
Drum-kit/
├── .github/
│   └── workflows/
│       └── deploy.yml                      # GitHub Pages static deployment workflow
├── docs/
│   ├── demo/
│   │   └── drum-kit-demo.gif               # Animated mouse & keyboard gameplay walkthrough
│   └── screenshots/
│       ├── 01-initial-state.png            # Idle 7-pad Drum Kit interface
│       ├── 02-click-tom-pressed.png        # Mouse click feedback on Tom 1 ('w')
│       ├── 03-keyboard-snare-pressed.png   # Keyboard keypress feedback on Snare ('j')
│       └── 04-combo-crash-kick.png         # Simultaneous Crash ('k') + Kick ('l') hit
├── favicon.svg                             # Scalable vector browser tab icon logo
├── favicon.ico                             # Multi-size ICO favicon (16x16, 32x32, 48x48)
├── favicon-32x32.png                       # 32x32 PNG browser tab icon
├── logo.png                                # 256x256 Drum Kit app icon & README logo
├── index.html                              # Page markup, favicon links, 7 drum buttons & script tag
├── styles.css                              # Navy theme, Arvo font, pad images & .pressed style
├── index.js                                # Click/keypress listeners, makeSound() & buttonAnimation()
├── tom1.png                                # Pad image for 'w' (Tom 1)
├── tom2.png                                # Pad image for 'a' (Tom 2)
├── tom3.png                                # Pad image for 's' (Tom 3)
├── tom4.png                                # Pad image for 'd' (Tom 4)
├── snare.png                               # Pad image for 'j' (Snare)
├── crash.png                               # Pad image for 'k' (Crash Cymbal)
├── kick.png                                # Pad image for 'l' (Kick Bass)
├── tom-1.mp3                               # Audio sample for 'w'
├── tom-2.mp3                               # Audio sample for 'a'
├── tom-3.mp3                               # Audio sample for 's'
├── tom-4.mp3                               # Audio sample for 'd'
├── snare.mp3                               # Audio sample for 'j'
├── crash.mp3                               # Audio sample for 'k'
├── kick-bass.mp3                           # Audio sample for 'l'
└── README.md                               # Project documentation, demo & working guide
```

---

## Getting Started

Play immediately online at **[https://sagarsen2003.github.io/Drum-kit/](https://sagarsen2003.github.io/Drum-kit/)**, or run locally:

### Prerequisites

- A modern desktop web browser (Chrome, Edge, Firefox, or Safari) with audio enabled
- Internet connection (to load the `'Arvo'` font from Google Fonts)

### Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Sagarsen2003/Drum-kit.git
cd Drum-kit

# 2. Serve locally over HTTP (recommended for consistent audio playback)
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser (or open [`index.html`](./index.html) directly), make sure **Caps Lock is off** so keys match lowercase `w`, `a`, `s`, `d`, `j`, `k`, `l`, and click or press keys to play!

---

## Author

**Sagar Sengupta**
- GitHub: [@Sagarsen2003](https://github.com/Sagarsen2003)

*Built with vanilla HTML5, CSS3, and JavaScript.*
