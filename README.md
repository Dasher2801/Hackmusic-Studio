# 🎵 Hackmusic Studio

A minimalist, browser-based 16-step sequencer built entirely with Vanilla JavaScript and the Web Audio API.

## 🤔 Why this project?
Alongside my hardware tinkering with custom PCBs, macro pads, and game development experiments, I wanted to dive into a purely browser-based project. I was curious to see just how much music production is possible in the browser completely without external libraries, plugins, or imported audio samples.

The result is Hackmusic Studio—a lightweight, interactive tool for creative sound ideas. It served as a great opportunity to explore the depths of the Web Audio API and write a custom, highly precise audio scheduler in JavaScript.

## ✨ Features
* **16-Step Matrix:** An interactive grid where individual notes can be toggled per step.
* **Built-in Synthesis:** Real-time sound generation using the Web Audio API (Triangle oscillators for a smooth, pleasant tone).
* **Harmonic Scale:** 8 carefully selected notes that always sound good together, no matter how chaotic the pattern gets.
* **Click-Free Audio:** Implemented gain envelopes (linear and exponential ramps) for smooth audio fade-ins and fade-outs, preventing popping sounds.
* **Precise Timing:** A custom lookahead scheduler ensures the sequence stays perfectly in time, even when the browser is under heavy load.
* **BPM Control:** Real-time tempo adjustment from 80 to 180 BPM.
* **Slick UI:** A minimalist dark theme with neon accents and synchronized visual feedback for the currently playing step.

## 🚀 Installation & Usage
This project requires absolutely no dependencies, no Node.js, and no local server.

1. Clone or download the repository.
2. Simply open `index.html` in any modern web browser.
3. Click a few blocks in the grid to draw a pattern.
4. Press **Start** and adjust the BPM slider to your liking.
or just click on this link
1. https://dasher2801.github.io/Hackmusic-Studio/

## 🛠️ Technical Background
The biggest challenge with browser-based audio is timing. Native JavaScript functions like `setInterval` or `setTimeout` are simply not accurate enough for fluid music playback, as the main thread can easily be blocked or delayed.

To solve this, the project utilizes a **Lookahead Scheduler**:
* A recurring loop schedules the audio notes a few milliseconds in advance directly onto the high-precision hardware clock of the `AudioContext`.
* The visual UI updates (the white playhead border moving across the cells) are synchronized but kept decoupled from the actual audio processing, ensuring the beat never skips.

---
*Built with 💻, HTML, CSS, and a whole lot of Vanilla JS.*
