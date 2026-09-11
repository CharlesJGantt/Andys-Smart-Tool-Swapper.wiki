# Marking Tools and Custom Tools

Two separate systems that both exist to let you correct the engine by hand.

| | Marking a tool | Teaching a tool |
|---|---|---|
| Applies to | **One exact item** | **An item type**, world-wide |
| Who can do it | Any player, for their own items | Operators only |
| Opened from | `SwapperControl` | `AdminSwapperControl` |
| Answers | "Use this one" / "never use this one" | "This is a pickaxe" |

---

## Marking a tool: Preferred, Normal or Never

### What the marks do

| Mark | Effect |
|---|---|
| **Preferred** | Favoured whenever it is a valid candidate, outranking even a faster or better-enchanted tool |
| **Normal** | Ordinary selection. The default for everything |
| **Never auto-select** | Never chosen automatically, for any block, under any strategy |

### The mark follows the item, not its type

This is the part that makes it useful. Two identical Diamond pickaxes in the same hotbar can carry different marks — one off limits, one in the rotation. The mark travels with that exact stack through your inventory, into chests, and back out.

Nothing else in this category can do that, and it is the reason the feature exists: "never auto-select Diamond pickaxes" would be useless, because you want the engine to use the *other* one.

### How to mark one

1. Put the tool in your **hotbar**.
2. Use `SwapperControl` → **Mark a tool: Preferred, Normal or Never**.
3. Pick the tool from the list. Each entry shows its slot and its current mark, so you can see what is already set.
4. Choose Preferred, Normal or Never.

The list deliberately excludes the control stick you are holding.

### When to mark something Never

- A named collector's piece you never want spent
- A specific enchantment combination you are saving
- A tool reserved for one job — the Silk Touch pick you only use on spawners
- An area tool you want available manually but never automatically
- Simply the pickaxe you do not want anything touching

### When to mark something Preferred

- The tool you always want reached for first, regardless of strategy
- Your chosen weapon, if you use **Combat swap → Your preferred weapon** (that mode does nothing until a weapon is marked)
- A mid-tier tool you would rather wear out than your best one, when you do not want to change strategy world-wide

### Clearing a mark

Mark it **Normal**. There is no separate clear.

---

## Teach Smart Tool Swapper

### What it is for

Tools that declare the ordinary Bedrock item tags are recognised with **no setup at all**:

- `minecraft:is_pickaxe`
- `minecraft:is_axe`
- `minecraft:is_shovel`
- `minecraft:is_hoe`
- `minecraft:is_sword`
- `minecraft:digger`

A well-built add-on declares these, and its tools work here immediately.

Not every add-on does, and there is no reliable way to inspect a third-party item's internal block list from script. Rather than depend on introspection that may or may not be there, an operator can just tell the engine what a tool is — once, for the whole world.

### How to register a tool

1. Put the tool in your **hotbar**.
2. Use `AdminSwapperControl` → **Teach Smart Tool Swapper** → **Register a tool from my hotbar**.
3. Pick it from the list.
4. Choose its class: Pickaxe, Axe, Shovel, Hoe, Shears, Sword or Area.
5. Say whether it breaks an area.

The class-picker screen shows the item's id and a **Currently read as** line telling you what the engine thinks it is right now — which is often "not a tool", and is sometimes a wrong guess worth correcting.

### Marking something as an area tool

An area tool breaks more than one block at a time. Marking it keeps it out of automatic selection unless **Area-mining tools** is set to *May be selected* or *Prefer*.

Say yes for anything that breaks a 3×3, fells a whole tree, or tills a patch. The default area policy then protects everyone from a surprise.

### A taught class outranks everything

The order the engine uses:

1. **A taught classification** — because it exists precisely to correct a wrong guess
2. **Item tags** — what a well-built add-on declares
3. **The item's name** — `_pickaxe`, `_axe`, `shears` and so on
4. **A generic digger fallback** — an unrecognised digger is treated as a pickaxe

So teaching is also how you fix a tool the engine reads *wrongly*, not only one it does not read at all.

### Managing registrations

**Registered tools** lists everything taught, with its class and whether it is an area tool. Select one to remove it, or use **Remove every registration** to clear the lot.

The registry holds up to 200 tools.

### From a dedicated server console

```
scriptevent andy_sts:teach <item id> <class> [area]
scriptevent andy_sts:forget <item id|all>
scriptevent andy_sts:tools
```

For example:

```
scriptevent andy_sts:teach mypack:ruby_pickaxe pickaxe
scriptevent andy_sts:teach mypack:ruby_hammer pickaxe area
scriptevent andy_sts:tools
scriptevent andy_sts:forget mypack:ruby_hammer
```

Valid classes: `pickaxe`, `axe`, `shovel`, `hoe`, `shears`, `sword`, `area`.

---

## What about blocks from other add-ons?

Blocks the engine does not recognise are **left alone entirely** rather than guessed at, so an unfamiliar block never costs you the tool in your hand. There is no equivalent "teach a block" system in this version — per-block rules are planned for a later release.

If a custom block is being ignored and you think it should not be, the block almost certainly declares no vanilla-style tags. Use **Why did it pick that tool?** while aiming at it: the report will say *Wants: no tool — Smart Tool Swapper leaves this block alone.*
