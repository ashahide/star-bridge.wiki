> **Chapter 4 of 32** · in game: `manual missions`

Pick a mission from the New Game screen, or start one directly:

```text
starbridge --scenario picket --role captain --seed 4417
```

The same seed always gives the same encounter, so you can replay a fight you lost and try something different.

## Picket duty (--scenario picket, 90 ticks)

Hold the beacon near the moon Kessel against an unknown contact.

We are on picket at Beacon 7, in orbit 1,500 km above the moon Kessel. An unknown contact is coasting dark toward the beacon. Command believes it is a raider. Stay within 500 km of the beacon until relief arrives, or neutralize the contact. Kessel blocks sensors and fire: use it, but don't hit it. Win: contact destroyed, contact withdraws beyond 500 km, or relief arrives. Lose: ship destroyed, or more than 5 ticks outside the patrol zone.

## Sandbox (--scenario sandbox, 90 ticks)

Training: a contact coasts past. It does not fight back.

Training run. An unidentified ship is coasting past our patrol area. Find it, identify it, and practice the drill. It will not fight back.

## The enemy

The raider is a Hornet-class frigate, a match for our Justiciar with the same physics and its own sensors (see `manual fleets`). It knows only what its sensors tell it: our heat, our drive plume and our radar give us away. It runs a simple doctrine:

|  |  |
|---|---|
| **SEARCH** | coast dark (radiators stowed, reactor 30%) toward the beacon |
| **ENGAGE** | once its track on us is better than ±20 km inside 300 km: hand off to fire control, lock FC radar inside 220 km, launch missiles in pairs every 12 ticks inside 250 km, fire 2 slugs whenever its Pk estimate is 40% or better, jam when it hears our radar, jink when our FC radar is on it, brake to hold about 70 km away |
| **WITHDRAW** | below 50% hull or with its weapons wrecked: full burn away |

It can do one combat action per tick, like our crew. It uses decoys against our missiles and point defense when we launch.

## Examples

| Command | What it does |
|---|---|
| `ask ew detected-by` | EW estimates how well it is tracking us |
| `@ew analyze` | the same, done by EW (2 ticks) |
| `ask sens contact-class Sensors' analysis: class, heat, damage` |  |
| `show crew` | see your answer arrive in the log |

---

← [Time, ticks and orders](Time-ticks-and-orders) · [Contents](Home#-the-manual) · [Commanding the ship](Commanding-the-ship) →
