# Compatibility and Troubleshooting

## Compatibility

| | |
|---|---|
| Minecraft Bedrock | 1.26.30 and newer |
| Script API | Stable `@minecraft/server` 2.8.0 and `@minecraft/server-ui` 2.1.0. No beta modules |
| Experiments | None required, and none supported |
| Cheats | Not required |
| Achievements | Fully compatible. Both manifests declare `product_type: addon`, and this has been verified in game |
| Graphics | Standard graphics and Vibrant Visuals. The resource pack declares `pbr` and ships no textures of its own, so nothing can render wrongly under either |
| Single-player | Yes |
| Multiplayer, Realms, dedicated servers | Yes, with per-player settings and full console configuration |
| Dimensions | Overworld, Nether and End |
| Game modes | Survival and Adventure. Creative works; Spectator is skipped |
| Items or blocks added | **None** |
| Java Edition | No. Bedrock only |

### A note on achievements

Achievements are disabled by a world with **any** experiment switched on, or with cheats enabled, and that state is locked in at world creation — it cannot be recovered later even if the cause is removed.

This add-on requires neither, so a world created with it and nothing else keeps its achievements. If achievements are already off in an existing world, that is not something any add-on can turn back on.

### Other add-ons

Custom tools that declare the standard item tags (`minecraft:is_pickaxe`, `is_axe`, `is_shovel`, `is_hoe`, `is_sword`, `digger`) are recognised with no setup. Anything else can be registered — see [Marking Tools and Custom Tools](Marking-Tools-and-Custom-Tools).

Blocks from other add-ons that the engine does not recognise are **left alone entirely** rather than guessed at, so an unfamiliar block never costs you the tool in your hand.

### Andy add-on companions

None are required. Each add-on works completely on its own.

| Add-on | What happens |
|---|---|
| **Andy's Advanced Durability Guard** | A tool inside the Guard's reserve is never selected. The Guard's reserve is read live from the world; with the Guard absent, this add-on's own safety floor applies. Turn it off with **Respect Durability Guard** if you want it ignored |
| **Andy's Advanced Hammers, Excavators & More** | Hammers, Excavators, Tillers, Sickles and Seeder Rakes are recognised as area tools and held out of automatic selection by default |
| **Andy's Silk Touch Relics** | Spawners, trial spawners, vaults, budding amethyst and end portal frames ask for Silk Touch, so the right pickaxe is already in hand when the relic system checks |
| **Andy's Configurable Vein Miner & Tree Capacitor** | The swap happens on the punch, before the block breaks, so the intended tool is already active when vein mining triggers |
| **Andy's Handy Hotbar Reloader** | Complementary. Refilling stacks belongs there; this add-on stays out of it |

### Other tool-switching add-ons

**Do not run two automatic tool switchers in the same world.** Both will try to control the selected slot, and the result is unpredictable regardless of which two you pick.

---

## Troubleshooting

### Nothing swaps at all

1. **Are you sneaking?** Holding sneak pauses the swapper by design.
2. **Is it on for you?** Open `SwapperControl`. If your personal setting is Off, that is the answer.
3. **Is it on for the world?** An operator can check with `scriptevent andy_sts:status`.
4. **Is the behavior pack loaded?** On a server, `andy_sts:status` returning nothing at all means it is not.
5. **Are you in Spectator?** The swapper skips it.
6. **Is another tool switcher installed?** Two will fight.

### The stick does nothing when I use it

- Check the name is spelled **exactly** right, including its capital letters: `SwapperControl`, `AdminSwapperControl`. No space, no lower-case s.
- Check it is a plain vanilla stick, not a stick-like item from another add-on.
- `AdminSwapperControl` refuses anyone who is not an operator — it says so in chat rather than failing silently.
- Try once more. A form opened in the same moment as an item use is occasionally refused by the client while another screen is still closing; the add-on retries for about six seconds, but a very slow device can outlast that.

### It picked a tool I did not expect

Open `SwapperControl` → **Why did it pick that tool?** while aiming at the block. It lists every candidate with the reason it scored what it did, and every tool it skipped with the reason.

In practice the answer is almost always the selection strategy, the enchantment strategy, or the durability floor doing exactly what it was set to.

### It will not use my best pickaxe

Three likely causes, and the diagnostic names whichever it is:

- the pickaxe is marked **Never auto-select**
- the strategy is **Preserve valuable gear** or **Lowest adequate tier**, both of which deliberately save it
- it is close enough to breaking that the safety floor is skipping it — check **Points held back as unsafe**, and whether Durability Guard is raising that floor

### It swapped away from my Silk Touch pickaxe

With **Respect the tool you chose** — the default — it should not have, as long as the held pickaxe could actually harvest the block. If your enchantment strategy is Smart, Always Fortune, or Always Silk Touch, it overrides your held tool by design. Change it back to Respect.

If the block needed a higher tier than your Silk Touch pickaxe could manage, the swap was correct: a tool that cannot break the block is not a candidate at all.

### My hammer is not being equipped

Deliberate. Area tools are never selected automatically until **Area-mining tools** is set to *May be selected* or *Prefer*. This is what stops a 3×3 tool taking eight extra blocks when you meant to fix one.

### A custom tool from another add-on is ignored

It does not declare the item tags the engine reads. Register it: `AdminSwapperControl` → **Teach Smart Tool Swapper** → **Register a tool from my hotbar**. From a console, `scriptevent andy_sts:teach <item id> <class> [area]`.

### A custom tool is classified wrongly

Register it with the class you want. A taught classification outranks both the item's tags and its name.

### A custom block is ignored

Expected. Blocks the engine does not recognise are left alone rather than guessed at. The diagnostic will say *Wants: no tool — Smart Tool Swapper leaves this block alone.*

### My hotbar got rearranged

Whole-inventory search borrows tools into your hand and restores your layout when the action ends. If you rearrange your inventory *during* a swing, the restore is deliberately skipped rather than risk shuffling slots you have since changed — so an item can be left in the borrowed position.

Switch **Search scope** to *Hotbar only* if you would rather nothing ever moved.

### The tool stays in my hand after I stop mining

The session closes after roughly half a second of no swings. If an item is genuinely stuck, check **Return to the previous item** is on, and that you have not since moved either the borrowed tool or your original item — the restore will not fire against an inventory that changed underneath it.

### The menu will not close

Fixed in 0.2.1. Escape closes the whole menu from any depth, and both main menus have a red **Close** button at the bottom. If you are on an older build, update.

### The menus show no current values

Fixed in 0.2.2. Values were rendering in a colour that is invisible against Bedrock's button background. If every setting button looks two rows tall with an empty second row, update.

### Settings changed on the gear menu are being ignored

An operator override wins over the gear menu for each setting it covers. `scriptevent andy_sts:status` reports which is in force and how many settings are overridden; `scriptevent andy_sts:reset` clears the override entirely.

If the gear menu is being ignored *and* there is no override, note that Bedrock's stable script surface does not reliably report saved gear values back to a pack on every world. That is why every toggle defaults to off and only ever adds an instruction — an unread toggle behaves identically to one left at its recommended setting. Configure through the in-game menu or the console if the gear icon is not taking effect on your world.

### A player cannot change their own settings

The world owner has switched **Players may change their own settings** off. An operator can turn it back on from the admin menu, or with `scriptevent andy_sts:set allow_player_config on`.

### Nothing happens on a dedicated server

Confirm both packs are listed in the world's `world_behavior_packs.json` and `world_resource_packs.json`, then run `scriptevent andy_sts:status` from the console. No reply at all means the behavior pack is not loaded.

A permission refusal *from the console* should never happen — commands are authorized by the event source — so report it if you see one.

---

## Reporting problems

Please include:

- your Bedrock version and platform
- the add-on version
- single-player, Realm, or dedicated server
- exactly what you were breaking, and what you were holding
- the output of **Why did it pick that tool?** — this usually contains the whole answer
- any other add-ons active in the world, especially another tool switcher
