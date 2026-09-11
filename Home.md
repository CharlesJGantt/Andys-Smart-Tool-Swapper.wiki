# Andy's Smart Tool Swapper

**Not just the right tool — the right tool for the drop you want.**

![Andy's Smart Tool Swapper](https://raw.githubusercontent.com/CharlesJGantt/Andys-Smart-Tool-Swapper/main/Andys-Smart-Tool-Swapper-Hero-16x9-FINAL.png)

Intelligent automatic tool switching for Minecraft Bedrock. Start breaking a block and the tool that suits it comes to hand. Stop, and whatever you were holding comes straight back.

Most tool switchers answer *what category of tool breaks this block?* This one answers *of everything you are carrying, which exact tool should be in my hand for this exact block, given what I want out of it?*

| | A basic tool switcher | Smart Tool Swapper |
|---|---|---|
| Diamond ore | a pickaxe | your Fortune III pickaxe |
| A spawner | a pickaxe | your Silk Touch pickaxe |
| Dirt | a shovel | a shovel |
| A pickaxe about to break | equipped anyway | skipped |
| A 3×3 Hammer | equipped, eight blocks gone | left alone |
| Done mining | still holding the pickaxe | back to your torch |

---

## This guide

| Page | What it covers |
|---|---|
| **[Getting Started](Getting-Started)** | Installing, the two control sticks, and your first five minutes |
| **[Player Settings](Player-Settings)** | Every option in the `SwapperControl` menu, what it does, and when to change it |
| **[Admin and World Settings](Admin-and-World-Settings)** | Every option in the `AdminSwapperControl` menu, and the world-creation gear toggles |
| **[Marking Tools and Custom Tools](Marking-Tools-and-Custom-Tools)** | Preferred / Never marks, and teaching the engine a third-party tool |
| **[How Selection Works](How-Selection-Works)** | The decision engine, block-by-block, so nothing is a mystery |
| **[Dedicated Servers](Dedicated-Servers)** | Every console command, with worked configurations |
| **[Compatibility and Troubleshooting](Compatibility-and-Troubleshooting)** | Versions, other add-ons, and what to check when something surprises you |
| **[License and Creator Permissions](License-and-Creator-Permissions)** | What you may do with the add-on |

---

## At a glance

| | |
|---|---|
| Minimum Bedrock | 1.26.30 |
| Experiments | None required |
| Cheats | Not required |
| Achievements | Fully compatible — verified in game |
| Graphics | Standard and Vibrant Visuals |
| Multiplayer | Yes, with per-player settings |
| Dedicated servers | Yes, fully configurable from the console |
| Dependencies | None |
| Items or blocks added | **None** — the menus open from a renamed stick |

---

## The three things worth knowing first

**It follows what you do, not where you look.** No swapping based on whatever drifts across your crosshair. A swap begins when you actually start breaking something, and the tool then keeps up as the material changes — a tunnel of stone, gravel, dirt and a mineshaft log flows through pickaxe, shovel, shovel and axe without you releasing the button.

**It borrows, it does not take over.** Whatever you were holding comes back when you stop.

**Fortune and Silk Touch are decisions, not decoration.** By default, a tool you deliberately picked up is never swapped away. See [How Selection Works](How-Selection-Works).

---

## What it deliberately does not do

No auto-totem, no auto-armor, no Elytra deployment, no stack refill, no inventory sorting, no general survival automation. It is a tool-selection engine and it stays one. Those jobs belong to add-ons built for them — see the companion table in [Compatibility and Troubleshooting](Compatibility-and-Troubleshooting).
