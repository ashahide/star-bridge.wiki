> **Chapter 25 of 32** · in game: `manual orbits`

## Gravity

Planets and moons are on fixed paths and pull on ships, missiles and decoys with point-mass gravity every tick: g = GM / r². Kessel (Picket Duty) has GM 4.9×10¹² m³/s² and a 1,000 km radius; at the beacon's orbit (2,500 km from its center) gravity is about 0.8 m/s² and orbital speed about 1.4 km/s.

## What you notice

Everything near the moon falls around it together, so relative motion is what matters in a fight. Over tens of ticks gravity bends paths: a straight-line intercept curves. Coming too close means a collision.

## Orbit reports

Helm reports our orbit around the nearest body: lowest and highest altitude (periapsis, apoapsis), eccentricity and period, or "escape". A periapsis below the surface is a collision course.

## Pointing along the orbit

|  |  |
|---|---|
| **prograde / retrograde** | along / against velocity relative to the body |
| **radial-in / radial-out** | toward / away from the body |

Burning prograde raises the far side of the orbit; retrograde lowers it.

## Examples

```text
ask helm periapsis
@helm point prograde; @helm throttle 20
HELM ⟫ show orbit
```

---

← [Damage and repair](Damage-and-repair) · [Contents](Home#-the-manual) · [Using the console](Using-the-console) →
