> **Chapter 14 of 31** · in game: `manual sens`

```text
Sensors builds and keeps the picture. Passive sensors listen for heat and
radio emissions: free and silent, but noisy fixes. Active radar gives
sharp fixes out to about 240 km but tells everyone where we are.

Each contact is a tracked estimate with an uncertainty (±). Without fresh
measurements the uncertainty grows; past ±150 km the track is dropped.
Sensors hands tracks to Tactical (handoff) and analyzes contacts
(analyze, 3 ticks, needs a track better than ±10 km): class, coolant
temperature, radiators, thrust and visible damage.
```

### ◆ REFERENCE

```text
Sensors (SENS) orders. Captain relays them with @sens <order>; the station types them directly:
  scan                        1t     Single active radar pulse (good return; reveals us for a tick)
  active <on|off>             1t     Continuous active radar: great track, we are a lighthouse
  handoff                     1t     Hand a copy of the contact track to fire control
  analyze                     3t     Deep analysis of the contact: class, heat, damage
Questions (captain: ask sens <topic> [key=value], 1 tick):
  track-confidence                   How good is our track?
  contact-class                      What is the contact?
Console panels (the station's 'show <panel>'; the captain never sees them):
  contacts                           Tracked contacts
  track                              Primary track detail
  map                                Plot of every contact and inbound missile
Postures (captain: posture sens <name>; 'doctrine sens' for the rules):
  passive *                          Listen only; radar off unless ordered
  full-picture                       Continuous active radar
```

### ◆ EXAMPLES

```text
  scan                      one radar pulse: a sharp fix, 1 tick loud
  active on                 continuous radar
  handoff                   give Tactical the current track
  analyze                   identify the contact (3 ticks)
  show contacts             every contact with bearing, range, error
  show track                the primary track with its plot
  As captain:  ask sens track-confidence     @sens active off
```

---

← [Station: Engineering](Station---Engineering) · [Contents](Home#-the-manual) · [Station: Electronic Warfare](Station---Electronic-Warfare) →
