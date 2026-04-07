# EEMS-NECAR Hybrid Shield – 27% Efficient Reusable Heat Shield

**TL;DR:** A heat shield that recovers 27% of reentry energy as electricity, reusable 10-20 times, 18 kg/m², using only existing technologies (Cs thermionics + selective emitter + TPV + Li heat pipes + batteries).

## Why does this exist?
No one has built this because no one integrated existing technologies. This repo is the blueprint.

## The 5 layers (from outside to inside)

| Layer | Function | Material | Efficiency | Status |
|-------|----------|----------|------------|--------|
| 1 | Thermionic converter | W + Cs | 17% | TRL 7 (Topaz program) |
| 2 | Selective emitter | W + SiO₂ multilayer | 65% reflected | TRL 4 (lab, cm²) |
| 3 | TPV converter | InGaAs/InP | 35% | TRL 7 (Antora Energy, 2023) |
| 4 | Passive cooling | Li heat pipe | 95% | TRL 7 (space nuclear) |
| 5 | Storage | Li-ion + supercap | 90% | TRL 9 |

## Energy flow (500 MJ/m² reentry)

- Layer 1: 500 → 85 MJ electric + 415 MJ heat
- Layer 2: 415 → 270 MJ reflected back, 145 MJ transmitted
- Layer 3: 145 → 50 MJ electric + 95 MJ dissipated
- **Total electric: 135 MJ/m² → 27% efficiency**

## Mass breakdown: ~18 kg/m²
- Thermionic: 3 kg/m²
- Selective emitter: 1 kg/m²
- TPV: 2 kg/m²
- Heat pipes: 5 kg/m²
- Support structure: 7 kg/m²

## Cost estimate: $15-25k/m² today → <$10k/m² at scale

## What's missing?
Scaling the selective emitter from cm² to m². Everything else exists.

## License: CC0 – Public Domain
Build it. Improve it. Don't patent it.

## Contact / Discussion
Open an issue or email (concept is free, no rights reserved).# Eems-necar-hybrid
