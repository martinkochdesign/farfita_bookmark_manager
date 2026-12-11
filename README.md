# 🏮 Farfita — El teu far de marcadors

> **A cozy, local-first bookmark sanctuary and offline reader built into a single HTML file.**  
> Zero servers. Zero tracking. 100% private.
---

## 🌟 Live Demo

Try Farfita right now in your browser without installing anything:  
👉 **[https://martinkochdesign.github.io/farfita_bookmark_manager/](https://martinkochdesign.github.io/farfita_bookmark_manager/)**

---

## 💡 The Story Behind the Name

In Catalan:
* **Far** — The lighthouse, a steady beacon guiding you through the volatile, noisy open web.
* **Fita** — The traditional stone cairn or milestone placed along a trail to mark key waypoints.

**Farfita** is your quiet, personal haven: where fragile links and fleeting articles are brought home, tucked away safely, and marked so they never get lost to link rot.

---

## ✨ Features

- **🔒 100% Local & Private:** All bookmarks, tags, and snapshots persist exclusively in your browser’s `localStorage`. No cloud accounts, no analytics, no external tracking.
- **📖 Built-in Reader Mode:** Save clean article text or Markdown notes directly into any link. Read distraction-free offline anytime with word count and estimated reading time.
- **🎨 Color-Coded Collections:** Group your links into custom collections with personalized color dots. Easily edit, rename, delete, or sort collections alphabetically.
- **🏷️ Multi-Tagging & Pinning:** Tag bookmarks with multiple `#tags` and pin your priority references (`⭐`) to the top of your library.
- **⚡ Instant Real-Time Search (`⌘K` / `Ctrl+K`):** Blazing-fast filtering across titles, URLs, tags, and preserved offline text.
- **▦ Flexible Views:** Seamlessly toggle between a rich **Card Grid View** and a dense **Compact List View**.
- **🌙 Light & Dark Modes:** Thoughtfully designed color themes with custom SVG contrast optimization for dark backgrounds.
- **🌐 Multilingual GUI:** Switch instantly between **Catalan (CA)**, **English (EN)**, **Spanish (ES)**, and **German (DE)** with one click.
- **📦 True Data Ownership:**
  - **JSON Export / Import:** Complete backup and restore of all links, collections, tags, and preserved text.
  - **Netscape HTML Export:** Standard bookmark file format supported by Firefox, Chrome, Safari, Edge, and Brave.
- **🪶 Zero Dependencies:** A single, self-contained HTML file. No Node.js, no npm, no build steps, and no external CDN stylesheets.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `⌘K` or `Ctrl+K` | Jump directly to the search bar |
| `N` | Open the "New Link" modal (when not typing in an input) |
| `Esc` | Close any open modal or reader view |

---

## 🚀 Getting Started

### Option 1: Use it Online
Open the hosted GitHub Pages deployment:  
**[https://martinkochdesign.github.io/farfita_bookmark_manager/](https://martinkochdesign.github.io/farfita_bookmark_manager/)**

### Option 2: Run it 100% Offline on Your Machine
1. Clone or download this repository.
2. Double-click `index.html` to open it directly in Chrome, Firefox, Safari, or Edge.
3. That’s it! No web server, Node.js, or Docker required.

---

## 🛠️ Tech Stack & Architecture

- **Vanilla HTML5 & CSS3:** CSS Custom Properties (variables), CSS Grid & Flexbox, native independent scroll containers.
- **Vanilla Modern JavaScript (ES6+):** Zero frameworks, zero external libraries.
- **Storage:** Browser-native `localStorage` API.
- **Micro-Scale Optimized SVG:** Custom-crafted Kawaii lighthouse mascot designed with dual-mode outlines for crisp rendering at both 16×16 px favicon and modal scales.

---

## 📄 License & Author

* **Author:** Martin Andreas Koch
* **License:** Licensed under the **[Apache License, Version 2.0](LICENSE)**.
