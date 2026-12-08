> **Chapter 9 of 32** · in game: `manual reports`

## Anatomy of a report

|  |  |  |
|---|---|---|
| **ENG** | T+036 | ▲ Coolant 1062 K (+18 K/t), reactor 70%. |
| **│** | │ | │ └ headline: the one thing the officer wants you to know |
| **│** | │ | └ status: ● nominal ▲ caution/warning ■ critical |
| **│** | └ when the report was made (it ages; reports refresh every 3 ticks) |  |
| **└ station** |  |  |

briefing <station> adds figures, detail and a recommendation:

```text
Recommend: Deploy radiators or cut the reactor, or we start cooking.
```

## What each station reports

|  |  |
|---|---|
| **HELM** | heading and speed, fuel and Δv, closest approach (CPA) to the contact, distance to the beacon and the patrol zone edge |
| **TAC** | fire-control track and its error, estimated Pk per slug, range and flight time, capacitors, missiles, weapons free/hold, PD |
| **ENG** | coolant temperature and trend, reactor output, power vs demand, radiators, flushes left, damage, time to critical heat |
| **SENS** | contact bearing, range, error and closing speed; analysis results |
| **EW** | how far away we can be detected, enemy emitters heard |

Every station also shows its doctrine posture, anything doctrine is held back from doing ("wants to fire 2, but weapons are on **hold**"), settings you hold by direct order, and posture conflicts with other stations.

## The captain's map is secondhand

show map plots the contact from the last Sensors **report**, dead-reckoned (coasted) to now. Its ring grows with the report's age. A fresh report round ( report, 1 tick) sharpens it.

## Examples

| Command | What it does |
|---|---|
| `status` | the board |
| `show reports` | every report with all its figures |
| `report; x` | fresh reports, then let the tick pass |
| `briefing eng` | Engineering's full story |

---

← [Objectives, pipelines and links](Objectives-pipelines-and-links) · [Contents](Home#-the-manual) · [Crew doctrine and postures](Crew-doctrine-and-postures) →
