# EVAC CEAVI — Campus Evacuation Simulation

![PTV Vissim](https://img.shields.io/badge/simulation-PTV%20Vissim%20%2F%20Viswalk-0055A5)
![Status](https://img.shields.io/badge/status-in%20progress-yellow)

**A pedestrian evacuation model of the UDESC CEAVI campus (Santa Catarina, Brazil), built in PTV Vissim/Viswalk.**

The project extends **EvacImbuia**, Fábio Frare's evacuation model of the *Bloco Imbuia* building,
so that it covers nearly the whole campus. The goal is to measure evacuation times and find
bottlenecks such as stairs, corridors and exits, and then compare design alternatives before any
change is made in the real building.

## What is in the repository

| Path | Content |
|---|---|
| `model/EvacImbuia.vissimpdb` | Vissim scenario-management database: the base scenario plus 55 variants |

The scenarios compare:

- **Base scenario**: the current layout.
- **Stair variants** (`Escada 1–4`): changes to stair use and capacity.
- **Exit variants** (`Saídas 1–3`): alternative exit configurations.
- **Simulations 1–48**: parameter sweeps, many of them with **two extra ground-floor exits** added.

## How to open

1. Install PTV Vissim with the Viswalk module (a student license is available through UDESC).
2. Place the network file (`.inpx`) and the scenario folders next to `model/EvacImbuia.vissimpdb`.
3. Open the project in Vissim and choose a scenario in **Scenario Management**.

## Roadmap

- [ ] Add the network (`.inpx`) and scenario modification files
- [ ] Publish evacuation-time results per scenario (tables and charts)
- [ ] Add screenshots or a short video of the simulation

## Credits

- Original *Bloco Imbuia* model: **Fábio Frare** (EvacImbuia)
- Campus extension: **Luan Caetano** and collaborators, UDESC CEAVI
