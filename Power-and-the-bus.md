> **Chapter 17 of 32** · in game: `manual power`

## The bus

The reactor makes up to 500 MW of electricity (setting × 500 MW × reactor integrity). It is shared by five loads, fed in **priority** order; a load that gets less than it asks for works proportionally worse.

## Typical demand

|  |  |
|---|---|
| **Life support** | 15 MW + alert readiness (**yellow** +10, **red** +25) |
| **Drive** | 60 MW × throttle (or 35% while evasive) |
| **Sensors** | 10 MW, +50 MW with active radar |
| **Weapons** | 60 MW charging, +25 MW point defense, +40 MW FC radar |
| **EW** | 80 MW jamming, +30 MW ECCM |

Default priority: life support, sensors, weapons, EW, drive.

## What a brownout does

|  |  |
|---|---|
| **Drive** | less thrust Sensors shorter detection range |
| **Weapons** | slower charging, FC radar weaker |
| **EW** | weaker jamming Life fatigue builds faster |

## Examples

| Command | What it does |
|---|---|
| `ask eng power-margin` | supply vs demand |
| `@eng priority weapons` | guns first, everything else after |
| `@eng reactor 80` | more power... and more heat |
| `ENG ⟫ show power` | every load, its demand and satisfaction |

---

← [Heat and running dark](Heat-and-running-dark) · [Contents](Home#-the-manual) · [Motion, fuel and turning](Motion-fuel-and-turning) →
