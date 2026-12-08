> **Chapter 2 of 31** · in game: `manual walkthrough`

```text
A first game of Picket Duty as captain, step by step. Your seed will differ
in detail; the shape of the fight will not.

1. SET UP YOUR SCREEN (free)
  pane 1 show map
  pane 2 jobs
The map shows you (arrow), the contact (◆) with its uncertainty ring (∘),
the beacon (⊕) and the moon (░). The jobs pane shows what each tasked
station is doing. Panes update every tick.
```

### ◆ 2. FIND THE CONTACT

```text
  sens | ew find
  x
Sensors and EW fuse their data (passive sensitivity doubles). Within a
few ticks Sensors reports "new contact C1" and time stops: new contacts
are warnings. Sensors analyzes it; EW works out how well it sees us.
```

### ◆ 3. DECIDE WHAT YOU ARE WILLING TO DO

```text
Weapons start on HOLD (the header badge). If you mean to fight, free them:
  @tac roe free          (or just  roe free ; Tab under @tac lists it)
Then give the attack. Sensors keeps Tactical's track fresh, Helm closes to
about 150 km, brakes onto the firing line and holds steady for each shot:
  sens | tac | helm attack
Sensors leaves the find job for the attack (a station works one job). EW
stays on find. You can pipe it into the attack instead to jam their fire
control, or put it with Helm on evade (Helm too is one job at a time).

4. ASK BEFORE YOU GAMBLE (1 tick each)
  ask sens contact-class        what is it?
  ask ew detected-by            is it tracking us?
  ask tac pk range=80km         how good would our shot be at 80 km?
```

### ◆ 5. EXPECT MISSILES

```text
Around T+25 the raider usually fires a pair. Officers react on their own:
  SENS: missile launch detected from C1, inbound!
Tactical arms point defense, EW drops a decoy. Each hit costs 30% hull.
```

### ◆ 6. THE GUN FIGHT

```text
The raider brakes to hold about 70 km away and fires when its Pk passes
40%. EW calls its fire-control lock:  EW: fire-control lock on us from C1!
Firing from a burning or jinking ship is about 5× less accurate: that is
what Helm in the pipeline fixes. If the fight turns, switch objectives:
  ew | helm evade               jink on EW's warnings
  break all                     everyone back to their postures
```

### ◆ 7. WIN

```text
Destroy it, drive it more than 500 km from the beacon, or survive until
T+90. Do not stray more than 500 km from the beacon yourself (the attack
job turns back at 450 km). The debrief at the end shows hits and damage.
```

### ◆ WHAT TO TRY NEXT TIME

```text
  eng | ew | helm hide          go dark at the start, let it come to you
  sens | tac | helm | ew | eng attack     everyone on the kill
  task attack tac               Tactical alone: no track, no steady ship
```

---

← [Quick start](Quick-start) · [Contents](Home#-the-manual) · [Time, ticks and orders](Time-ticks-and-orders) →
