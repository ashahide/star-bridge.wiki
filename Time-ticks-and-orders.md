> **Chapter 3 of 31** · in game: `manual time`

### ◆ TICKS

```text
Time moves in ticks of 10 seconds. Nothing happens until you type
execute  (alias  x ). Bare, it runs until something needs you: a station
you gave an order to becomes free, a warning is raised, or 10 ticks pass.
execute -n N  runs exactly N ticks (1 to 30), whatever happens.
```

### ◆ ORDERS TAKE TIME

```text
Every order has a duration in ticks. Crew work (a repair, a scan, an
analysis) is scaled by the alert condition:
  GREEN ×1.25 (rounded)   YELLOW ×1   RED ×0.75 (rounded, minimum 1)
Physical work, like a turn, takes as long as physics says: the ship turns
3°/s, so 30° per tick, 6 ticks for a full reversal.
```

### ◆ ONE THING AT A TIME

```text
Each station, and the captain, works on one order at a time. Up to 3
more can wait in its queue. Five stations work in parallel. A relayed
order costs the captain 1 tick before the station even hears it.
```

### ◆ WHEN ORDERS TAKE EFFECT

```text
Settings and switches act when the order STARTS: throttle, reactor,
charge, pd, active, jam, eccm, emcon, fire, launch, decoy, flush, alert.
Physical work acts when it COMPLETES: radiators, repair, restart,
handoff, analyze, turns (heading/point).
lock is both: the radar emits from its first tick, and the lock is
acquired when it completes.
```

### ◆ FATIGUE

```text
Fatigue (0-100) rises 1/tick at RED, 0.3 at YELLOW, and recovers 0.8 at
GREEN; failing life support adds 1/tick. Above 50, each crew order has a
(fatigue-50)% chance of a fumble that adds a tick.
```

### ◆ REQUESTS BETWEEN STATIONS

```text
Manning a station, you can ask another one for something the same way
the captain relays an order:  @helm throttle 0  costs 1 tick of your
station's time, then the other station carries it out.
```

### ◆ CANCELLING

```text
cancel  stops your current order;  cancel all  also clears the queue.
Cancelling a turn stops the ship turning where it is.
```

### ◆ EXAMPLES

```text
  CAPT ⟫ @eng repair drive ?
  repair drive: 1 tick (captain relays) + 4 ticks at ENG
  CAPT ⟫ alert red
  CAPT ⟫ @eng repair drive ?
  repair drive: 1 tick (captain relays) + 3 ticks at ENG
    duration adjusted for alert RED

  TAC ⟫ @helm evasive off                   a request to Helm (1 tick)
  ENG ⟫ reactor 60; radiators stow; flush    three orders, two queue
  ENG ⟫ queue                                see them
  ENG ⟫ x -n 4                               run 4 ticks
```

---

← [Walkthrough: your first Picket Duty](Walkthrough---your-first-Picket-Duty) · [Contents](Home#-the-manual) · [Missions and the enemy](Missions-and-the-enemy) →
