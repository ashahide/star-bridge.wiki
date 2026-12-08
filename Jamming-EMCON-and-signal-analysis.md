> **Chapter 23 of 31** · in game: `manual jamming`

### ◆ WHAT EW HEARS

```text
EW listens for enemy emissions (anything loud enough for passive SNR 3):
search radar, jamming, and a fire-control lock on us. Each is called out
in the log when it starts. A lock means slugs are coming.
```

### ◆ JAMMING

```text
Our jammer adds noise to enemy radars: noise = 3×10¹¹ / range². Their
radar burns through at about 100 km (160 km if they use ECCM). Jamming
costs 80 MW and makes us visible at thousands of km.
```

### ◆ ECCM

```text
Cuts the effect of enemy jamming on our radars to a third. 30 MW.
```

### ◆ EMCON

```text
Emissions control: no radar, no FC radar, no jamming, EM down to 2 kW.
Passive sensors still work. Doctrine and orders that emit are refused
while EMCON is on.
```

### ◆ SIGNAL ANALYSIS

```text
analyze (2 ticks) estimates how well the contact is tracking us, ±30%,
and whether its FC radar is on us.
```

### ◆ EXAMPLES

```text
  @ew emcon on              go quiet
  @ew jam on; @ew eccm on   loud and hard to track
  ask ew detected-by        are they tracking us?
  EW ⟫ show emissions       every emitter we hear
```

---

← [Missiles, point defense and decoys](Missiles-point-defense-and-decoys) · [Contents](Home#-the-manual) · [Damage and repair](Damage-and-repair) →
