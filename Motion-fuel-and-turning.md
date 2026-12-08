> **Chapter 18 of 31** · in game: `manual motion`

### ◆ EVERY TICK

```text
  1. turn up to 30° toward the ordered heading
  2. burn: Δv = Isp·g0·ln(m0/m1), exact rocket equation over the tick
  3. velocity += thrust Δv + gravity × 10 s
  4. position += velocity × 10 s (the NEW velocity)
The ship weighs 2,000 t dry plus up to 150 t of fuel. Thrust 4 MN,
Isp 3,000 s: about 1.86 m/s² full, 2.0 m/s² nearly empty.
```

### ◆ WHAT THAT MEANS

```text
  19 m/s of speed change per tick at full throttle
  1.36 t of fuel per tick at full throttle (110 ticks per tank)
  stopping from 700 m/s takes about 37 ticks and ~130 km (plus ~40 km
  coasting while you flip)
  a 180° turn takes 6 ticks, during which you are not burning
```

### ◆ CLOSEST APPROACH (CPA)

```text
Helm projects the contact's track and ours as straight lines and reports
the minimum distance and when it happens. A burn by either ship changes it.
```

### ◆ EXAMPLES

```text
  ask helm cpa            when and how close
  ask helm fuel           fuel, Δv, ticks of full burn left
  @helm point away; @helm throttle 50
  @helm throttle 0        coast (the drive is our brightest signature)
```

---

← [Power and the bus](Power-and-the-bus) · [Contents](Home#-the-manual) · [Signatures and detection](Signatures-and-detection) →
