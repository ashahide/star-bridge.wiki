> **Chapter 6 of 32** · in game: `manual xo`

## Two questions, always answered

"What will happen if I do nothing?" and "what should I decide now?"

## The forecast

Beside (wide consoles) or under (tall consoles) the report board; on small consoles Ctrl+F swaps it in. Also `forecast` (fc) and `pane 2 fc`. It shows the **end of the next tick**, built only from what the ship knows: our orders and officers' plans, Sensors' tracks, what EW hears. It never knows what the enemy will actually do; it projects its track.

|  |  |  |
|---|---|---|
| **XO** | Running: attack (job 2). Tactical fires at Pk ≥ 40%; ... |  |
| **MSL** | 2 missile(s) inbound, nearest 120 km, impact in ~1 tick (PD armed) |  |
| **C1** | ~231 km next tick (closing 796 m/s; ±143 m) |  |
| **C1** | inside | 150 km (railgun range) in ~4 ticks |
| **YOU** | TAC | idle; job 2 wants fire 2 → steady platform, Pk ≥ 40% |
| **JOB 2** | HELM | will point at: closing to firing range |
| **AUTO** | ENG | will radiators deploy: coolant high |
| **SHIP** | coolant 1041 → 1060 K; heat damage in ~9 ticks |  |

The **tag** says who is behind each action:

|  |  |
|---|---|
| **YOU** | a direct order (yours, or one the captain relayed) |
| **JOB n** | an objective you gave (manual objectives) |
| **LINK** | a standing link's cue (manual links) |
| **AUTO** | an officer reacting on their posture (manual doctrine) |

The first line (XO) is the plain answer to "if I do nothing".

## Phases

The XO reads the fight from our sensors:

|  |  |
|---|---|
| **SEARCH** | no contact held |
| **CONTACT** | a contact, still far off |
| **CLOSING** | inside ~320 km, or about to reach missile range |
| **ENGAGED** | missiles inbound, its fire control on us, or under 150 km |
| **DAMAGED** | hull at half or worse |
| **WITHDRAWING** | it is opening the range after a fight |

Moving to a more serious phase is immediate; easing off must hold for 3 ticks.

## Decision points

When the phase changes, execute stops and the XO offers options:

|  |  |  |  |
|---|---|---|---|
| **XO: CLOSING C1 at 318 km, closing 777 m/s; hull 100%. Your call:** |  |  |  |
|  | 1 | Engage | @tac roe free; sens \| tac \| helm attack → missiles inside 250 km (in ~8 ticks); guns at Pk ≥ 40%<br>→ `inside ~65 km with a lock, steady (in ~25 ticks)` |
|  | 2 | Evade | ew \| helm evade |
|  | 3 | Go dark | eng \| ew \| helm hide |

Type the number to run those commands, or type your own: the options are ordinary commands, so they teach you the language. Options already in effect are left out. The expectations come from our own tracks and estimates and can be wrong.

## Examples

| Command | What it does |
|---|---|
| `xo` | the **xo'**s read and options again |
| `2` | take option 2 |
| `fc` | the full forecast in the log |
| `pane 2 xo` | keep the options in view |
| `x` | carry on: the XO line says what that means |

---

← [Commanding the ship](Commanding-the-ship) · [Contents](Home#-the-manual) · [Standing links](Standing-links) →
