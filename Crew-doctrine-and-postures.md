> **Chapter 10 of 31** · in game: `manual doctrine`

```text
Every station you are not manning has an officer. Officers do two kinds
of work:
  OBJECTIVES (jobs)  what you task them with: find, attack, evade, hide.
                     See manual objectives.
  POSTURES           how they REACT when not on a job: keep the plant
                     cool, arm point defense, drop decoys, hold station.
A posture is an ordered list of rules. When an officer is idle, the first
rule whose conditions hold, and whose order is allowed, is carried out,
with the same time cost as if you had ordered it. A job's rules replace
the posture while the job runs. Each action is logged with its reason
(in the bridge log with  chatter on ; always in  log  and  show crew ):
  ENG (balanced): radiators deploy: coolant high.
Rules read top to bottom; earlier rules win. Conditions use the station's
own knowledge only (see manual ref-doctrine for every condition).
```

### ◆ AUTHORITY

```text
Officers never exceed your authorizations: no firing under weapons HOLD,
no reactor over 100% without override, no emissions under EMCON. When an
officer wants to and can't, they say so once and it stays in their report.
```

### ◆ YOUR ORDERS COME FIRST

```text
A direct order sets aside whatever the officer was doing. Settings you
order directly (reactor, radiators, throttle, course, charge, pd, radar,
fire-control radar, jamming, eccm, emcon, priority) are HELD: officers
leave them alone until you set that station's posture again.
Actions (fire, repair, scan, handoff, decoy...) are never held.
```

### ◆ POSTURES ARE BLIND

```text
Each posture optimizes one thing and ignores the rest. Cold-running
Engineering starves the capacitors; defensive EW's jammer gives away a
ship that is trying to hide. Reports flag these conflicts.
```

### ◆ THE POSTURES

### ◆ HELM

```text
Helm HOLD: Hold station near the beacon; open the range if the contact will pass close (default)
  1. if contact tracked and closest approach < 30 km and ticks to closest approach < 15 and stern off the contact > 20° → point away
  2. if contact tracked and closest approach < 30 km and ticks to closest approach < 15 and stern off the contact ≤ 20° and throttle < 50% → throttle 50
  3. if distance to beacon > 350 km and closing on the beacon < 100 m/s and bow off the beacon > 20° → point beacon
  4. if distance to beacon > 350 km and closing on the beacon < 100 m/s and bow off the beacon ≤ 20° and throttle < 40% → throttle 40
  5. if throttle > 0% and closing on the beacon ≥ 150 m/s → throttle 0
  6. if throttle > 0% and closest approach ≥ 30 km and distance to beacon ≤ 350 km → throttle 0
Helm EVASIVE: Hold station, and jink whenever threatened
  1. if under threat and not evasive → evasive on
  2. if no threat and evasive → evasive off
  3. if distance to beacon > 350 km and closing on the beacon < 100 m/s and bow off the beacon > 20° → point beacon
  4. if distance to beacon > 350 km and closing on the beacon < 100 m/s and bow off the beacon ≤ 20° and throttle < 40% → throttle 40
  5. if throttle > 0% and distance to beacon ≤ 350 km → throttle 0
Helm ECONOMY: Minimal burns, preserve Δv
  1. if throttle > 0% → throttle 0
  2. if evasive → evasive off
```

### ◆ TACTICAL

```text
Tactical READY: Keep the capacitors charged; point defense when missiles are inbound (default)
  1. if missiles inbound > 0 and point defense safe → pd on
  2. if capacitors not charging and slugs ready < 4 → charge on
Tactical DEFENSIVE: Point defense always armed, capacitors charged
  1. if point defense safe → pd on
  2. if capacitors not charging and slugs ready < 4 → charge on
Tactical COLD: Weapons cold: no charging (saves power and heat); PD only for missiles
  1. if missiles inbound > 0 and point defense safe → pd on
  2. if capacitors charging → charge off
```

### ◆ ENGINEERING

```text
Engineering BALANCED: Keep coolant under 1,100 K, meet demand where possible (default)
  1. if reactor scrammed and coolant < 1100 K → restart
  2. if coolant > 1050 K and radiators stowed → radiators deploy
  3. if ticks to heat damage ≤ 3 and coolant flushes left > 0 and coolant > 1150 K → flush
  4. if ticks to heat damage ≤ 10 and radiators deployed and reactor setting > 30% → reactor 30
  5. if power deficit > 0 MW and coolant < 950 K and reactor set below demand → reactor <enough for demand +10%>
  6. if a subsystem damaged → repair <most damaged system>
Engineering MAX-POWER: Run hot: full reactor, radiators out, accept heat risk
  1. if reactor scrammed and coolant < 1100 K → restart
  2. if radiators stowed → radiators deploy
  3. if override authorized and reactor setting < 120% → reactor 120
  4. if reactor setting < 100% → reactor 100
  5. if coolant > 1350 K and coolant flushes left > 0 → flush
  6. if a subsystem damaged → repair <most damaged system>
Engineering COLD-RUNNING: Signature first: radiators stowed, minimum reactor
  1. if reactor scrammed and coolant < 1100 K → restart
  2. if radiators stowed and coolant ≥ 1250 K → radiators deploy
  3. if radiators deployed and coolant < 1150 K → radiators stow
  4. if reactor setting > 25% → reactor 25
  5. if a subsystem damaged → repair <most damaged system>
Engineering DAMAGE-CONTROL: Repairs first, conservative power
  1. if reactor scrammed and coolant < 1100 K → restart
  2. if a subsystem damaged → repair <most damaged system>
  3. if reactor setting > 60% → reactor 60
  4. if coolant > 950 K and radiators stowed → radiators deploy
```

### ◆ SENSORS

```text
Sensors PASSIVE: Listen only; radar off unless ordered (default)
  1. if active radar on → active off
Sensors FULL-PICTURE: Continuous active radar
  1. if radar passive → active on
```

### ◆ ELECTRONIC WARFARE

```text
Electronic Warfare STANDARD: ECCM when jammed, a decoy against inbound missiles (default)
  1. if enemy jamming heard and ECCM off → eccm on
  2. if no enemy jamming and ECCM on → eccm off
  3. if EMCON → emcon off
  4. if missiles inbound > 0 and decoys left > 0 and our decoys out < 1 → decoy
Electronic Warfare STEALTH: EMCON, no jamming
  1. if no EMCON → emcon on
  2. if enemy jamming heard and ECCM off → eccm on
  3. if no enemy jamming and ECCM on → eccm off
Electronic Warfare DEFENSIVE: Jam whenever targeted, decoys early
  1. if enemy jamming heard and ECCM off → eccm on
  2. if no enemy jamming and ECCM on → eccm off
  3. if EMCON → emcon off
  4. if enemy radar or lock on us and not jamming → jam on
  5. if not targeted and we are jamming → jam off
  6. if missiles inbound > 0 and decoys left > 0 and our decoys out < 2 → decoy

SHIP-WIDE POSTURES (posture ship <name>, 2 ticks)
  routine     Every station on its default posture
              helm hold, tac ready, eng balanced, sens passive, ew standard
  run-silent  Go dark and stay dark
              helm economy, tac cold, eng cold-running, sens passive, ew stealth
  defense     Survive: jink, defend, jam
              helm evasive, tac defensive, eng balanced, sens passive, ew defensive
  battle      Power and picture for a fight: hot plant, radar on, PD armed
              helm hold, tac defensive, eng max-power, sens full-picture, ew standard
```

### ◆ EXAMPLES

```text
  doctrine                        who is on which posture
  doctrine eng                    Engineering's current rules, in words
  doctrine tac cold                a posture's rules before you pick it
  posture eng cold-running        1 tick
  posture ship run-silent         2 ticks, every officer at once
  @eng reactor 90                 held: balanced won't change it back...
  posture eng balanced            ...until you re-issue the posture
```

---

← [Reading reports](Reading-reports) · [Contents](Home#-the-manual) · [Station: Helm](Station---Helm) →
