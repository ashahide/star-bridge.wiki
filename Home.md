![Star Bridge](https://github.com/ashahide/star-bridge/raw/main/docs/assets/banner.svg)

Welcome aboard. This wiki is the game's own **menu**, **New game** screen and **manual**, copied directly from the game, so it always says exactly what the game says. In the game, the same pages are one keypress away: `manual` at the prompt, or **Manual** from the menu.

> [!TIP]
> New here? Read [Quick start](Quick-start), then play the [Walkthrough](Walkthrough---your-first-Picket-Duty) alongside the game.

## ◆ The menu

What you see when you run `starbridge`:

```text
          ███████╗████████╗ █████╗ ██████╗     ██████╗ ██████╗ ██╗██████╗  ██████╗ ███████╗
          ██╔════╝╚══██╔══╝██╔══██╗██╔══██╗    ██╔══██╗██╔══██╗██║██╔══██╗██╔════╝ ██╔════╝
          ███████╗   ██║   ███████║██████╔╝    ██████╔╝██████╔╝██║██║  ██║██║  ███╗█████╗
          ╚════██║   ██║   ██╔══██║██╔══██╗    ██╔══██╗██╔══██╗██║██║  ██║██║   ██║██╔══╝
          ███████║   ██║   ██║  ██║██║  ██║    ██████╔╝██║  ██║██║██████╔╝╚██████╔╝███████╗
          ╚══════╝   ╚═╝   ╚═╝  ╚═╝╚═╝  ╚═╝    ╚═════╝ ╚═╝  ╚═╝╚═╝╚═════╝  ╚═════╝ ╚══════╝

                     A starship bridge in your terminal. Every order costs time.

                                     ╭────────────────────────╮
                                     │                        │
                                     │     ▶ New game         │
                                     │       Manual           │
                                     │       Quit             │
                                     │                        │
                                     ╰────────────────────────╯

                            ↑↓ select · ⏎ choose · Esc back · Ctrl+C quit
```

| Item | What it does |
|---|---|
| **Resume** | Back to the bridge (only during a game) |
| **New game** | Pick a scenario, a role and a seed, then take the bridge |
| **Manual** | The ship's manual: every chapter below |
| **Quit** | Leave the game |

Keys: `↑↓` select · `⏎` choose · first letter jumps (`n`, `m`, `q`) · `Esc` back · `Ctrl+C` quit. During a game, `Esc` or `menu` opens it.

## ◆ New game

```text
                                     ◢◤ S T A R   B R I D G E ◥◣

  ╭─◆ NEW GAME ──────────────────────────────────────────────────────────────────────────────────╮
  │   Scenario   ◀ PICKET DUTY ▶                                                                 │
  │             Hold the beacon near the moon Kessel against an unknown contact.                 │
  │                                                                                              │
  │   Role       ◀ Captain ▶                                                                     │
  │             Command through your officers. Reports and questions only; you never see a       │
  │             console.                                                                         │
  │                                                                                              │
  │   Seed       random                                                                          │
  │             Same seed, same encounter. Leave empty for random.                               │
  │                                                                                              │
  │    [ Take the bridge ]                                                                       │
  ╰──────────────────────────────────────────────────────────────────────────────────────────────╯

                     ↑↓ field · ←→ change · digits for seed · ⏎ start · Esc back
```

### Scenarios

#### PICKET DUTY · `--scenario picket`

Hold the beacon near the moon Kessel against an unknown contact. Time limit: 90 ticks.

> We are on picket at Beacon 7, in orbit 1,500 km above the moon Kessel. An unknown contact is coasting dark toward the beacon. Command believes it is a raider. Stay within 500 km of the beacon until relief arrives, or neutralize the contact. Kessel blocks sensors and fire: use it, but don't hit it.
>
> **Win:** contact destroyed, contact withdraws beyond 500 km, or relief arrives.<br>
> **Lose:** ship destroyed, or more than 5 ticks outside the patrol zone.<br>

#### SANDBOX · `--scenario sandbox`

Training: a contact coasts past. It does not fight back. Time limit: 90 ticks.

> Training run. An unidentified ship is coasting past our patrol area. Find it, identify it, and practice the drill. It will not fight back.

### Roles

| Role | `--role` | |
|---|---|---|
| **Captain** | `capt` | Command through your officers. Reports and questions only; you never see a console. |
| **Helm** | `helm` | Fly the ship: heading, throttle, evasive jinks, orbits. Δv is life. |
| **Tactical** | `tac` | Turn tracks into firing solutions: railgun, missiles, point defense. |
| **Engineering** | `eng` | Reactor, power and heat. Keep the ship cool enough to live. |
| **Sensors** | `sens` | Find the enemy and keep the track: passive listening or loud radar. |
| **Electronic Warfare** | `ew` | Who sees whom: jamming, EMCON, decoys and signal analysis. |

**Seed:** same seed, same encounter. Leave it empty for a random one, or pass `--seed 4417`.

## ◆ The manual

| # | Chapter | In game |
|---|---|---|
| 1 | [Quick start](Quick-start) | `manual quickstart` |
| 2 | [Walkthrough: your first Picket Duty](Walkthrough---your-first-Picket-Duty) | `manual walkthrough` |
| 3 | [Time, ticks and orders](Time-ticks-and-orders) | `manual time` |
| 4 | [Missions and the enemy](Missions-and-the-enemy) | `manual missions` |
| 5 | [Commanding the ship](Commanding-the-ship) | `manual captain` |
| 6 | [The XO and the forecast](The-XO-and-the-forecast) | `manual xo` |
| 7 | [Standing links](Standing-links) | `manual links` |
| 8 | [Objectives, pipelines and links](Objectives-pipelines-and-links) | `manual objectives` |
| 9 | [Reading reports](Reading-reports) | `manual reports` |
| 10 | [Crew doctrine and postures](Crew-doctrine-and-postures) | `manual doctrine` |
| 11 | [Station: Helm](Station---Helm) | `manual helm` |
| 12 | [Station: Tactical](Station---Tactical) | `manual tac` |
| 13 | [Station: Engineering](Station---Engineering) | `manual eng` |
| 14 | [Station: Sensors](Station---Sensors) | `manual sens` |
| 15 | [Station: Electronic Warfare](Station---Electronic-Warfare) | `manual ew` |
| 16 | [Heat and running dark](Heat-and-running-dark) | `manual heat` |
| 17 | [Power and the bus](Power-and-the-bus) | `manual power` |
| 18 | [Motion, fuel and turning](Motion-fuel-and-turning) | `manual motion` |
| 19 | [Signatures and detection](Signatures-and-detection) | `manual detection` |
| 20 | [Tracks and uncertainty](Tracks-and-uncertainty) | `manual tracks` |
| 21 | [Railguns](Railguns) | `manual weapons` |
| 22 | [Missiles, point defense and decoys](Missiles-point-defense-and-decoys) | `manual missiles` |
| 23 | [Jamming, EMCON and signal analysis](Jamming-EMCON-and-signal-analysis) | `manual jamming` |
| 24 | [Damage and repair](Damage-and-repair) | `manual damage` |
| 25 | [Gravity and orbits](Gravity-and-orbits) | `manual orbits` |
| 26 | [Using the console](Using-the-console) | `manual console` |
| 27 | [Panes](Panes) | `manual panes` |
| 28 | [Reference: fleets](Reference---fleets) | `manual fleets` |
| 29 | [Reference: ship specification](Reference---ship-specification) | `manual ref-ship` |
| 30 | [Reference: constants and formulas](Reference---constants-and-formulas) | `manual ref-physics` |
| 31 | [Reference: doctrine metrics](Reference---doctrine-metrics) | `manual ref-doctrine` |
| 32 | [Glossary](Glossary) | `manual glossary` |

