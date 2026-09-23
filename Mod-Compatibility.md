# Mod Compatibility

Notes on how Huginn behaves alongside other mods, and what to do when it
doesn't behave.

---

## Wheeler

Huginn integrates with [Wheeler](https://github.com/LandingCrew/wheelerAPI)
through its public API and creates its own managed wheels — one per Huginn
page, labelled `Huginn: Smart`, `Huginn: Inventory` and so on. Your own
wheels are untouched: Huginn only ever writes to wheels it created.

Huginn supports Wheeler API v1 through v5 and degrades feature by feature.
With no Wheeler present it stays disconnected and the Intuition widget
carries on alone.

### Some weapons don't appear on the wheel (fixed in Wheeler 2.3.0)

**Symptom.** Huginn recommends a weapon — the Intuition widget shows it —
but the matching slot on the Wheeler wheel is empty. Most often early-game
gear: a starting Long Bow, an iron dagger, anything bought from a vendor or
added by console and not yet used.

**Cause.** Wheeler stores a weapon or a piece of armour by *instance*, not
by type. It has to know *which* iron sword you mean in order to equip it,
count the stack and show it as currently equipped — a tempered one and a
plain one share an ID but are not interchangeable. That identity is a tag
Skyrim attaches to a specific item, and older Wheeler builds only attached
it to items that had been equipped, tempered or enchanted. A plain, stacked
weapon you had merely carried had no tag, so Wheeler had nothing to point
at and refused it.

This was a Wheeler bug rather than a Huginn one. The quickest way to
confirm you are seeing it: the same item cannot be added to a wheel by hand
through Wheeler's own interface either.

**Fix: update Wheeler to 2.3.0 or later.** Wheeler now tags every weapon
and piece of armour in your inventory when the game loads, so existing
saves repair themselves — nothing to re-acquire, no console work.

Verified 2026-09-19 against Wheeler 2.3.0 / API v5: a starting Long Bow
that had never been equipped or enchanted, and had been refused all
session on the previous build, loaded with an instance tag and went onto a
wheel normally.

**Workaround on older Wheeler builds: equip the item once.** Equipping
attaches the tag permanently. Equip it, unequip it if you like, and Wheeler
will accept it from then on. Tempering it at a grindstone or enchanting it
has the same effect.

Note the repair happens **when a save loads**. If you add an item by
console and it does not appear, save and reload once.

**Never affected:** spells, shouts, potions, food, scrolls, ammunition,
soul gems and torches. These are identified by type alone. Enchanted
weapons work from the moment you pick them up, because the enchantment
brings the tag with it.

### What Huginn does about it

From v0.20.16, Huginn checks before it offers. If a weapon has no instance
identity, Huginn leaves that wheel slot empty rather than asking Wheeler to
take it and being refused. The item stays on the Intuition widget, which
has no such restriction.

That matters mainly on older Wheeler builds, where offering it anyway cost
repeated API calls and could leave the slot drawing whatever had been there
before — most visibly as one item appearing twice on the same wheel, with
the item that owned the slot missing entirely. If you saw duplicated items
on a Huginn wheel before v0.20.16, that was this.

On Wheeler 2.3.0 and later the check never fires.

### "GetWheelerAPI export not found"

**Symptom.** The log says
`[WheelerClient] GetWheelerAPI export not found - old Wheeler version?`, and
nothing Huginn recommends ever reaches a wheel. The Intuition widget works
normally.

**Cause.** The Wheeler build installed does not export the API at all. This
is not a version mismatch Huginn can degrade around — without that export
there is nothing to talk to, so Huginn stays disconnected exactly as if
Wheeler were absent.

Some curated lists ship a Wheeler build predating the API. LoreRim v5 is one:
verified 2026-09-21, Wheeler present and working for the player, API export
missing, so every Wheeler-facing feature of Huginn is inert on that list.

**Fix.** Install a Wheeler build that exports the API. If you are on a
curated list, check the list's own update notes before replacing a mod it
ships — the safest test is to read your log after a launch and confirm the
line is gone.

### Wheeler versions

| Wheeler API | Huginn behaviour |
|---|---|
| v5 | Full support. Wheeler reports a dedicated error when an item genuinely cannot be placed, instead of a misleading one. |
| v4 | Full support. Managed wheels survive a save load. |
| v3 | Full support. Huginn deletes its wheels by name, which avoids orphaned duplicates. |
| v2 | Entry subtext works — the `(No healing)`, `(Learning…)` labels under each slot. |
| v1 | Items are placed; subtext labels are unavailable. |
| none | Huginn stays disconnected; the Intuition widget is unaffected. |

---

## Big spell mods

Huginn sorts every spell into a role — damage, healing, buff, debuff,
defensive, summon, utility — by reading what its magic effects actually do.
That works on anything built the way the base game builds spells, including
the large overhauls: Mysticism, Odin, Apocalypse and Triumvirate all classify
cleanly for the most part.

The exception is a spell whose behaviour lives entirely in a Papyrus script.
There is no archetype and no actor value to read, so Huginn falls back to the
spell's name, or gives up and leaves it untyped. An untyped spell is not
hidden — it can still be recommended — but it is ranked without knowing what
it is for, so context will not surface it the way it would a spell of known
type.

On a heavily modded load order this is a real minority but not a tiny one.
Measured on LoreRim v5: of the 1,107 spells a player can learn from tomes,
**90 have no type at all and another 50 are typed from the name, from tags, or
from a guess** — about one in eight. Apocalypse's meta-spells are the clearest case, and some
are genuinely unclassifiable by anything: Ocato's Recital does whatever is in
your other hand, and no fixed answer exists.

### Huginn tells you which ones it guessed

You do not have to find them by noticing a spell rank oddly. After it builds
its spell list, Huginn writes a line like:

```
[SpellRegistry] 23 of 164 spell(s) classified on weak evidence — best effort.
If one of them ranks oddly, an override in Huginn_Overrides.ini will fix it.
Full list at debug level.
```

The count covers the spells **you** know, not the whole load order. A debug
build writes the full list beneath it, one line per spell, with the type
Huginn settled on and what it settled on it from. `hg dump spells` covers
everything in the load order and writes it to a CSV beside the log.

Note that a guess is not necessarily wrong — most are fine. The line exists so
that when one *is* wrong, you know it was a guess and where to fix it.

### Telling Huginn what a spell is

Copy `Huginn_Overrides.ini` from the mod's `configs` folder to
`Data\SKSE\Plugins\`, and add a section per spell:

```ini
[Spell:Finger of Death]
type = damage

[Spell:Night Gate]
type = utility
```

Types are `damage`, `healing`, `buff`, `debuff`, `defensive`, `summon`,
`utility`. The name must match the spell's display name exactly, including
case.

Where two spells share a name, use the FormID instead — `[Spell:0009E2AF]`.
Use the **runtime** FormID, all eight digits, exactly as the CSV's `formID`
column prints it. A runtime FormID moves when your load order changes and a
name does not, so prefer names unless you have to.

Run `hg rebuild` after editing; the file is re-read then, not by `hg reload`.
Huginn then reports both halves: how many of your overrides matched a spell
and, by name, any that matched nothing — a typo in a spell name loads fine and
silently does nothing otherwise.

### Why Huginn does not just read the spell description

It was tried, and measured against every description in a LoreRim load order.
It does not work well enough to trust.

The text is often right where the effect data is wrong — but the phrases that
are precise enough to act on are vanishingly rare, and the obvious ones are
traps. Across all 1,107 learnable spells, exactly one could be corrected by a
phrase specific enough to be safe. Meanwhile a rule keying on "deals N damage"
would have retyped twenty-one weapon enchantments as attack spells, because
Fire Weapon's description quite correctly describes the damage *the weapon*
does.

Guessing harder is not better than saying "I guessed". So Huginn classifies on
best effort, tells you when it was a guess, and leaves the override file as the
way to be certain.

---

## Reporting a compatibility problem

Huginn writes to
`Documents\My Games\Skyrim Special Edition\SKSE\_Huginn_Debug.log`
(release builds write `Huginn.log` in the same folder).

If it is not there, look for a sibling folder named after your INI — on some
setups the log directory resolves to something like
`Documents\My Games\Skyrim.INI\SKSE\` while every other plugin writes to the
usual place. Sort by modified time and take the newest.
Wheeler writes `wheeler.log` beside it. Both are useful — most integration
questions are answered by reading them side by side.
