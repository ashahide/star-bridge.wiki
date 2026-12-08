> **Chapter 5 of 31** · in game: `manual captain`

### ◆ THE CAPTAIN NEVER SEES A CONSOLE

```text
Officers see far more of their own domain than you do. You get their
REPORTS: a status, a headline, a few figures and a recommendation. Each
report is a snapshot stamped with the tick it was made; stations report
every 3 ticks on their own.
```

### ◆ EVERYTHING COSTS YOUR TIME

```text
  @station order    relay an order: 1 tick of yours, then the station's
  report            fresh reports from everyone              1 tick
  ask st topic      one specific answer                       1 tick
  briefing st       a station's full detail and advice        2 ticks
  crosscheck a b    do two stations agree?                    2 ticks
  alert, roe, authorize                                       1 tick
  a | b objective   task stations with an objective (jobs)   1-2 ticks
  break <job>       end a job                                 1 tick
  posture st name   change how one officer reacts            1 tick
  posture ship name change how every officer reacts          2 ticks
Your own orders queue like anyone's, up to 3 behind the current one.
```

### ◆ AUTHORITY ONLY YOU HAVE

```text
  roe hold|free         weapons may not / may fire and launch (@tac roe)
  authorize on          Engineering may run the reactor up to 120% and
                        the SCRAM interlock is disabled (dangerous)
  alert green|yellow|red
```

### ◆ RECOMMENDATIONS CONFLICT

```text
Each officer optimizes their own domain. Engineering wants radiators out;
EW wants them stowed so we stay dark; Tactical wants power for the guns.
Weighing those is your job.
```

### ◆ EXAMPLES

```text
  sens | tac | helm attack          an objective: 2 ticks, then they work
  @sens active on; @sens scan       two relays: 2 ticks of your time
  ask eng ticks-to-critical radiators=stow reactor=30
     ENG: At 30% reactor, radiators stowed we reach 1300 K in about ...
  crosscheck sens tac
     SENS/TAC: positions differ by 3.1 km (Sensors ±0.4 km, Tactical
     ±2.0 km, age 40 s): consistent.
  briefing tac                      everything Tactical knows, 2 ticks
  alias dark = @eng radiators stow; @ew emcon on; @sens active off
  dark                              one word, three relays
```

---

← [Missions and the enemy](Missions-and-the-enemy) · [Contents](Home#-the-manual) · [The XO and the forecast](The-XO-and-the-forecast) →
