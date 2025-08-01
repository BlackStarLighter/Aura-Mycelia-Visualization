# Aura Mycelia Web Visualization

A generative art simulation of a mycelial network, visualized as growing and animating tendrils within a vessel.  
Tendrils grow organically from nodes, with energy pulses animating along their paths.  
New tendrils are triggered automatically every 10 seconds, and can also be manually triggered by pressing **N**.

<img width="778" height="779" alt="image" src="https://github.com/user-attachments/assets/ceadfecb-32f6-4871-97a7-9020204c19a7" />

---

## Features

- **Organic Growth:** Tendrils grow from nodes to random points within a circular vessel, with natural, random movement.
- **Animated Currents:** A yellow "current" animates along each active tendril.
- **Node Bloom:** Nodes briefly "bloom" (glow) when created.
- **Automatic Expansion:** A new tendril is added every 10 seconds.
- **Manual Control:** Press **N** to manually add a new tendril at any time.
- **Responsive Animation:** Runs smoothly in any modern web browser.

---

## Usage

1. **Download or clone this repository.**
2. **Open `index.html` in your web browser.**
3. **Watch the network grow!**
    - Press **N** to add a new tendril manually.
    - Tendrils will also grow automatically every 10 seconds.

---

## How It Works

- The simulation starts with a single node at the center of the vessel.
- Tendrils grow from existing nodes to random points within the vessel, with a touch of randomness for organic effect.
- When a tendril finishes growing, it creates a new node at its tip, which can then spawn more tendrils.
- A yellow "current" animates along each active tendril, simulating energy flow.
- Nodes briefly "bloom" (glow) when created.
- The animation runs at the browser's refresh rate using `requestAnimationFrame`.

---

## Controls

- **N** &nbsp;&nbsp; Add a new tendril manually.
- *(No other controls; close the tab to exit.)*

---

## Customization

You can easily adjust parameters in the JavaScript code:
- **Vessel size:** `VESSEL_RADIUS`
- **Growth speed:** `GROWTH_SPEED`
- **Current speed:** `CURRENT_SPEED`
- **Bloom duration:** `BLOOM_DURATION`
- **Tendril interval:** `TENDRIL_INTERVAL`

---

## Requirements

- Any modern web browser (Chrome, Firefox, Edge, Safari, etc.)
- No installation or dependencies required.

---

## License

MIT License

---

## Author

Michal Uchwat
uchwatmichal@gmail.com

---

*Inspired by the beauty and complexity of mycelial networks in nature.*

---

**Enjoy exploring the network!**

---

*Feel free to add a screenshot as `screenshot.png` for a visual preview.*
