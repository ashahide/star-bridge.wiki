> **Chapter 26 of 32** · in game: `manual console`

## Command line

|  |  |
|---|---|
| **verb args** | reactor 60 `heading 090` radiators stow |
| **a ; b** | run several commands in order |
| **@station command** | captain: relay an order `@eng flush` |
| **command ?** | preview cost and checks, do nothing |
| **"quoted words"** | group words into one argument |

Verbs and values can be abbreviated when unambiguous: "rad dep" means "radiators deploy". Numbers take units: 60%, 50km, 090deg.

## Keys

|  |  |
|---|---|
| **Tab** | open the menu of what can come next, with descriptions: Tab or Up/Down to move, Enter to pick, Esc to close; keep typing to filter it. One match fills in directly. |
| **Up/Down** | command history (when the menu is closed) |
| **PgUp/PgDn** | scroll the log |
| **Enter** | on an empty line: show all streaming text at once |
| **Ctrl+F** | swap the forecast in for the reports (small consoles) |
| **Ctrl+L** | clear the log |
| **Ctrl+A/E/U** | start of line / end of line / clear the line |
| **Esc** | open the menu |
| **Ctrl+C** | quit |

## Useful globals

| Command | What it does |
|---|---|
| `help [station\|command]` | what you can do |
| `status / show <panel>` | your dashboard / a console panel |
| `log [station] [--level=warning] [-n N]` |  |
| `queue, cancel [all], history, brief, clear` |  |
| `alias name = commands` | e.g. alias dark = @eng radiators stow; @ew emcon on |
| `textspeed slow\|normal\|fast\|instant` | how fast new text types out |
| `chatter on\|off` | show officers' routine actions in the log |
| `manual [chapter]` | this manual |
| `menu` | the menu |

## Examples

| Command | What it does |
|---|---|
| `rad st; x -n 2` | stow radiators, run two ticks |
| `log eng -n 5` | Engineering's last five log lines |
| `alias hot = @eng reactor 90; @tac charge on` |  |
| `textspeed fast` |  |

---

← [Gravity and orbits](Gravity-and-orbits) · [Contents](Home#-the-manual) · [Panes](Panes) →
