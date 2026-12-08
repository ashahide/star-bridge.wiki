> **Chapter 15 of 31** · in game: `manual ew`

```text
Electronic Warfare manages who sees whom. It knows our own signatures and
listens for the enemy's emissions: search radar, jamming, and the
fire-control lock that means slugs are coming.

jam raises the noise in enemy radars (until they burn through, about
100 km) but makes us loud. eccm cuts enemy jamming to a third, for 30 MW.
emcon silences all our emitters: radar, FC radar and jammer.
decoys are bright emitters that drag enemy tracks and missile seekers off
the ship. analyze estimates how well the enemy is tracking us.
```

### ◆ REFERENCE

```text
Electronic Warfare (EW) orders. Captain relays them with @ew <order>; the station types them directly:
  jam <on|off>                1t     Jam enemy radar (they can still home on the noise)
  eccm <on|off>               1t     Counter enemy jamming (costs power)
  emcon <on|off>              1t     Emissions control: silences radar, FC radar and jamming
  decoy                       1t     Launch a decoy
  analyze                     2t     Signal analysis: how well is the contact tracking us?
Questions (captain: ask ew <topic> [key=value], 1 tick):
  detected-by                        Are we being tracked?
  signature                          Our signatures
Console panels (the station's 'show <panel>'; the captain never sees them):
  signature                          Our signatures and detectability
  emissions                          Emitters we can hear
Postures (captain: posture ew <name>; 'doctrine ew' for the rules):
  standard *                         ECCM when jammed, a decoy against inbound missiles
  stealth                            EMCON, no jamming
  defensive                          Jam whenever targeted, decoys early
```

### ◆ EXAMPLES

```text
  emcon on                  go silent (kills radar, FC radar, jammer)
  jam on                    degrade their radar; we become loud
  eccm on                   fight their jamming
  decoy                     launch one decoy (4 per mission)
  analyze                   how well are they tracking us? (2 ticks)
  show signature            how far away we can be seen, and why
  show emissions            what we hear from them
  As captain:  ask ew detected-by     @ew emcon on
```

---

← [Station: Sensors](Station---Sensors) · [Contents](Home#-the-manual) · [Heat and running dark](Heat-and-running-dark) →
