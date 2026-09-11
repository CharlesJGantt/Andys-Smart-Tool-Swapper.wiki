# Admin and World Settings

Everything an operator controls, on all six pages of the `AdminSwapperControl` menu, plus the world-creation gear toggles.

## Three places settings come from, and which wins

| Layer | Set where | Wins over |
|---|---|---|
| **Gear-menu toggles** | The gear icon beside the pack, at world creation | Nothing — this is the base |
| **Operator override** | `AdminSwapperControl` in game, or the console | The gear menu, **for each setting it covers only** |
| **Player preference** | `SwapperControl`, per player | Both — unless the world locks player settings |

The override is per-setting, deliberately. Changing the search scope on a server does not silently reset everything else back to defaults.

**Clear the operator override** drops every operator change at once and hands the world back to the gear-menu values. Player marks and registered custom tools are unaffected.

The status line at the top of the admin menu always says which layer is currently in force, and how many settings the override covers.

---

## Page 1 — Core Behavior

### Smart Tool Swapper · On / Off · default On

The master switch for the world. Off means nobody gets any swapping, whatever their personal settings say.

*Use it* to disable the add-on without removing the pack — for an event, a build session, or while diagnosing something else.

### Search scope · Hotbar / Hotbar and inventory · default Hotbar

The world-wide default. Players can still choose their own unless you lock them.

*Server tip:* hotbar-only is the safer default on a busy server. Whole-inventory does more work per material change and touches inventory slots.

### Return to the previous item · On / Off · default On

Whether the add-on borrows or takes. Leave it on.

### Sneak pauses the swapper · On / Off · default On

Whether sneak is a pause. Leave it on — it is the only override a player has that needs no menu.

### Builder protection · On / Off · default On

Keeps the swapper out of the way while a player is **actively placing blocks** — specifically, for a short window after they place one, while they are still holding a stack of building material.

It never blocks the useful case. Start breaking a misplaced block and the right tool still comes to hand, then your building stack comes straight back. That is the whole point of return-to-previous-item.

*Turn it off* only if you have builders who want swapping to be instant even mid-placement.

---

## Page 2 — Selection & Enchantments

The world-wide default for **Selection strategy** and **Enchantment strategy**. Both have the same four options described in full on [Player Settings](Player-Settings).

Quick guidance for a server:

| World type | Strategy | Enchantment strategy |
|---|---|---|
| Survival, gear should last | Preserve valuable gear | Respect the tool you chose |
| Mining or resource server | Fastest | Smart |
| Hardcore / frugal | Lowest adequate tier | Respect the tool you chose |
| General purpose | Balanced | Respect the tool you chose |

---

## Page 3 — Durability

### Low-durability avoidance · Off / Skip tools near breaking · default Skip

Whether tools close to breaking are eligible **at all**. This is the safety net, and it is separate from the player-facing durability *preference*.

*Turn it off* only if you want the engine to hand out anything that still exists.

### Durability preference · Healthiest / Worn first / No preference · default Healthiest

The world-wide default for which of two safe tools wins. Described on [Player Settings](Player-Settings).

### Points held back as unsafe · 1–64 · default 3

How close to breaking is too close. A tool with this many durability points or fewer is never selected.

*Raise it* if players report tools dying mid-swing, or if your world uses tools with unusually fast wear. *Lower it* if players complain that good tools are being skipped.

Three points is roughly one or two more blocks on a normal tool, which is enough that nothing you are handed breaks in your hand.

### Respect Durability Guard · On / Off · default On

Reads **Andy's Advanced Durability Guard**'s reserve, when that add-on is installed, and raises the safety floor to match.

This matters because a tool inside the Guard's reserve still looks perfectly healthy to anything reading only its damage value — but equipping one produces a swing that does nothing at all, which reads as this add-on being broken.

Turning it off makes Smart Tool Swapper use its own floor regardless. Only do that if you have deliberately set the Guard to something you do not want mirrored.

With no Durability Guard installed this setting does nothing either way.

---

## Page 4 — Tool Classes & Area Tools

![Turning individual tool classes on and off](https://raw.githubusercontent.com/CharlesJGantt/Andys-Smart-Tool-Swapper/main/images/tool-classes.png)

### Area-mining tools · Never / May be selected / Prefer · default Never

The world-wide policy. Described on [Player Settings](Player-Settings).

*Leave it on Never* unless your world is built around area tools. It is the setting that stops a 3×3 Hammer taking eight extra blocks when somebody meant to fix one.

### Swap to pickaxes / axes / shovels / hoes / shears · On / Off each · default all On

Switching a class off means the engine will **never** equip one, for any block.

*Use it* when a class causes trouble on your world. The common case is shears: a server where players keep accidentally shearing decorative sheep or leaves can switch shears off and leave everything else working.

Swords and other melee weapons are governed by the Combat page rather than here.

---

## Page 5 — Combat

### Combat swap · Off / Your preferred weapon / Best melee weapon · default Off

The world-wide weapon policy. Off by default because weapon management is a matter of taste.

### Combat Lock · On / Off · default On

Once a fight starts, holds the current weapon so a mining swap cannot interrupt it. **This works whether or not combat swap is on**, which is the part people miss — it is what stops a pickaxe appearing mid-swing because the wall behind a zombie entered the crosshair.

*Leave it on.* Turning it off only makes sense if you want mining swaps to take priority during combat, which is rarely what anyone wants.

### Combat Lock window · 1–30 seconds · default 5

How long after the last hit the lock holds.

*Raise it* for slower, more deliberate combat, or for players who circle-strafe with pauses. *Lower it* if players complain that mining does not resume quickly enough after a fight.

---

## Page 6 — Players & Notifications

### Action-bar note on every swap · On / Off · default Off

The world-wide default for the swap notice. Individual players can still choose their own.

*Turn it on world-wide* for a tutorial world or a server where you want players to understand what the add-on is doing.

### Players may change their own settings · On / Off · default On

Switch it **off** to lock everyone to the server configuration. `SwapperControl` then tells players their settings are locked rather than failing silently, and personal preferences are ignored entirely rather than half-applied.

*Use it* on a competitive or curated server where the tool policy is part of the ruleset.

### One-time welcome tip · On / Off · default On

The single chat message a new player gets on first join, explaining the renamed stick.

*Turn it off* on a server that does its own onboarding, or where chat noise matters.

---

## Teach Smart Tool Swapper

Registers a custom tool from another add-on so the engine understands it. Covered in full on [Marking Tools and Custom Tools](Marking-Tools-and-Custom-Tools).

The registration is **world-wide** and applies to everyone, which is why it lives behind the admin stick rather than the player one.

---

## The gear-menu toggles

Set at world creation from the gear icon beside the pack. There are 27, and **every one is off by default**.

They are all phrased as "do this unusual thing" rather than "enable the normal thing". That is deliberate: Bedrock's script surface cannot be relied on to report a saved *false* back to a pack on every world, so a toggle that is never read behaves identically to one left at its recommended setting.

| Group | Toggles |
|---|---|
| Master switch | Turn Smart Tool Swapper off entirely for this world |
| Search and return | Search the whole inventory · Do not return to the previous item · Sneaking no longer pauses · Swap even while placing blocks |
| Selection strategy | Fastest · Preserve Valuable Gear · Lowest Adequate Tier |
| Enchantments | Smart · Always Fortune · Always Silk Touch |
| Durability | Ignore durability entirely · Use the most worn safe tool first · Do not respect Durability Guard |
| Area tools | Area tools may be chosen · Prefer area tools |
| Combat | Best melee weapon · Preferred weapon · Disable Combat Lock |
| Tool classes | Never swap to a pickaxe / axe / shovel / hoe / shears |
| Players | Show an action-bar note on every swap · Lock players out of their own settings · Do not send the welcome tip |

Where several toggles describe one setting — the four strategies, say — the **most specific wins**, so two switched on together cannot produce a state neither of them asked for.

**If the gear menu appears to be ignored**, check the admin menu's status line first: an operator override wins over the gear menu for each setting it covers. If there is no override and the gear menu still is not taking effect, configure through the in-game menu or the console instead; some worlds do not expose saved gear values to the pack at all.
