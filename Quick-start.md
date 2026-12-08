> **Chapter 1 of 31** · in game: `manual quickstart`

```text
You are on the bridge of a frigate. Time stands still until you move it.
Typing, reading, previewing and asking for help never cost time.
```

### ◆ THE FIVE COMMANDS TO LEARN FIRST

```text
  help                 what your role can do
  help task            objectives: the captain's main tool
  execute  (or  x )    let time run until something needs you
  status               the report board (captain) or your console
  manual <chapter>     this manual, e.g.  manual objectives

Press Tab at any point for a menu of what can come next.
```

### ◆ YOUR XO HELPS

```text
At each turn of the fight the XO stops time and offers numbered options:
type an option's number to take it, or give your own orders. The FORECAST panel
always shows what happens at the end of the next tick, and who is behind
each action: YOU, a JOB you gave, or AUTO (an officer reacting).
See  manual xo .
```

### ◆ AS CAPTAIN YOU SET OBJECTIVES, NOT KNOBS

```text
On their own, your officers only REACT: they keep the plant cool, arm
point defense when missiles come, drop decoys, hold near the beacon.
Finding, attacking and evading are OBJECTIVES you give to a group of
stations, written as a pipeline:
  sens | ew find              find and identify the contact
  sens | tac | helm attack    close and kill it
  ew | helm evade             survive its fire
  eng | ew | helm hide        go dark
Stations in a pipeline LINK: they share data and act on each other's
cues. Sensors piped to Tactical feeds it a fresh track every tick; Helm
piped to Tactical holds the ship steady when Tactical has a shot.
  jobs                 what is running        break 2 / break all   stop
```

### ◆ YOUR OTHER LEVERS

```text
  @tac roe free          weapons free: Tactical may fire (attack needs it)
  @eng reactor 80        a single order to a single station (1 tick)
  ask tac pk             a question (answered next tick)
  posture ship defense   how officers react when not on a job
```

### ◆ PREVIEW BEFORE YOU COMMIT

```text
Append ? to see the cost and whether it would be refused:
  CAPT ⟫ sens | tac | helm attack ?
```

### ◆ KEEP AN EYE ON THINGS

```text
  pane 1 show map      a live map beside the log, updated every tick
  pane 2 jobs          who is on which job, doing what

Esc opens the menu. If you are new, read the next chapter:
manual walkthrough.
```

### ◆ EXAMPLES

```text
  sens | ew find; x      task Sensors and EW, then let time run
  x -n 3                 run exactly 3 ticks
  help attack            what each station does on an attack job
  @eng radiators stow ?  what would stowing the radiators cost?
  log --level=warning    only the important log lines
```

---

[Contents](Home#-the-manual) · [Walkthrough: your first Picket Duty](Walkthrough---your-first-Picket-Duty) →
