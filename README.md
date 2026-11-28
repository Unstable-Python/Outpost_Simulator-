# OUTPOST Radio Simulator

An interactive visual concept simulator for the planned OUTPOST handheld radio.

> **HIGHLY INACCURATE RIGHT NOW — EARLY CONCEPT ONLY.** This simulator is not an accurate representation of a validated OUTPOST device. The enclosure, dimensions, physical controls, display, startup sequence, radio behavior, and feature set are provisional illustrations and may change substantially as engineering progresses.
>
> **CONCEPT ONLY — NOT AN EXACT OR FINAL PRODUCT RENDER.** The enclosure proportions, button placement, screen graphics, labels, colors, and behavior are illustrative. Final industrial design, dimensions, RF layout, electrical design, firmware, and feature availability remain subject to engineering validation and may change.

## Run in GitHub Codespaces

1. Open this repository.
2. Select **Code → Codespaces → Create codespace on main**.
3. In the terminal run `npm install`, then `npm run dev -- --host 0.0.0.0`.
4. Open the forwarded port shown by Codespaces.

## How this repository relates to the main OUTPOST project

OUTPOST is maintained in **two separate, coordinated repositories**. This repository is the visual simulator only; it is not a copy of, replacement for, or merged branch of the main engineering project.

- **[OUTPOST — main engineering repository](https://github.com/Unstable-Python/OUTPOST):** authoritative requirements, hardware and firmware architecture, safety documentation, engineering status, and release decisions.
- **[OUTPOST Simulator — this repository](https://github.com/Unstable-Python/Outpost_Simulator-):** the interactive visual companion used to explore the proposed handheld interface, menus, controls, and workflows.

The simulator should reflect the main project's documented design direction and use consistent names for planned features. When the engineering requirements change, review the related simulator screens so the two projects remain aligned. The main OUTPOST repository remains authoritative if a simulator screen and an engineering document disagree. A clickable simulator control is only a demonstration of intended behavior; it does not mean the corresponding radio hardware or production firmware exists.

For the product description, GPS and offline-map requirements, radio architecture, safety rules, and current engineering status, start with the **[main OUTPOST README](https://github.com/Unstable-Python/OUTPOST/blob/main/README.md)**.

## Navigation, trail driving, and companion-follow concepts

The simulator includes illustrative controls for breadcrumb recording and location sharing. The planned OUTPOST navigation feature set also includes:

- **Breadcrumbs:** record and review a timestamped route trail, with pause/resume and clear track state.
- **4WD / Off-road profile:** emphasize trail navigation, heading, speed, distance, GPS quality, battery reserve, and offline-map coverage.
- **Companion Follow:** display a selected companion's explicitly shared, timestamped location during a group trip. This is not passive detection of nearby people; proximity alone cannot establish that someone is following you.
- **Consent-based sharing:** sharing is visibly enabled, limited to selected recipients, and can be stopped by the person sharing.

Any controls or companion states shown in this simulator are demonstrations only. They do not record actual GPS tracks, pair with another device, detect people, or transmit location data.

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
