> **Chapter 12 of 31** · in game: `manual tac`

```text
Tactical turns a track into a firing solution. It works from its OWN
fire-control (FC) track, which it gets when Sensors hands one off. That
copy ages: without the FC radar it only gets worse.

lock turns on the FC radar: a narrow beam that needs a cue (an FC track
better than ±20 km), then gives very sharp fixes. It emits: the enemy's
EW hears it. Decoys far from the target cannot fool a locked FC radar.

The estimated Pk (chance one slug hits) is Tactical's belief from its
track's uncertainty and an assumed target acceleration of 0.5 m/s². A
stale track or a jinking target makes it optimistic.

Railguns need charged capacitors: 2 GJ hold 4 slugs; charging draws
60 MW and refills about 1.2 slugs per tick. Missiles are fire-and-forget
on a copy of the FC track. Point defense guards against missiles.
```

### ◆ REFERENCE

```text
Tactical (TAC) orders. Captain relays them with @tac <order>; the station types them directly:
  charge <on|off>             1t     Charge the railgun capacitors (draws power)
  fire [slugs 1-4]            1t     Fire railgun slugs on the fire-control track
  launch [missiles 1-2]       1t     Launch missiles at the fire-control target
  lock                        2t     Fire-control radar lock (needs a cue; emits)
  unlock                      1t     Shut down the fire-control radar
  pd <on|off>                 1t     Arm or disarm point defense
Captain's authority over Tactical (@tac <order> or just <order>, captain only):
  roe <hold|free>             1t     Weapons free or hold: Tactical may not fire or launch until free (also @tac roe)
Questions (captain: ask tac <topic> [key=value], 1 tick):
  pk                                 Hit chance now, or at range=<km>
  magazine                           Weapons inventory
Console panels (the station's 'show <panel>'; the captain never sees them):
  weapons                            Capacitors, magazine, fire-control solution
  map                                Plot of the fire-control track and inbound missiles
Postures (captain: posture tac <name>; 'doctrine tac' for the rules):
  ready *                            Keep the capacitors charged; point defense when missiles are inbound
  defensive                          Point defense always armed, capacitors charged
  cold                               Weapons cold: no charging (saves power and heat); PD only for missiles
```

### ◆ EXAMPLES

```text
  charge on                 start filling the capacitors
  lock                      FC radar on (needs a hand-off first)
  fire 2 ?                  check cost and refusals first
  fire 2                    two slugs now
  launch 2                  two missiles
  pd on                     arm point defense
  show weapons              caps, magazine, solution, Pk, inbound
  As captain:  ask tac pk range=60km     @tac fire 2     @tac roe free
  Request:     @helm throttle 0     (from the Tactical console, 1 tick)
```

---

← [Station: Helm](Station---Helm) · [Contents](Home#-the-manual) · [Station: Engineering](Station---Engineering) →
