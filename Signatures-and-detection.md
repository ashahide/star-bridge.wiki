> **Chapter 19 of 31** · in game: `manual detection`

### ◆ SIGNATURES

```text
  Infrared  everything we radiate (ε σ A T⁴), plus the drive plume
            (5 GW at full thrust), plus flares from flushes and decoys
  EM        100 kW baseline; +100 MW radar; +100 MW FC radar;
            +1 GW jamming; EMCON cuts everything to 2 kW
```

### ◆ PASSIVE DETECTION

```text
  SNR = (IR × 10⁴ + EM × 5×10⁴) / range²      detection: SNR ≥ ~3
Rough passive detection ranges of a ship like ours:
  cold, radiators stowed, 600 K      ~190 km
  normal, radiators out, 650 K       ~780 km
  radar on                         ~1,500 km
  jamming or full burn             ~4,000 km
Passive fixes are soft: error ≈ range × 0.02 / √SNR (at least 50 m).
```

### ◆ ACTIVE RADAR

```text
  SNR = 10²² / range⁴ / (1 + jamming noise)
Reaches about 240 km (FC radar, 4× gain: ~340 km). Error ≈ range × 0.001
/ √SNR (at least 3 m). Each tick, detection succeeds with probability
1 − e^(−SNR/2).
```

### ◆ BODIES BLOCK SIGHT

```text
A moon between two ships blocks sensors, radar, jamming and slugs.
```

### ◆ EXAMPLES

```text
  ask ew detected-by       EW's estimate of how well they see us
  EW ⟫ show signature      our IR, EM and detectability, and why
  @sens scan               one sharp radar fix; we are loud for a tick
  @ew emcon on             silence (passive sensors still work)
```

---

← [Motion, fuel and turning](Motion-fuel-and-turning) · [Contents](Home#-the-manual) · [Tracks and uncertainty](Tracks-and-uncertainty) →
