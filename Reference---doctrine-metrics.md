> **Chapter 31 of 32** · in game: `manual ref-doctrine`

Doctrine rules test these conditions against the station's own knowledge. In a rule: name means true, !name false, name<N name>N name>=N ... compare a number. All conditions on a rule must hold.

```text
{If: "inbound>0 !pd", Do: "pd on", Why: "missiles inbound"}
```

reads: if any missile is inbound and PD is not armed, arm PD.

|  |  |
|---|---|
| **active** | active radar on / not: radar passive |
| **aim-at** | bow off the contact (°) |
| **aim-away** | stern off the contact (°) |
| **aim-beacon** | bow off the beacon (°) |
| **analyzed** | contact analyzed / not: contact not analyzed |
| **beacon-closing** | closing on the beacon (m/s) |
| **beacon-km** | distance to beacon (km) |
| **charging** | capacitors charging / not: capacitors not charging |
| **closing** | closing speed (m/s) |
| **contact** | contact tracked / not: no contact |
| **coolant** | coolant (K) |
| **cpa-km** | closest approach (km) |
| **cpa-ticks** | ticks to closest approach |
| **damaged** | a subsystem damaged / not: no damage |
| **decoys** | decoys left |
| **decoys-out** | our decoys out |
| **deficit** | power deficit (MW) |
| **eccm** | ECCM on / not: ECCM off |
| **emcon** | EMCON / not: no EMCON |
| **evasive** | evasive / not: not evasive |
| **fc-lock** | FC radar locked / not: FC radar off |
| **fc-range** | fire-control range (km) |
| **fc-sigma** | fire-control track error (km) |
| **fc-track** | fire-control track / not: no fire-control track |
| **flushes** | coolant flushes left |
| **fuel** | fuel (%) |
| **handoff-due** | fire control needs a fresh track / not: fire control track is fresh |
| **heat-ticks** | ticks to heat damage |
| **inbound** | missiles inbound |
| **inbound-km** | nearest inbound missile (km) |
| **jammed** | enemy jamming heard / not: no enemy jamming |
| **jamming** | we are jamming / not: not jamming |
| **locked-on** | enemy FC lock on us / not: no enemy FC lock |
| **lost** | contact recently lost / not: contact not lost |
| **magazine** | missiles in magazine |
| **missiles-out** | our missiles in flight |
| **override** | override authorized / not: no override |
| **pd** | point defense armed / not: point defense safe |
| **pk** | estimated Pk (%) |
| **radiators** | radiators deployed / not: radiators stowed |
| **range** | contact range (km) |
| **reactor** | reactor setting (%) |
| **reactor-short** | reactor set below demand / not: reactor setting covers demand |
| **scrammed** | reactor scrammed / not: reactor running |
| **sigma** | track error (km) |
| **signal-age** | ticks since signal analysis |
| **since-scan** | ticks since our last scan |
| **slugs** | slugs ready |
| **steady** | ship steady (no burn, no jinks) / not: ship accelerating |
| **tac-ready** | Tactical has a shot if we hold steady / not: no shot yet |
| **tac-wants** | Tactical means to fire (fire order pending, or a player at Tactical) / not: Tactical not firing |
| **targeted** | enemy radar or lock on us / not: not targeted |
| **threat** | under threat / not: no threat |
| **throttle** | throttle (%) |
| **weapons-first** | weapons first on the bus / not: weapons not first on the bus |
| **weapons-free** | weapons free / not: weapons hold |
| **with-ew** | EW in the job / not: no EW in the job |
| **with-helm** | Helm in the job / not: no Helm in the job |
| **with-tac** | Tactical in the job / not: no Tactical in the job |

---

← [Reference: constants and formulas](Reference---constants-and-formulas) · [Contents](Home#-the-manual) · [Glossary](Glossary) →
