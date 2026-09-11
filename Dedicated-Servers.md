# Dedicated Servers

The gear icon beside a pack lives on the **client's** world-settings screen. A hosted server is driven from a console and never opens that screen, so every setting is also reachable as a command.

Commands are authorized by the **event source**, not by a player's permission rank. The server console is never refused for the lack of a player behind it — which is the usual failure in add-ons that check `playerPermissionLevel` and find nothing there.

In-game operators can run exactly the same commands.

---

## Every command

```
scriptevent andy_sts:help                  Print this list
scriptevent andy_sts:status                What configuration is in force
scriptevent andy_sts:config                Open the admin menu (operator, in game)

scriptevent andy_sts:on                    Turn the swapper on for this world
scriptevent andy_sts:off                   Turn it off, changing nothing else

scriptevent andy_sts:set <setting> <value>
scriptevent andy_sts:get <setting>
scriptevent andy_sts:list [group]          Group: core, selection, durability,
                                           tools, combat, players

scriptevent andy_sts:player <name> <setting> <value|inherit>
scriptevent andy_sts:player_get <name>
scriptevent andy_sts:player_reset <name>

scriptevent andy_sts:teach <item id> <class> [area]
scriptevent andy_sts:forget <item id|all>
scriptevent andy_sts:tools                 List registered custom tools

scriptevent andy_sts:debug <player name>   Why it would pick that tool
scriptevent andy_sts:reset                 Drop the override; gear menu wins again
```

Replies go to the player who ran the command, or to the server log when the console ran it — with colour codes stripped so the log stays readable.

---

## Every setting name

These are the aliases `andy_sts:list` prints. Both the alias and the internal name are accepted.

### Core

| Alias | Values | Default |
|---|---|---|
| `enabled` | on / off | on |
| `search_scope` | hotbar / inventory | hotbar |
| `return_item` | on / off | on |
| `sneak_bypass` | on / off | on |
| `builder_protection` | on / off | on |

### Selection

| Alias | Values | Default |
|---|---|---|
| `strategy` | balanced / fastest / preserve_gear / lowest_adequate | balanced |
| `enchant_strategy` | respect_current / smart / fortune / silk_touch | respect_current |

### Durability

| Alias | Values | Default |
|---|---|---|
| `durability_avoidance` | off / safe | safe |
| `durability_preference` | healthy / worn_first / ignore | healthy |
| `durability_floor` | 1–64 | 3 |
| `guard_awareness` | on / off | on |

### Tools

| Alias | Values | Default |
|---|---|---|
| `area_tools` | never / allowed / preferred | never |
| `swap_pickaxe` | on / off | on |
| `swap_axe` | on / off | on |
| `swap_shovel` | on / off | on |
| `swap_hoe` | on / off | on |
| `swap_shears` | on / off | on |

### Combat

| Alias | Values | Default |
|---|---|---|
| `combat_swap` | off / preferred / best | off |
| `combat_lock` | on / off | on |
| `combat_lock_seconds` | 1–30 | 5 |

### Players

| Alias | Values | Default |
|---|---|---|
| `notify_swaps` | on / off | off |
| `allow_player_config` | on / off | on |
| `welcome_tip` | on / off | on |

Booleans accept `on`, `true`, `1`, `yes`, `enable`, `enabled` and their opposites.

---

## Precedence

The gear-menu toggles are the base. Anything set here is written into a **persistent override** that wins **for that one setting only** — changing the search scope does not silently reset everything else.

`andy_sts:status` reports which layer is in force, how many settings the override covers, who last changed it, and whether Durability Guard is detected.

`andy_sts:reset` drops the whole override and hands the world back to the gear menu. Player settings and registered tools are untouched.

---

## Worked configurations

### Survival server — gear should last

```
scriptevent andy_sts:set strategy preserve_gear
scriptevent andy_sts:set enchant_strategy respect_current
scriptevent andy_sts:set search_scope hotbar
scriptevent andy_sts:set durability_floor 5
```

### Mining or resource server — speed and the best drop

```
scriptevent andy_sts:set strategy fastest
scriptevent andy_sts:set enchant_strategy smart
scriptevent andy_sts:set search_scope inventory
```

### Locked configuration — everyone plays the same way

```
scriptevent andy_sts:set allow_player_config off
```

### A build server — swapping only when you actually mine

```
scriptevent andy_sts:set builder_protection on
scriptevent andy_sts:set area_tools never
scriptevent andy_sts:set swap_shears off
```

### Supporting a modpack's custom tools

```
scriptevent andy_sts:teach mypack:ruby_pickaxe pickaxe
scriptevent andy_sts:teach mypack:ruby_hammer pickaxe area
scriptevent andy_sts:teach mypack:harvest_scythe hoe area
scriptevent andy_sts:tools
```

### Helping one player

```
scriptevent andy_sts:player_get Steve
scriptevent andy_sts:player Steve strategy fastest
scriptevent andy_sts:debug Steve
scriptevent andy_sts:player_reset Steve
```

Personal settings can only be changed for a **connected** player. The command says so if they are offline.

---

## Diagnosing a report

`scriptevent andy_sts:debug <player>` runs the real engine against the block that player is aiming at and prints the whole decision — the block, what it wants, the active strategy, the safety floor, every candidate with its score, every skipped tool with its reason, and what would be equipped.

Ask for that output in any bug report. It usually contains the entire answer.

---

## Checklist for a new server

1. Install both packs and list them in `world_behavior_packs.json` and `world_resource_packs.json`.
2. `scriptevent andy_sts:status` from the console. If nothing answers, the behavior pack is not loaded.
3. Set your world policy with `andy_sts:set`.
4. Decide whether players may change their own: `andy_sts:set allow_player_config on|off`.
5. Register any modpack tools with `andy_sts:teach`.
6. Tell players to rename a stick to `SwapperControl` — or leave the welcome tip on and it tells them itself.
