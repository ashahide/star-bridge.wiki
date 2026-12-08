> **Chapter 11 of 31** · in game: `manual helm`

```text
Helm flies the ship. It thinks in vectors: where we are going, how fast,
and how much delta-v (Δv) we have left to change that.

The drive gives about 1.9 m/s² (19 m/s per tick) at full throttle and
burns 1.36 t of fuel per tick doing it: a full tank is about 110 ticks of
burning, or 2.1 km/s of Δv. Fuel never comes back.

Turns are physical: 3°/s, so 30° per tick. A 180° flip takes 6 ticks and
Helm is busy the whole time. The drive pushes along the bow, so turning
comes before burning.

Burns are bright: a full burn is seen thousands of km away. Evasive jinks
add random sideways thrust (35% of full) every tick; they make us hard to
hit at long range, cost fuel, add drive heat, and draw drive power.

"point at/away" uses Sensors' track; "point beacon" our own navigation;
prograde/retrograde/radial use our orbit around the nearest body.
```

### ◆ REFERENCE

```text
Helm (HELM) orders. Captain relays them with @helm <order>; the station types them directly:
  heading <deg 0-359.99deg>   varies Turn to a compass heading (time depends on the turn)
  throttle <pct 0-100%>       1t     Set main drive throttle
  point <at|away|beacon|prograde|retrograde|radial-in|radial-out> varies
                                     Point the bow at/away from the contact, at the beacon, or along the orbit
  evasive <on|off>            1t     Random jinks: spoils firing solutions, costs fuel and heat
Questions (captain: ask helm <topic> [key=value], 1 tick):
  cpa                                Closest approach to the contact
  fuel                               Fuel and Δv remaining
  periapsis                          Our orbit around the nearest body
  beacon                             Where we are relative to the patrol beacon
Console panels (the station's 'show <panel>'; the captain never sees them):
  nav                                Heading, velocity, fuel, closest approach
  map                                Plot of the contact from Sensors' track
  orbit                              Orbit around the nearest body
Postures (captain: posture helm <name>; 'doctrine helm' for the rules):
  hold *                             Hold station near the beacon; open the range if the contact will pass close
  evasive                            Hold station, and jink whenever threatened
  economy                            Minimal burns, preserve Δv
```

### ◆ EXAMPLES

```text
  heading 090               turn to east (3 ticks from north)
  point away; throttle 60   turn tail and open the range
  point beacon              face the patrol beacon
  evasive on                start jinking
  show nav                  heading, velocity, fuel, CPA, beacon
  show map                  plot of the contact from Sensors' track
  As captain:  ask helm cpa     ask helm beacon     @helm throttle 0
```

---

← [Crew doctrine and postures](Crew-doctrine-and-postures) · [Contents](Home#-the-manual) · [Station: Tactical](Station---Tactical) →
