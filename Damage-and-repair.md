> **Chapter 24 of 32** · in game: `manual damage`

## Hull and subsystems

The hull has 100 points. Slugs do 12, missiles 30. At 0 the ship is lost. Each hit also damages one subsystem, chosen at random (deployed radiators are twice as likely to be hit). Integrity 0-100% scales what it does:

|  |  |  |  |
|---|---|---|---|
| **Reactor** | maximum output | Drive | thrust |
| **Radiators** | heat rejection | Sensors | detection |
| **Weapons** | charging, dispersion | EW | jamming, ECCM, hearing |
| **Life Support  crew fatigue** |  |  |  |

Heat above 1,300 K also damages random subsystems each tick.

## Repair

repair <subsystem> takes 4 ticks (crew time, scaled by alert) and adds 35% integrity. Damage-control posture repairs first.

## Examples

| Command | What it does |
|---|---|
| `ENG ⟫ show damage` | integrity bars for every subsystem |
| `ENG ⟫ repair radiators` |  |
| `posture eng damage-control` |  |
| `ask eng power-margin` | a damaged reactor makes less power |

---

← [Jamming, EMCON and signal analysis](Jamming-EMCON-and-signal-analysis) · [Contents](Home#-the-manual) · [Gravity and orbits](Gravity-and-orbits) →
