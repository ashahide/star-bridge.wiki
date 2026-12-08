> **Chapter 8 of 32** · in game: `manual objectives`

## The captain's main tool

Officers only react on their own. To make the ship DO something, give a group of stations an objective, written as a pipeline:

```text
station | station | ... objective
```

The stations drop their postures and work the objective together until you end it. A running objective is a JOB; each has a number.

| Command | What it does |
|---|---|
| `jobs` | what is running, who is doing what |
| `break 2` | end job 2 (break attack, break all) |

Tasking takes 1 tick of your time, 2 for three or more stations.

## One job per station

A station can work one job. Putting it in a new job takes it out of the old one; a job left without a station that can carry it ends.

## Links

Stations piped together share data and cue each other. These are real effects, not flavor:

| Command | What it does |
|---|---|
| `sens → tac` | Sensors' track feeds fire control every tick, so Tactical never shoots from a stale copy and no hand-offs are needed |
| `sens + ew` | (find) **ew'**s emitter bearings fused into Sensors' picture: passive sensitivity ×2, contacts found further out |
| `helm + tac` | (attack) Helm cuts the drive and stops jinking when Tactical has a shot. A ship accelerating at a shoots with dispersion × (1 + a/0.5 m/s²): full burn ×4.7, jinking ×2. |
| `ew → helm` | (evade) Helm jinks on **ew'**s warnings only; without EW in the pipe it jinks all the time, burning fuel and heat |

The pipeline reads left to right as data flowing from station to station.

## What you see

```text
Job 2: sens | tac | helm attack. Sensors feeds fire control. Helm
steadies for Tactical's shots.
```

Officers' job actions are routine log lines (chatter on to see them); jobs and show crew always show them. If you man a station that is in a job, you get the job's cues and your crewmates' messages instead:

```text
JOB 2 ATTACK → you: fire 2 → steady platform, Pk ≥ 40%.
HELM → you: steady, take the shot.
```

## The objectives

**find**: Find and identify the contact

|  |  |
|---|---|
| **stations: tac, sens, ew (needs sens or ew)** |  |
| **link sens + ew** | **ew'**s emitter bearings fused in: passive sensitivity ×2 |
| **link sens → tac** | Sensors' track feeds fire control every tick |
| **Tactical:** | → `1. if missiles inbound > 0 and point defense safe → pd on 2. if capacitors not charging and slugs ready < 4 → charge on` |
| **Sensors:** | → `1. if contact recently lost and ticks since our last scan ≥ 3 → scan 2. if contact tracked and contact not analyzed and track error < 10 km → analyze 3. if active radar on → active off` |
| **Electronic Warfare:** | → `1. if enemy jamming heard and ECCM off → eccm on 2. if no enemy jamming and ECCM on → eccm off 3. if missiles inbound > 0 and decoys left > 0 and our decoys out < 1 → decoy 4. if we are jamming → jam off 5. if contact tracked and ticks since signal analysis ≥ 15 → analyze` |

**attack**: Close to firing range and kill the contact (needs @tac roe free)

|  |  |
|---|---|
| **stations: helm, tac, eng, sens, ew (needs tac)** |  |
| **link sens → tac** | Sensors' track feeds fire control every tick (no hand-offs) |
| **link helm + tac** | Helm holds steady when Tactical has a shot; a burning or |
| **link** | jinking ship shoots about 5× wider |
| **link eng → tac** | guns first on the power bus |
| **Helm:** | → `1. if distance to beacon > 450 km and bow off the beacon > 20° → point beacon 2. if distance to beacon > 450 km and bow off the beacon ≤ 20° and closing on the beacon < 50 m/s and throttle < 60% → throttle 60 3. if Tactical in the job and Tactical has a shot if we hold steady and evasive → evasive off 4. if Tactical in the job and Tactical has a shot if we hold steady and throttle > 0% → throttle 0 5. if under threat and no shot yet and not evasive → evasive on 6. if contact tracked and contact range > 150 km and closing speed < 300 m/s and bow off the contact > 15° → point at 7. if contact tracked and contact range > 150 km and closing speed < 300 m/s and bow off the contact ≤ 15° and throttle < 100% → throttle 100 8. if throttle > 0% and contact range > 150 km and closing speed ≥ 300 m/s → throttle 0 9. if contact tracked and contact range ≤ 150 km and closing speed > 150 m/s and stern off the contact > 15° → point away 10. if contact tracked and contact range ≤ 150 km and closing speed > 150 m/s and stern off the contact ≤ 15° and throttle < 100% → throttle 100 11. if throttle > 0% and contact range ≤ 150 km and closing speed ≤ 50 m/s → throttle 0` |
| **Tactical:** | → `1. if missiles inbound > 0 and point defense safe → pd on 2. if capacitors not charging and slugs ready < 4 → charge on 3. if fire-control track and FC radar off and estimated Pk < 40% and fire-control track error < 20 km → lock 4. if fire-control track and missiles in magazine > 0 and our missiles in flight = 0 and fire-control range < 250 km → launch 2 5. if Helm in the job and fire-control track and ship steady (no burn, no jinks) and estimated Pk ≥ 40% and slugs ready ≥ 2 → fire 2 6. if no Helm in the job and fire-control track and estimated Pk ≥ 40% and slugs ready ≥ 2 → fire 2` |
| **Engineering:** | → `1. if reactor scrammed and coolant < 1100 K → restart 2. if coolant > 1050 K and radiators stowed → radiators deploy 3. if ticks to heat damage ≤ 3 and coolant flushes left > 0 and coolant > 1150 K → flush 4. if weapons not first on the bus → priority weapons 5. if reactor setting < 70% and coolant < 950 K → reactor 70 6. if power deficit > 0 MW and coolant < 950 K and reactor set below demand → reactor <enough for demand +10%> 7. if a subsystem damaged → repair <most damaged system>` |
| **Sensors:** | → `1. if contact recently lost and ticks since our last scan ≥ 3 → scan 2. if no Tactical in the job and fire control needs a fresh track → handoff` |
| **Electronic Warfare:** | → `1. if enemy jamming heard and ECCM off → eccm on 2. if no enemy jamming and ECCM on → eccm off 3. if missiles inbound > 0 and decoys left > 0 and our decoys out < 1 → decoy 4. if EMCON → emcon off 5. if contact tracked and contact range < 300 km and not jamming → jam on` |

**evade**: Survive the contact's fire

|  |  |
|---|---|
| **stations: helm, tac, ew (needs helm)** |  |
| **link ew → helm** | Helm jinks only on **ew'**s warnings (saves fuel and heat); |
| **link** | without EW it jinks all the time |
| **Helm:** | → `1. if distance to beacon > 450 km and bow off the beacon > 20° → point beacon 2. if distance to beacon > 450 km and bow off the beacon ≤ 20° and closing on the beacon < 50 m/s and throttle < 60% → throttle 60 3. if EW in the job and under threat and not evasive → evasive on 4. if EW in the job and no threat and evasive → evasive off 5. if no EW in the job and not evasive → evasive on 6. if contact tracked and contact range < 60 km and stern off the contact > 15° → point away 7. if contact tracked and contact range < 60 km and stern off the contact ≤ 15° and throttle < 100% → throttle 100 8. if throttle > 0% and contact range ≥ 80 km → throttle 0` |
| **Tactical:** | → `1. if point defense safe → pd on 2. if capacitors not charging and slugs ready < 4 → charge on` |
| **Electronic Warfare:** | → `1. if enemy jamming heard and ECCM off → eccm on 2. if no enemy jamming and ECCM on → eccm off 3. if EMCON → emcon off 4. if enemy radar or lock on us and not jamming → jam on 5. if missiles inbound > 0 and decoys left > 0 and our decoys out < 2 → decoy` |

**hide**: Go dark: no burns, no emissions, minimum heat

|  |  |
|---|---|
| **stations: helm, tac, eng, sens, ew (needs helm or tac or eng or sens or ew)** |  |
| **link eng + ew** | one order takes the whole ship dark |
| **Helm:** | → `1. if evasive → evasive off 2. if throttle > 0% → throttle 0` |
| **Tactical:** | → `1. if missiles inbound > 0 and point defense safe → pd on 2. if capacitors charging → charge off` |
| **Engineering:** | → `1. if reactor scrammed and coolant < 1100 K → restart 2. if radiators stowed and coolant ≥ 1250 K → radiators deploy 3. if radiators deployed and coolant < 1150 K → radiators stow 4. if reactor setting > 25% → reactor 25 5. if a subsystem damaged → repair <most damaged system>` |
| **Sensors:** | → `1. if active radar on → active off` |
| **Electronic Warfare:** | → `1. if no EMCON → emcon on 2. if missiles inbound > 0 and decoys left > 0 and our decoys out < 1 → decoy` |

## Examples

| Command | What it does |
|---|---|
| `sens \| ew find` | 1 tick, then Sensors and EW hunt |
| `@tac roe free; sens \| tac \| helm attack` |  |
| `sens \| tac \| helm attack ?` | preview: cost and checks |
| `ew \| helm evade` | Helm leaves the attack for evasion |
| `eng \| ew \| helm \| sens \| tac hide` |  |
| `jobs` | who is doing what |
| `break attack` | everyone on it back to their postures |
| `help attack` | the rules each station follows |

---

← [Standing links](Standing-links) · [Contents](Home#-the-manual) · [Reading reports](Reading-reports) →
