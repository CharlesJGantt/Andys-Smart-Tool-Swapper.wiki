# Player Settings

Everything in the `SwapperControl` menu, what it actually does, and when you would want to change it.

![The SwapperControl menu](https://raw.githubusercontent.com/CharlesJGantt/Andys-Smart-Tool-Swapper/main/images/player-menu-1.png)

## How personal settings relate to the world

Every setting here has a **World default** option, and that is what all ten start on. World default means "whatever the world owner chose" — so a world configured for Preserve Valuable Gear stays that way for you until you deliberately pick something else.

Change one and it applies to **you alone**. Three players on the same Realm can run the add-on three completely different ways.

If the world owner has switched **Players may change their own settings** off, this menu tells you so and changes nothing. Personal settings are ignored entirely in that case rather than half-applied.

---

## Smart Tool Swapper

**Options:** World default · On · Off
**Default:** World default

Turns the whole add-on off for you, leaving everyone else on the world unaffected.

**When to use it.** A session of pure vanilla mining without asking an operator for anything. Also the first thing to check if you think the add-on has stopped working.

**One limit:** you cannot switch it *on* if the world owner has switched it off. A world-wide Off wins.

---

## Search scope

**Options:** World default · Hotbar only · Hotbar and inventory
**Default:** World default (which is Hotbar only unless an operator changed it)

Where the engine is allowed to look for a tool.

**Hotbar only** moves the selected-slot cursor and never touches your inventory. Fast, completely predictable, and nothing can ever end up in the wrong slot — even if the world reloads mid-swing.

**Hotbar and inventory** also reaches tools sitting in rows 2 and 3. It swaps the tool you need into your hand and your held item out to where it came from, then puts the layout back when the action ends.

**When to change it.** Use whole-inventory if you carry spares in storage rows and hate reorganising mid-session. Stay on hotbar-only if you are particular about your hotbar.

**The promise, and its one limit.** Whole-inventory mode restores your layout exactly. The restore checks that both slots still hold what it left there — so if you rearrange your inventory *during* a swing, it deliberately does nothing rather than shuffle slots you have since changed. In that one case a borrowed tool can be left where the restore would have gone. That is the safe failure, and it is why hotbar-only exists for people who want no movement at all.

---

## Return to the previous item

**Options:** World default · On · Off
**Default:** World default (On)

**On** — the add-on borrows. Hold a torch, break stone, get the torch back.
**Off** — the add-on takes. The borrowed tool stays in your hand when you stop.

**When to change it.** Almost nobody wants this off. It exists for players who genuinely prefer to keep whatever they last mined with.

---

## Sneak pauses the swapper

**Options:** World default · On · Off
**Default:** World default (On)

Holding sneak stops the swapper entirely. Releasing it resumes. No menu, no command, no delay.

**When to use it.** This is your manual override. If you want to break one block with a specific tool and not have the engine think about it, sneak.

**When to change it.** Switch it off only if you sneak constantly while mining — around ledges, say — and find the pause disruptive.

---

## Selection strategy

**Options:** World default · Balanced · Fastest · Preserve valuable gear · Lowest adequate tier
**Default:** World default (Balanced)

![Choosing a selection strategy](https://raw.githubusercontent.com/CharlesJGantt/Andys-Smart-Tool-Swapper/main/images/selection-strategy.png)

What "best" means to you. The worked example throughout: you own a stone pickaxe and an Efficiency V Netherite pickaxe, and you are mining ordinary stone.

### Balanced

Weighs mining speed against what a tool costs to replace, and leans away from expensive gear when a fair alternative exists — without ever letting a wooden pickaxe beat a Netherite one on ordinary stone.

*Takes the Netherite.* Suits most players and most worlds.

### Fastest

Takes the quickest valid tool, full stop. Nothing else is considered except safety and your marks.

*Takes the Netherite.* Use it for strip mining, when speed is the only thing that matters.

Worth knowing: Efficiency is read with the real formula (`level² + 1` added to the base speed), so an **Efficiency V iron pickaxe genuinely outranks a bare Netherite one** under Fastest. That is not a quirk — it really is faster.

### Preserve valuable gear

Cheap tools win outright; speed only settles ties between equals. Enchantments and anvil names count heavily, so a named, enchanted tool is treated as far more precious than its materials alone would suggest.

*Takes the stone pickaxe.* Use it if you hate spending an enchanted pickaxe on cobblestone.

### Lowest adequate tier

Always reaches for the cheapest **tier** that can legally harvest the block. It never hands you something that cannot break what you are aiming at — a wooden pickaxe is not offered for diamond ore, because a wooden pickaxe cannot mine it.

*Takes the stone pickaxe, every time.* Use it for very frugal play.

---

## Enchantment strategy

**Options:** World default · Respect the tool you chose · Smart · Always Fortune · Always Silk Touch
**Default:** World default (Respect the tool you chose)

![Choosing an enchantment strategy](https://raw.githubusercontent.com/CharlesJGantt/Andys-Smart-Tool-Swapper/main/images/enchantment-strategy.png)

This is the setting the whole add-on is built around. Fortune and Silk Touch are mutually exclusive, so a tool carrying either one is a **decision about what the block should drop**.

### Respect the tool you chose — the default

If you are holding a Fortune or Silk Touch tool and it can do the job, **nothing swaps it out**, whatever else you are carrying and however much faster that alternative is.

You picked it up on purpose. The add-on's job is not to second-guess that.

**When to use it.** Always safe. Best if you switch enchantments by hand a lot.

### Smart

Picks the enchantment each block deserves:

| Block group | Wants |
|---|---|
| Ores of every kind, gravel, glowstone, sea lanterns, melons, mushroom blocks, amethyst clusters | **Fortune** |
| Glass, ice in all forms, grass blocks, mycelium, podzol, sculk in all forms, budding amethyst, turtle eggs, bookshelves, leaves, snow | **Silk Touch** |
| Spawners, trial spawners, vaults, end portal frames | **Silk Touch** |
| Everything else | No preference — whatever is fastest |

**When to use it.** Set-and-forget mining where you want the best drop from each block without thinking about it.

### Always Fortune / Always Silk Touch

Exactly what they say, on every block, overriding both the block's own preference and the tool in your hand.

**When to use them.** A dedicated ore run, or a session spent harvesting blocks to rebuild with.

---

## Durability preference

**Options:** World default · Prefer the healthiest · Use worn tools first · No preference
**Default:** World default (Prefer the healthiest)

![Choosing a durability preference](https://raw.githubusercontent.com/CharlesJGantt/Andys-Smart-Tool-Swapper/main/images/durability-preference.png)

Which of two *safe* tools wins. This is about spreading or concentrating wear — it is not the safety net.

| Option | What it does | When to use it |
|---|---|---|
| **Prefer the healthiest** | Spreads wear evenly across your spares | General play |
| **Use worn tools first** | Finishes off the most worn safe tool | Clearing out a chest of half-dead pickaxes, or using up a tool before repairing it |
| **No preference** | Ignores condition entirely | If you only ever carry one of each |

The safety net is separate: the world's **low-durability avoidance** refuses tools close to breaking outright, so nothing you are handed dies mid-swing. See [Admin and World Settings](Admin-and-World-Settings).

Condition is scored in exactly one place, so *Use worn tools first* genuinely reverses the preference rather than fighting your selection strategy.

---

## Area-mining tools

**Options:** World default · Never auto-select · May be selected · Prefer area tools
**Default:** World default (Never auto-select)

![Choosing the area-mining tool policy](https://raw.githubusercontent.com/CharlesJGantt/Andys-Smart-Tool-Swapper/main/images/area-mining-tools.png)

A 3×3 Hammer is technically a pickaxe. Equipping one to fix a single misplaced block takes eight of its neighbours with it, which is not what "swap to the right tool" should ever mean.

| Option | What it does |
|---|---|
| **Never auto-select** | Area tools are never chosen for you. You can still use one by selecting it yourself |
| **May be selected** | Area tools compete normally with everything else |
| **Prefer area tools** | Area tools win whenever one fits |

Hammers, Excavators, Tillers, Sickles, Scythes, Seeder Rakes and Pavers are recognised by name automatically. Anything else can be registered — see [Marking Tools and Custom Tools](Marking-Tools-and-Custom-Tools).

**When to change it.** Set it to Prefer when you are deliberately clearing space and want the area tool every time.

---

## Combat swap

**Options:** World default · Off · Your preferred weapon · Best melee weapon
**Default:** World default (Off)

![Choosing the combat swap mode](https://raw.githubusercontent.com/CharlesJGantt/Andys-Smart-Tool-Swapper/main/images/combat-swap.png)

Off by default, because plenty of players do not want their weapon managed.

| Option | What it does |
|---|---|
| **Off** | Weapons are never touched |
| **Your preferred weapon** | Selects only a weapon you have explicitly marked **Preferred**. Does nothing at all until you mark one |
| **Best melee weapon** | Scores base damage and Sharpness and takes the best you are carrying |

Combat is intent-based just like mining: the weapon comes out when you **start attacking**, not when your crosshair passes over a cow.

**Combat Lock** is a separate world setting and works whether or not combat swap is on. Once a fight starts, the wall behind a zombie drifting into your crosshair will not put a pickaxe in your hand mid-swing.

---

## Action-bar note on every swap

**Options:** World default · On · Off
**Default:** World default (Off)

Prints the chosen tool and the main reason it won just above your hotbar — `Iron Pickaxe (has Fortune)` — and says what you were returned to when the action ends.

**When to use it.** Switch it on while you are tuning your strategy; it shows you exactly what the engine is thinking, in real time. Most people switch it off after the first hour, which is why it is off by default.

---

## Mark a tool: Preferred, Normal or Never

Not a setting but a page, covered in full in [Marking Tools and Custom Tools](Marking-Tools-and-Custom-Tools).

In short: any single tool can be marked, and the mark follows **that exact item** rather than its type — so one of two identical Netherite pickaxes can be permanently off limits while the other stays in the rotation.

---

## Why did it pick that tool?

Runs the real engine against the block you are aiming at and prints the full report to chat:

- the block, and the tool class and tier it needs
- the drop intent — Fortune, Silk Touch, or no preference
- your active strategy, enchantment strategy and search scope
- the safety floor, and whether Durability Guard is raising it
- every candidate it considered, in score order, with the reason each scored what it did
- every tool it skipped, and why
- what it would equip

This closes the menu so you can read the chat. If the add-on ever surprises you, look here first — and include the output in any bug report.

---

## Reset my settings to the world default

Puts all ten settings back to World default in one press. Your tool marks are not affected.
