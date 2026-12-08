> **Chapter 21 of 31** · in game: `manual weapons`

### ◆ HOW A SHOT WORKS

```text
Tactical aims where its FC track says the target will be when the slug
arrives (slugs fly at 8 km/s: 12.5 s to cover 100 km). The slug goes
where the target REALLY is. The miss is the sum of:
  track error (position, and velocity × flight time)
  the target's unknown acceleration × flight time² / 2 (burns, jinks)
  dispersion: 0.2 mrad, i.e. 20 m per 100 km (worse when damaged)
It hits if the miss is smaller than the target's radius: 60 m, or 108 m
with radiators deployed.
```

### ◆ SHOOT FROM A STEADY SHIP

```text
Dispersion grows with our own acceleration a when we fire:
  dispersion × (1 + a / 0.5 m/s²)
Full burn (1.9 m/s²): ×4.7. Jinking (~0.5 m/s²): ×2. Coasting: ×1.
Tactical's Pk estimate includes it. Helm piped into an attack job
(sens | tac | helm attack) holds the ship steady for each shot.
```

### ◆ ESTIMATED PK

```text
Tactical's Pk is 1 − exp(−R² / 2σ²) with σ² the sum of the variances above
(assuming 0.5 m/s² target acceleration).
```

### ◆ WHY RANGE MATTERS: DRIFT DURING FLIGHT

```text
A jinking ship pushes sideways at about 0.65 m/s². In flight time t it
drifts a·t²/2, and nobody can predict which way:
  range    flight time   jink drift   dispersion
   50 km      6.3 s         13 m          10 m
  100 km     12.5 s         51 m          20 m
  150 km     18.8 s        115 m          30 m
  200 km     25.0 s        205 m          40 m
Against a 60 m target, drift beyond ~60 m means most slugs miss. Inside
~100 km jinking stops helping much; beyond ~150 km it is decisive.
```

### ◆ COSTS

```text
Each slug takes 0.5 GJ (4 in a full bank; recharging 1.2/tick at 60 MW),
puts 150 MJ into the coolant, and does 12 hull damage plus a chance of
damaging a subsystem. Weapons must be FREE.
```

### ◆ EXAMPLES

```text
  ask tac pk                    our chance now
  ask tac pk range=60km         if we closed to 60 km
  @tac lock; x; @tac fire 2     sharpen the solution, then shoot
  @helm evasive on              make THEM miss
```

---

← [Tracks and uncertainty](Tracks-and-uncertainty) · [Contents](Home#-the-manual) · [Missiles, point defense and decoys](Missiles-point-defense-and-decoys) →
