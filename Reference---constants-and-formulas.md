> **Chapter 29 of 31** · in game: `manual ref-physics`

### ◆ TIME

```text
  Tick                   10 s             every rule advances exactly one tick
```

### ◆ PHYSICAL CONSTANTS

```text
  g0                     9.80665 m/s²     standard gravity (for Isp)
  σ Stefan-Boltzmann     5.67e-08         W/(m²·K⁴)
  Background             3 K              deep space
```

### ◆ COOLANT THRESHOLDS

```text
  Warning                1100 K           reactor restart needs below this
  Heat damage            1300 K           30%/tick chance of 5-10% to a system
  SCRAM                  1450 K           unless overridden
  Containment failure    1700 K           ship lost
```

### ◆ SENSOR CONSTANTS

```text
  IR gain                1e+04            passive SNR per W/m²
  EM gain                5e+04
  Radar constant         1e+22            SNR·m⁴
  FC radar gain          ×4               narrow beam
  Jamming constant       3e+11            noise·m²
  ECCM factor            0.33             of jamming left
  Passive angular        0.020            error ≈ R·k/√SNR
  Active angular         0.001
  Min passive error      50 m
  Min active error       3 m
  Track process accel    2.0 m/s²         how fast ± grows
  Track dropped at       ±150 km
  FC range gate          max(3σ, 2 km)    decoys outside are ignored
  Platform shake         0.5 m/s²         own accel that doubles dispersion

FORMULAS (one tick, in order)
  power     loads fed in priority order from reactor output
  turn      heading moves ≤ turn rate × 10 s toward the order
  burn      Δv = Isp·g0·ln(m0/m1)     fuel = F·Δt/(Isp·g0)
  velocity  v += Δv_thrust + g·Δt      g = Σ GM/r² toward each body
  position  x += v·Δt                  (new v: semi-implicit Euler)
  reactor   P += (1 − e^(−Δt/τ)) × (setting × max − P)
  heat      T += Δt × (P/η + drive waste − εσA(T⁴ − 3⁴)) / C
  caps      E = min(max, (1 − leak·Δt)·E + charge·Δt)
```

### ◆ DETECTION

```text
  passive SNR = eff × (IR·IRgain + EM·EMgain) / r²
  radar SNR   = eff × K / r⁴ / (1 + jamming noise)
  jam noise   = JamK × jammer eff / r²  (×1/3 with ECCM)
  P(detect)   = 1 − e^(−SNR/2) each tick
  error σ     = max(min, r × angular / √SNR) per axis
```

### ◆ PASSIVE DETECTION RANGE OF A SHIP LIKE OURS (SNR 3)

```text
  Cold, stowed, 600 K    186 km
  Normal, deployed       780 km
  Radar on               1508 km
  Full burn              4156 km
  Search radar reach     240 km
  FC radar reach         340 km
  Burn-through vs jammer 104 km           163 km with ECCM

EQUILIBRIUM COOLANT TEMPERATURE (heat out = heat in, no drive)
  Reactor 25%            769 K deployed   1470 K stowed
  Reactor 40%            865 K deployed   1653 K stowed
  Reactor 70%            995 K deployed   1901 K stowed
  Reactor 100%           1088 K deployed  2078 K stowed

Stowed, every setting settles above the 1,300 K damage line: running dark
is always on a clock.
```

---

← [Reference: ship specification](Reference---ship-specification) · [Contents](Home#-the-manual) · [Reference: doctrine metrics](Reference---doctrine-metrics) →
