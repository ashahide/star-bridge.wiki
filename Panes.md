> **Chapter 27 of 31** · in game: `manual panes`

### ◆ WHAT A PANE IS

```text
A pane pins one view command next to the log. It re-runs every tick, so
it always shows the present. Up to 4 panes. On consoles 120+ columns wide
they stack beside the log; narrower, they sit in a row above it. Lines
that changed since your last command are highlighted.
```

### ◆ VIEWS THAT CAN GO IN A PANE

```text
  show <panel>   status   log [...]   queue   doctrine [...]   whoami
  jobs   links   xo   forecast (fc)
```

### ◆ PANE HISTORY

```text
Each pane remembers what it showed at every tick (up to 120). Step back
to see how things looked before:
  pane 1 back [N]     N ticks further into the past (default 1)
  pane 1 fwd [N]      toward the present
  pane 1 live         back to the present
  pane 1 prev         swap back to the command it showed before
While a pane shows the past its title says so, e.g. "1 · show map · T+031".
```

### ◆ EXAMPLES

```text
  pane 1 show map
  pane 2 log --level=caution
  pane 3 doctrine tac
  pane 1 back 5        the map five ticks ago
  pane 1 live
  pane close all
```

---

← [Using the console](Using-the-console) · [Contents](Home#-the-manual) · [Reference: ship specification](Reference---ship-specification) →
