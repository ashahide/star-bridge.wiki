> **Chapter 22 of 32** · in game: `manual missiles`

## Missiles

6 per mission. A missile leaves at 100 m/s, then boosts at 250 m/s² toward the target on a copy of the FC track, keeping 40% of its 60 s of burn for the end game. Inside 40 km its own seeker takes over and homes on whatever it sees best. It does 30 hull damage. It self-destructs after 400 s.

## Point defense

Armed PD engages missiles inside 15 km of the ship:

```text
P(kill) = 1 − exp(−0.25/s × seconds the missile spends inside 15 km)
```

scaled by weapons integrity and power. A missile closing at 3 km/s spends 5 s inside: 71%. At 6 km/s: 2.5 s, 46%. Slow missiles die. PD draws 25 MW and must be armed **before** the missile arrives.

## Decoys

4 per mission. A decoy is ejected at 200 m/s and burns bright (3 GW IR, 100 MW EM) for 120 s. It competes with the ship for enemy sensor fixes and can seduce a missile seeker when it acquires (inside 40 km): the seeker homes on whichever looks brighter. A seduced missile is not engaged by point defense, but it is not hitting us either.

## Examples

| Command | What it does |
|---|---|
| `@tac launch 2` | a salvo of two (FC track needed, weapons free) |
| `@tac pd on` | before the missiles arrive, not after |
| `@ew decoy` | one decoy |
| `ask tac magazine` | charged slugs, missiles left, PD state |

---

← [Railguns](Railguns) · [Contents](Home#-the-manual) · [Jamming, EMCON and signal analysis](Jamming-EMCON-and-signal-analysis) →
