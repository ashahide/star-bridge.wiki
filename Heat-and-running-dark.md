> **Chapter 16 of 31** · in game: `manual heat`

### ◆ THE COOLANT LOOP

```text
Every tick, one rule:
  T(next) = T + 10 s × (heat in − heat out) / C        C = 250 MJ/K
  heat in  = reactor electric output / 0.35  +  200 MW × thrust
  heat out = ε σ A T⁴   (ε 0.9, σ Stefan-Boltzmann, A radiator area)
A = 20,000 m² deployed, 1,500 m² stowed. Heat out rises with T⁴: a hot
ship sheds heat much faster than a cool one, so temperature settles where
heat out equals heat in (the equilibrium).

EQUILIBRIUM AND TIME TO TROUBLE (from 650 K)
  reactor   deployed settles at   stowed: damage at / SCRAM at
    25%          ~770 K               ~63 ticks / ~122 ticks
    40%          ~865 K               ~34 ticks /  ~47 ticks
    70%          ~995 K               ~18 ticks /  ~23 ticks
   100%         ~1090 K               ~13 ticks /  ~16 ticks
Railgun shots add 30% of their 0.5 GJ to the coolant; full burns add up
to 200 MW.
```

### ◆ THRESHOLDS

```text
  1,100 K  warning; a reactor restart needs coolant below this
  1,300 K  components take random heat damage each tick
  1,450 K  reactor SCRAM: output falls to zero (unless overridden)
  1,700 K  containment failure: the ship is lost
```

### ◆ RUNNING DARK

```text
Stowed radiators shrink our heat signature about 13× and our hit radius
from 108 m to 60 m. The price is a clock. Flushing coolant (−250 K)
buys time, but the flare is as bright as a burn for a moment.
```

### ◆ EXAMPLES

```text
  ask eng ticks-to-critical radiators=stow            how long can we hide?
  ask eng ticks-to-critical reactor=25 radiators=stow and at minimum power?
  @eng radiators stow; @eng reactor 25                go dark
  ENG ⟫ show thermal      the projection line counts down to critical
```

---

← [Station: Electronic Warfare](Station---Electronic-Warfare) · [Contents](Home#-the-manual) · [Power and the bus](Power-and-the-bus) →
