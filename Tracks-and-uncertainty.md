> **Chapter 20 of 31** · in game: `manual tracks`

### ◆ WHAT A TRACK IS

```text
A track is a station's best estimate of a contact: position, velocity and
how uncertain both are (the ±, one standard deviation). It is a Kalman
filter with a constant-velocity model:
  between measurements the estimate coasts and the ± GROWS, faster if the
  target might be accelerating (we assume up to 2 m/s²);
  each measurement pulls the estimate toward it and SHRINKS the ±.
```

### ◆ WHO HAS WHICH TRACK

```text
  Sensors   the master track, updated every tick it detects the contact
  Tactical  its own fire-control copy, from a hand-off; it only improves
            with the FC radar locked, otherwise it ages
  Captain   the track in the last Sensors report, coasted to now
crosscheck sens tac  measures how far apart Sensors' and Tactical's
estimates are. A track worse than ±150 km is dropped.
```

### ◆ DECOYS AND TRACKS

```text
A decoy competes for measurements: some ticks the enemy measures the
decoy instead of us, dragging its estimate away. Fire-control radar is
range-gated: only decoys within max(3σ, 2 km) of its prediction can fool it.
```

### ◆ EXAMPLES

```text
  ask sens track-confidence     error, age, quality of the master track
  crosscheck sens tac           is Tactical's copy stale?
  @sens handoff                 give Tactical a fresh copy
  SENS ⟫ show track             the track and its plot
```

---

← [Signatures and detection](Signatures-and-detection) · [Contents](Home#-the-manual) · [Railguns](Railguns) →
