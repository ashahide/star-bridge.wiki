> **Chapter 7 of 31** · in game: `manual links`

### ◆ JOBS LINK FOR A WHILE; STANDING LINKS LINK FOR GOOD

```text
A pipeline (sens | tac | helm attack) links its stations only while the
job runs. A standing link lasts until you remove it, job or no job.
  link sens > tac       wire it (1 tick of your time)
  unlink sens > tac     remove it; unlink all removes every link
  links                 what is wired
```

### ◆ THE FIVE LINKS

```text
  sens > tac   DATA  fire control gets Sensors' track every tick
  ew > sens    DATA  EW's emitter bearings fused: passive sensitivity ×2
  ew > helm    CUE   Helm jinks when EW warns of a threat, stops when clear
  tac > helm   CUE   Helm holds steady when Tactical is about to fire
  eng > tac    CUE   Engineering puts weapons first, covers their power
A DATA link changes what a station knows. A CUE link gives the officer
a rule that comes ahead of their posture (a job's own rules still win).
```

### ◆ ONE IN, ONE OUT

```text
Each station feeds at most one other and listens to at most one. EW
can help Sensors find the enemy OR tell Helm when to dodge; Helm can
dodge for EW OR hold steady for Tactical. Wiring a clashing link
replaces the old one:
  CAPT: Link ew>helm: Helm jinks when EW warns ... Replaces ew>sens.
```

### ◆ WHAT YOU SEE

```text
The forecast tags a link's actions LINK, and its XO line lists them:
  XO    No jobs; links ew>helm. Nobody will attack: ...
  LINK  HELM will evasive on: EW warns of a threat
If you man a linked station, the feeding officer tells you:
  EW → you: threat, jink (evasive on).
```

### ◆ LINKS SUPPORT; THEY DO NOT ACT

```text
Nobody fires because of a link. Links pay off when someone shoots: an
attack job, your own  @tac fire 2 , or a player at Tactical.
```

### ◆ EXAMPLES

```text
  link ew > sens        hear them sooner while you search
  link sens > tac       fire control never stale when you order fire
  link tac > helm       then  @tac fire 2 : Helm steadies first
  link ew > helm        a defensive crew without an evade job
  help link             all links and their rules
```

---

← [The XO and the forecast](The-XO-and-the-forecast) · [Contents](Home#-the-manual) · [Objectives, pipelines and links](Objectives-pipelines-and-links) →
