# OUTPOST Radio Simulator

An interactive visual concept simulator for the planned OUTPOST handheld radio.

> **CONCEPT ONLY — NOT AN EXACT OR FINAL PRODUCT RENDER.** The enclosure proportions, button placement, screen graphics, labels, colors, and behavior are illustrative. Final industrial design, dimensions, RF layout, electrical design, firmware, and feature availability remain subject to engineering validation and may change.

## Run in GitHub Codespaces

1. Open this repository.
2. Select **Code → Codespaces → Create codespace on main**.
3. In the terminal run `npm install`, then `npm run dev -- --host 0.0.0.0`.
4. Open the forwarded port shown by Codespaces.

## Main OUTPOST project

This simulator is the visual companion to the main OUTPOST engineering project. For the detailed product description, GPS and offline-map behavior, radio architecture, safety requirements, and current engineering status, see the **[main OUTPOST repository](https://github.com/Unstable-Python/OUTPOST)** and its [main README](https://github.com/Unstable-Python/OUTPOST/blob/main/README.md).

## What is simulated

- A rugged handheld-radio front panel and display
- Home/status, offline map, radio, messages, field tools, and settings screens
- Clickable navigation and simulated controls
- Example location, battery, mesh, and GPS status

All values and interactions are sample UI data. This simulator does not connect to a physical radio, transmit RF, provide navigation, or implement real emergency functions.

## Development

```bash
npm install
npm run dev
npm run build
```

## Design status

This is a visual product/firmware concept used to review the intended user experience. It is not a manufacturing drawing, verified mechanical model, electrical design, or release firmware.
