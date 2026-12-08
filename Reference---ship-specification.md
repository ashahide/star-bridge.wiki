> **Chapter 28 of 31** · in game: `manual ref-ship`

```text
The frigate class: ours, and the raider's. Values from the game itself.
```

### ◆ MASS AND DRIVE

```text
  Dry mass               2000 t
  Fuel                   150 t            full tank
  Max thrust             4.0 MN
  Specific impulse       3000 s           exhaust 29.4 km/s
  Acceleration           1.86 m/s²        full tank; 2.00 empty
  Fuel flow              1.36 t/tick      at full throttle
  Δv, full tank          2128 m/s         110 ticks of full burn
  Turn rate              3°/s             30° per tick
  Evasive side thrust    35%              of max thrust
```

### ◆ REACTOR AND HEAT

```text
  Reactor max            500 MW           electric
  Efficiency             35%              the rest is heat
  Reactor lag            τ 20 s           39% of the gap per tick
  Coolant heat capacity  250 MJ/K
  Radiators deployed     20000 m²
  Radiators stowed       1500 m²
  Emissivity             0.90
  Drive waste heat       200 MW           at full thrust
  Coolant flush          −250 K           3 per mission
```

### ◆ SIGNATURE AND SIZE

```text
  Drive plume IR         5 GW             at full thrust
  Flush flare IR         4 GW             halves each tick
  Hull radius            60 m             108 m radiators deployed
  Hull                   100
```

### ◆ RAILGUN

```text
  Capacitor bank         2.0 GJ           4 slugs
  Energy per slug        0.5 GJ           30% to coolant
  Charging power         60 MW            1.2 slugs/tick
  Capacitor leak         0.10%/tick
  Slug speed             8 km/s
  Slug damage            12 hull          + a subsystem hit
  Dispersion             0.2 mrad         20 m per 100 km, 1σ
```

### ◆ MISSILES

```text
  Magazine               6
  Acceleration           250 m/s²         60 s of burn
  Δv                     15 km/s          40% kept for homing
  Launch speed           100 m/s
  Seeker range           40 km
  Damage                 30 hull
  Lifetime               400 s
```

### ◆ DEFENSES

```text
  Point defense range    15 km
  PD kill rate           0.25 /s          while a missile is inside
  Decoys                 4
  Decoy IR / EM          3 GW / 100 MW
  Decoy life             120 s            ejected at 200 m/s
  FC radar cue           ±20 km           track needed to lock

POWER LOADS (demand)
  Life support           15 MW            +10 YELLOW, +25 RED
  Drive                  60 MW            × throttle
  Sensors                10 MW            +50 active radar
  Weapons                60 MW            charging; +25 PD, +40 FC radar
  EW                     80 MW            jamming; +30 ECCM
```

---

← [Panes](Panes) · [Contents](Home#-the-manual) · [Reference: constants and formulas](Reference---constants-and-formulas) →
