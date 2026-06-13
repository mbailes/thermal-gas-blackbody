# Thermal Gas → Blackbody Radiation

An interactive, in-browser simulation that connects the **kinetic theory of gases**
to **blackbody radiation**. A 3D hard-sphere gas thermalises to the Maxwell–Boltzmann
distribution purely through elastic collisions; every collision can emit a photon, and
the tally of emitted photons builds a thermal spectrum in real time.

**▶ Live demo:** https://mbailes.github.io/thermal-gas-blackbody/

No build step, no dependencies to install — it's a single `index.html`
(Three.js is loaded from a CDN). Just open it.

## What it shows

- **3D box (left):** a gas of hard spheres flying and colliding elastically. Drag to
  rotate, scroll to zoom. Collisions and wall bounces emit **photons**, drawn as flashes
  coloured by frequency (red = low energy → violet = high).
- **Gas speed histogram:** relaxes to the **3D Maxwell–Boltzmann** curve, driven only by
  collisions (it starts with every particle at the same speed).
- **Photon spectrum:** the accumulated emitted-photon energies, overlaid with the **Wien**
  and **Planck** laws.

## The physics: Wien vs Planck (the toggle)

Each collision attempts to emit a photon of frequency ν with probability ∝ ν² (the
cavity mode density), allowed only if hν ≤ the collision energy (energy conservation).
Integrated over the Boltzmann-distributed collision energies this gives the **Wien**
spectrum, `ν²·e^(−hν/kT)`.

Flip the **emission model** to **Planck** and the probability is multiplied by the
**stimulated-emission / Bose factor** `(1 + n) = 1/(1 − e^(−hν/kT))`, which turns Wien
into Planck exactly:

```
Wien:    p ∝ ν²·e^(−hν/kT)
Planck:  p ∝ ν²·e^(−hν/kT)·(1+n)  =  ν² / (e^(hν/kT) − 1)
```

At high frequency `(1+n) → 1` so the two agree; at low frequency `(1+n)` is large — that
lift is the Rayleigh–Jeans excess that spontaneous emission alone can't supply. It is the
same physics that resolved the ultraviolet catastrophe and launched quantum theory.

## Controls

- **Tracked particles** — trace the paths of N randomly chosen particles.
- **Emission model** — Wien (spontaneous only) ↔ Planck (with stimulated emission).
- **Show** — toggle particles / trajectories / photons.
- **Reset** — re-randomise the gas (single-speed start) and clear the spectrum.

## Caveats (it's a teaching model, not a physics engine)

- Photon energy is *tallied*, not drained from the gas, so the gas stays at fixed T
  (optically-thin emission).
- The hard-sphere clusters and emission rule are tuned for clarity, not literal accuracy.

## Run locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## License

MIT
