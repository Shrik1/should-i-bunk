# Should I Bunk This Lecture? — Attendance Strategist

A mobile-first & desktop-responsive neobrutalist attendance strategist built for students to track **University (by classes)** and **School (by days)** attendance with instant verdicts, swipeable cards, Mass Bunk simulation, and customizable formulas.

**Live Demo (GitHub Pages):** https://shrik1.github.io/should-i-bunk/  
**Live Demo (Embarko):** https://should-i-bunk-v2.embarko.app

## Features

- **Instant Attendance Verdict:** Bold real-time verdict (`SAFE: You can bunk N classes/days`, `ON EDGE: 0 left`, or `DANGER: Attend next N in a row`) using exact integer boundary math.
- **University & School Modes:**
  - **University Mode:** Track individual subjects by classes/lectures (`BUNK` / `ATTEND` + Mass Bunk simulator).
  - **School Mode:** Track academic terms or full year by school days (`SKIP DAY` / `PRESENT` + Absent Days simulator).
- **How It's Calculated & Formula Customizer:** View live step-by-step equations and customize counting unit (University vs School), portal rounding (`Strict Exact` vs `Round Nearest`), and medical/duty condonation grace (`0%`, `+5%`, `+10%`).
- **Swipeable Arcade Card + Sound/Visual FX:** Swipe left/right or tap chunky arcade buttons; triggers Web Audio API confetti chimes or danger siren + screen shake.
- **6 Student Themes:** Switch anytime between **Cyan**, **Orange**, **Lime**, **Violet**, **Gold**, and **Dark** (persisted in `localStorage`).
- **Zero Backend Required:** Pure static HTML/CSS/JS — runs anywhere with automatic `localStorage` persistence.

## Run Locally

Open `index.html` directly in a browser, or serve the folder with any static server:

```bash
python -m http.server 8765
```
