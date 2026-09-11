# Features and Configuration

Every setting is available three ways: the **gear icon** beside the pack at world creation, the **in-game menu** on a `SwapperControl` stick, and a **console command**. Most also have a per-player version.

## How the three surfaces relate

The gear-menu toggles are the base. Anything an operator or the dedicated-server console changes is written into a persistent override that wins **for that one setting only**, so changing the search scope on a server does not silently reset everything else. `scriptevent andy_sts:reset` drops the override entirely and hands the world back to the gear icon.

Player preferences are folded in last, and are ignored completely when the world owner has locked them — a locked world ignores personal settings rather than half-applying them.

Every gear-menu toggle is **off** by default and phrased as "do this unusual thing", so a toggle that never gets read and a toggle set to its recommended value are the same state.

## Core behavior

| Setting | Options | Default |
|---|---|---|
| Smart Tool Swapper | On / Off | On |
| Search scope | Hotbar only / Hotbar and inventory | Hotbar only |
| Return to the previous item | On / Off | On |
| Sneak pauses the swapper | On / Off | On |
| Builder protection | On / Off | On |

**Search scope.** Hotbar only moves the selected-slot cursor and never touches your inventory. Hotbar and inventory swaps the tool you need into your hand and your held item out to where it came from, then puts the layout back when the action ends. The restore checks both slots still hold what it left there — if you rearranged your inventory mid-swing, it does nothing rather than shuffle slots you have since changed.

**Return to the previous item.** On, the add-on borrows. Off, it takes. Almost everybody wants On.

**Sneak.** Holding sneak stops the swapper entirely, no menu and no command. It is the fastest possible override.

**Builder protection.** Keeps the swapper out of the way while you are placing blocks. It never prevents the useful case: start breaking a misplaced block and the right tool still comes to hand, then your building stack comes back.

## Selection and enchantments

| Setting | Options | Default |
|---|---|---|
| Selection strategy | Balanced / Fastest / Preserve valuable gear / Lowest adequate tier | Balanced |
| Enchantment strategy | Respect the tool you chose / Smart / Always Fortune / Always Silk Touch | Respect |

### What the strategies mean

You own a stone pickaxe and an Efficiency V Netherite pickaxe. You are mining ordinary stone.

- **Fastest** takes the Netherite.
- **Balanced** takes the Netherite, but leans away from expensive gear when a fair alternative exists.
- **Preserve valuable gear** takes the stone pickaxe. Enchantments and anvil names count heavily here — a named, enchanted tool is treated as far more precious than raw materials alone would suggest.
- **Lowest adequate tier** takes the stone pickaxe, always. It reaches for the cheapest tier that can *legally harvest* the block, so it never hands you something that cannot break what you are aiming at.

Efficiency is read with the real formula (`level² + 1` added to the base speed), so an Efficiency V iron pickaxe genuinely outranks a bare Netherite one under Fastest — because it is genuinely faster.

### What the enchantment strategies mean

**Respect the tool you chose** is the default and the reason this add-on exists. Fortune and Silk Touch are mutually exclusive, so a tool carrying either one is a decision about what the block should drop. If you are holding such a tool and it can do the job, nothing swaps it out.

**Smart** picks the enchantment the block deserves:

| Block group | Wants |
|---|---|
| Ores, gravel, glowstone, sea lanterns, melons, mushroom blocks, amethyst clusters | Fortune |
| Glass, ice, grass blocks, mycelium, podzol, sculk, budding amethyst, turtle eggs, bookshelves, leaves, snow | Silk Touch |
| Spawners, trial spawners, vaults, end portal frames | Silk Touch |
| Everything else | No preference — whatever is fastest |

**Always Fortune** and **Always Silk Touch** apply on every block regardless.

## Durability

| Setting | Options | Default |
|---|---|---|
| Low-durability avoidance | Off / Skip tools near breaking | Skip |
| Durability preference | Prefer the healthiest / Use worn tools first / No preference | Healthiest |
| Points held back as unsafe | 1–64 | 3 |
| Respect Durability Guard | On / Off | On |

**Use worn tools first** finishes off a tool you want to use up, repair, or stop carrying, instead of spreading wear across every spare you own. Condition is scored in exactly one place, so this genuinely reverses the preference rather than fighting the strategy.

**Respect Durability Guard** reads Andy's Advanced Durability Guard's reserve when that add-on is installed and raises the safety floor to match. A tool inside the Guard's reserve still looks perfectly healthy to anything reading only its damage value, and equipping one produces a swing that does nothing.

## Tool classes and area tools

| Setting | Options | Default |
|---|---|---|
| Area-mining tools | Never auto-select / May be selected / Prefer area tools | Never |
| Swap to pickaxes / axes / shovels / hoes / shears | On / Off each | All on |

A 3×3 Hammer is technically a pickaxe. Equipping one to fix a single misplaced block takes eight of its neighbours with it, so area tools are held back by default. Hammers, Excavators, Tillers, Sickles, Scythes, Seeder Rakes and Pavers are recognized by name; anything else can be registered as an area tool by hand.

Switching a tool class off means the engine will never equip one — useful if, for example, you never want your shears touched.

## Combat

| Setting | Options | Default |
|---|---|---|
| Combat swap | Off / Your preferred weapon / Best melee weapon | Off |
| Combat Lock | On / Off | On |
| Combat Lock window | 1–30 seconds | 5 |

**Combat swap** is off by default because plenty of players do not want their weapon managed. *Best melee weapon* scores damage and Sharpness. *Your preferred weapon* selects only a weapon you have explicitly marked Preferred, and does nothing until you mark one.

**Combat Lock** matters whether or not combat swap is on. Once a fight starts, the block behind your target drifting into the crosshair will not put a pickaxe in your hand mid-swing.

## Marking individual tools

Any single tool can be marked:

- **Preferred** — favoured whenever it is a valid candidate, outranking even a faster tool.
- **Normal** — ordinary selection.
- **Never auto-select** — never chosen automatically, for any block.

The mark lives on that exact item, not on its type, so one of two identical Netherite pickaxes can be permanently off limits while the other stays in the rotation. It survives moving the tool between slots and containers.

Use `SwapperControl` → **Mark a tool: Preferred, Normal or Never**, then choose the tool from the hotbar list. The list shows each tool's current mark, so you can see what is already set before you change anything.

## Teach Smart Tool Swapper

Tools that declare the ordinary item tags — `minecraft:is_pickaxe`, `minecraft:is_axe`, `minecraft:is_shovel`, `minecraft:is_hoe`, `minecraft:is_sword`, `minecraft:digger` — are recognized with no setup at all.

For anything else, put the tool in your hotbar and use `AdminSwapperControl` → **Teach Smart Tool Swapper** → **Register a tool from my hotbar**. Pick it from the list, choose its class, and say whether it breaks an area. The registration applies to that item type for the whole world.

A taught classification outranks both the item's tags and its name, so it is also the way to correct a wrong guess.

## Players and notifications

| Setting | Options | Default |
|---|---|---|
| Action-bar note on every swap | On / Off | Off |
| Players may change their own settings | On / Off | On |
| One-time welcome tip | On / Off | On |

The action-bar note names the tool that was chosen and the main reason, then names the item you were returned to. It is off by default because most players find it noisy after the first hour; it is genuinely useful while you are tuning your strategy.

## Why did it pick that?

Open the control stick while aiming at a block and choose **Why did it pick that tool?**. It runs the real engine against the real block and reads back:

- the block, and the tool class and tier it needs;
- the drop intent — Fortune, Silk Touch, or no preference;
- your active strategy, enchantment strategy and search scope;
- the safety floor, and whether Durability Guard is raising it;
- every candidate it considered, in score order, with the reason each one scored what it did;
- every tool it skipped, and why;
- what it would equip.

Operators can run the same report for any online player: `scriptevent andy_sts:debug <player name>`.

## Dedicated-server commands

The gear icon lives on the *client's* world-settings screen, which a hosted server never opens. Everything is reachable from the console instead. Commands are authorized by the **event source**, so the console is never refused for the lack of a player behind it.

```
scriptevent andy_sts:help
scriptevent andy_sts:status
scriptevent andy_sts:on
scriptevent andy_sts:off

scriptevent andy_sts:set <setting> <value>
scriptevent andy_sts:get <setting>
scriptevent andy_sts:list [core|selection|durability|tools|combat|players]

scriptevent andy_sts:player <name> <setting> <value|inherit>
scriptevent andy_sts:player_get <name>
scriptevent andy_sts:player_reset <name>

scriptevent andy_sts:teach <item id> <class> [area]
scriptevent andy_sts:forget <item id|all>
scriptevent andy_sts:tools

scriptevent andy_sts:debug <player name>
scriptevent andy_sts:reset
```

Setting names are the aliases shown by `andy_sts:list` — for example `search_scope`, `enchant_strategy`, `durability_floor`, `area_tools`, `combat_lock_seconds`, `allow_player_config`. Operators in game can run the same commands, or use `scriptevent andy_sts:config` to open the admin menu.

### Worked examples

```
# A survival server that wants gear preserved and nothing borrowed from deep storage
scriptevent andy_sts:set strategy preserve_gear
scriptevent andy_sts:set search_scope hotbar

# A mining server that wants speed and the whole inventory searched
scriptevent andy_sts:set strategy fastest
scriptevent andy_sts:set search_scope inventory
scriptevent andy_sts:set enchant_strategy smart

# Lock everyone to the server's configuration
scriptevent andy_sts:set allow_player_config off

# Let a modpack's custom tools work
scriptevent andy_sts:teach mypack:ruby_pickaxe pickaxe
scriptevent andy_sts:teach mypack:ruby_hammer pickaxe area
scriptevent andy_sts:tools
```
