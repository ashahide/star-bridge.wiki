> **Chapter 7 of 32** · in game: `manual links`

## Jobs link for a while; standing links link for good

A pipeline (sens | tac | helm attack) links its stations only while the job runs. A standing link lasts until you remove it, job or no job.

| Command | What it does |
|---|---|
| `link sens > tac` | wire it (1 tick of your time) |
| `unlink sens > tac` | remove it; unlink all removes every link |
| `links` | what is wired |

## The five links

| Command | Time | What it does |
|---|---|---|
| `sens > tac` | **data** | fire control gets Sensors' track every tick |
| `ew > sens` | **data** | **ew'**s emitter bearings fused: passive sensitivity ×2 |
| `ew > helm` | **cue** | Helm jinks when EW warns of a threat, stops when clear |
| `tac > helm` | **cue** | Helm holds steady when Tactical is about to fire |
| `eng > tac` | **cue** | Engineering puts weapons first, covers their power |

A **data** link changes what a station knows. A **cue** link gives the officer a rule that comes ahead of their posture (a job's own rules still win).

## One in, one out

Each station feeds at most one other and listens to at most one. EW can help Sensors find the enemy OR tell Helm when to dodge; Helm can dodge for EW OR hold steady for Tactical. Wiring a clashing link replaces the old one:

```text
CAPT: Link ew>helm: Helm jinks when EW warns ... Replaces ew>sens.
```

## What you see

The forecast tags a link's actions **link**, and its XO line lists them:

|  |  |
|---|---|
| **XO** | No jobs; links ew>helm. Nobody will attack: ... |
| **LINK** | HELM will evasive on: EW warns of a threat |

If you man a linked station, the feeding officer tells you:

```text
EW → you: threat, jink (evasive on).
```

## Links support; they do not act

Nobody fires because of a link. Links pay off when someone shoots: an attack job, your own `@tac fire 2`, or a player at Tactical.

## Examples

| Command | What it does |
|---|---|
| `link ew > sens` | hear them sooner while you search |
| `link sens > tac` | fire control never stale when you order fire |
| `link tac > helm` | then `@tac fire 2`: Helm steadies first |
| `link ew > helm` | a defensive crew without an evade job |
| `help link` | all links and their rules |

---

← [The XO and the forecast](The-XO-and-the-forecast) · [Contents](Home#-the-manual) · [Objectives, pipelines and links](Objectives-pipelines-and-links) →
