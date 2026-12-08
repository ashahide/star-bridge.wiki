> **Chapter 13 of 31** · in game: `manual eng`

```text
Engineering keeps the ship alive: reactor output, the coolant loop, the
power bus and damage control.

The reactor turns 35% of its heat into electricity; the rest, plus drive
waste, goes into the coolant. Radiators are the only way out. Deployed
they shed about 13× more heat than stowed, but make us bright in infrared
and 1.8× bigger as a target.

At 40% reactor: deployed settles near 865 K; stowed reaches heat damage
(1,300 K) in about 34 ticks and SCRAMs (1,450 K) at about 47. The reactor
follows its setting with a lag: 39% of the gap closes each tick.

When demand exceeds supply, loads are fed in priority order; whatever is
at the bottom browns out (see manual power).
```

### ◆ REFERENCE

```text
Engineering (ENG) orders. Captain relays them with @eng <order>; the station types them directly:
  reactor <pct 0-120%>        1t     Set reactor output (over 100% needs captain's override)
  radiators <deploy|stow>     2t     Deploy (cool, bright, big target) or stow radiators
  flush                       1t     Emergency coolant flush: −250 K now, bright IR flare
  priority <life-support|drive|sensors|weapons|ew> 1t
                                     Move a load to the top of the power priority list
  repair <reactor|drive|radiators|sensors|weapons|ew|life-support> 4t
                                     Damage control on a subsystem (+35% integrity)
  restart                     4t     Restart the reactor after a SCRAM (comes back at 20%)
Captain's authority over Engineering (@eng <order> or just <order>, captain only):
  authorize <on|off>          1t     Engineering safety override (reactor >100%, no auto-SCRAM)
Questions (captain: ask eng <topic> [key=value], 1 tick):
  ticks-to-critical                  When we overheat, optionally at reactor=<pct> radiators=<deploy|stow>
  power-margin                       Power supply versus demand
Console panels (the station's 'show <panel>'; the captain never sees them):
  power                              Reactor and power bus
  thermal                            Coolant loop, trend and projection
  damage                             Hull and subsystem integrity
Postures (captain: posture eng <name>; 'doctrine eng' for the rules):
  balanced *                         Keep coolant under 1,100 K, meet demand where possible
  max-power                          Run hot: full reactor, radiators out, accept heat risk
  cold-running                       Signature first: radiators stowed, minimum reactor
  damage-control                     Repairs first, conservative power
```

### ◆ EXAMPLES

```text
  reactor 30                less power, less heat
  radiators stow            go dark (2 ticks); watch the heat clock
  flush                     -250 K now; bright flare (3 per mission)
  priority weapons          feed the guns before everything else
  repair drive              4 ticks, +35% integrity
  restart                   after a SCRAM, once below 1,100 K
  show thermal              coolant, trend, time to critical
  As captain:  ask eng ticks-to-critical reactor=60 radiators=stow
```

---

← [Station: Tactical](Station---Tactical) · [Contents](Home#-the-manual) · [Station: Sensors](Station---Sensors) →
