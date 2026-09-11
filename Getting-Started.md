# Getting Started

## Installing

### Windows, macOS and Linux

1. Download the `.mcaddon`.
2. Double-click it. Minecraft opens and imports both packs.
3. Edit your world → **Behavior Packs** → activate **Andy's Smart Tool Swapper [BP]**. The Resource Pack is applied automatically, because the two packs depend on each other.

### Android and iOS

Download the `.mcaddon` to your device and open it with Minecraft from your downloads or Files app, then activate the Behavior Pack in your world settings.

### Consoles

Consoles cannot import add-on files directly. Join a Realm or server where the add-on is already active, or apply it to a world from a phone, tablet or PC signed in to the same account and open that world on the console.

### Realms and dedicated servers

Upload the world with both packs already active, or install both packs on the server and list them in `world_behavior_packs.json` and `world_resource_packs.json`. See [Dedicated Servers](Dedicated-Servers) for configuration.

## Nothing needs configuring

Every gear-menu toggle is off by default, and off always means the recommended behaviour. You can set world defaults from the gear icon beside the pack before you enter, but you do not have to.

---

## The two control sticks

The add-on adds **no items and no blocks**. Both menus open from a plain stick renamed on an anvil.

The name is what the add-on looks for, so it must match **exactly**, capital letters included. `swappercontrol` and `Swapper Control` will not work.

### `SwapperControl` — your own settings

![Renaming a stick to SwapperControl on an anvil](https://raw.githubusercontent.com/CharlesJGantt/Andys-Smart-Tool-Swapper/main/images/swappercontrol-anvil.png)

Anyone can make one. Put a stick in an anvil, type `SwapperControl`, take the result, and use it.

It opens:

- your ten personal settings
- **Mark a tool** — Preferred, Normal or Never auto-select, per individual item
- **Why did it pick that tool?** — the full decision report

### `AdminSwapperControl` — the world settings

![Renaming a stick to AdminSwapperControl on an anvil](https://raw.githubusercontent.com/CharlesJGantt/Andys-Smart-Tool-Swapper/main/images/adminswappercontrol-anvil.png)

Same process, different name. **Operators only** — for anyone else it politely refuses rather than doing nothing silently.

It opens the six world-setting pages, Teach Smart Tool Swapper, and the option to clear the operator override.

### Why a renamed stick

There is no recipe to unlock, nothing to craft, nothing to lose on death, and nothing that stops working if you add the pack to a world that already exists. It also means the add-on introduces no item that could ever clash with another pack.

The trade is one anvil use and one experience level. Andy's Selective Grief Protection uses the same mechanism for `PlayerGriefControl` and `AdminGriefControl`.

---

## Your first five minutes

1. **Enter the world holding anything at all.** A torch, a stack of stone, an empty hand.
2. **Start breaking a block.** The tool that suits it comes to hand. Break it. Whatever you were holding comes back.
3. **Mine forward through mixed ground.** Stone, gravel, dirt, a mineshaft log — the tool keeps up as the material changes, without you releasing the button.
4. **Hold sneak.** Everything pauses. Release it and it resumes. That is your override for the times you know better.
5. **Rename a stick to `SwapperControl`** and look around the menu.

---

## Moving around the menus

- **A button** does what it says immediately, then redraws the page with the new value showing.
- **Back** (grey, at the bottom of a sub-page) returns to the previous page.
- **Close** (red, at the bottom of both main menus) closes the menu entirely.
- **Escape** closes the whole menu from wherever you are, however deep in.

---

## The four questions worth answering early

**Hotbar or whole inventory?** Hotbar only is faster and never moves anything. Whole inventory reaches a tool you left in row three, borrows it into your hand, and puts your layout back afterwards.

**Which strategy?** Balanced suits most players. Preserve Valuable Gear is for anyone who hates spending an enchanted pickaxe on cobblestone. Fastest is for strip mining. Lowest Adequate Tier is for the very frugal.

**Respect Current or Smart?** Respect Current never overrides a Fortune or Silk Touch tool you deliberately picked up. Smart instead chooses the enchantment each block deserves. Both are reasonable; Respect Current is safer if you often switch enchantments by hand.

**Combat swap?** Off by default. Turn it on only if you want weapons handled too. Combat Lock works either way and is worth leaving on.

All four are explained fully in [Player Settings](Player-Settings).

---

## A good first tweak

Turn on **Action-bar note on every swap** for your first session. It prints the chosen tool and the reason it won just above your hotbar, so you can see exactly what the engine is doing and why. Most people switch it off once they trust it.

---

## Turning it off

Set **Smart Tool Swapper** to Off in your own settings, or as an operator use `scriptevent andy_sts:off` for the whole world. Nothing is left behind — your inventory and any borrowed tool are restored first.
