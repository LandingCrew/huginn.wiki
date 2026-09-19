# Mod Compatibility

Notes on how Huginn behaves alongside other mods, and what to do when it
doesn't behave.

---

## Wheeler

Huginn integrates with [Wheeler](https://www.nexusmods.com/skyrimspecialedition/mods/97652)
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

## Reporting a compatibility problem

Huginn writes to
`Documents\My Games\Skyrim Special Edition\SKSE\_Huginn_Debug.log`.
Wheeler writes `wheeler.log` beside it. Both are useful — most integration
questions are answered by reading them side by side.
