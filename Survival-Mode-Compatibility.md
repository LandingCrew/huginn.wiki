# Survival Mode Compatibility

How Huginn reads survival state, which survival mods it understands, and what
it does when it recognises none of them.

## What Huginn needs from a survival mod

Two separate things:

1. **True base max HP/MP/SP** — the maximums *before* survival debuffs, so the
   vitals display and the scoring that depends on it are not reading a moving
   ceiling.
2. **Need levels** — how cold, hungry and tired the player is, as a rank, so
   context can prefer a Resist Frost potion when you are freezing.

They come from different places and fail independently.

---

## True base max: Variable actor values

Skyrim layers an actor value as base, permanent modifiers, temporary
modifiers, and damage modifiers. Survival penalties land in that last layer,
so `GetPermanentActorValue()` already has them subtracted — 88 Stamina where
the character sheet would say 146.

Some survival mods store the amount they subtracted in a Variable actor value,
which lets the original be recovered:

| Variable AV | Penalty |
|---|---|
| `kVariable02` | Stamina (hunger) |
| `kVariable03` | Magicka (fatigue) |
| `kVariable04` | Health (cold) |

```
TrueBaseMax = Temporary + Permanent + SurvivalPenalty
```

In `src/state/StateManager_Vitals.cpp`. No configuration: if the Variable AVs
read 0, the term drops out and the formula is just `Temporary + Permanent`,
which is correct for a setup with no survival mod at all.

The debug widget shows both when they differ:

```
HP: 100% (165/165)                  <- no debuff, base = effective
SP:  20% (29/146) [88 eff]          <- debuffed, both shown
```

---

## Need levels: CC Survival globals, or SMI's stages

Huginn reads the Creation Club Survival Mode globals directly
(`ccqdrsse001-survivalmode.esl`) rather than parsing magic effect names:

| Global | FormID |
|---|---|
| Cold need value | `0x81B` |
| Hunger need value | `0x81A` |
| Exhaustion need value | `0x816` |
| Survival mode enabled | `0x826` |

**With [Survival Mode Improved](https://github.com/colinswrath/Survival-Mode-Improved-SKSE)
installed**, Huginn instead reads SMI's pre-computed stage globals (`0xA14`,
`0xA1C`, `0xD1E`), because SMI may rescale the raw values underneath. It also
respects SMI's per-need enable flags (`0xF27`/`0xF28`/`0xF29`), so a need you
have switched off reads as neutral and stops driving recommendations.

**Without SMI**, Huginn converts the raw 0–1000 values to ranks itself.

### Cold ranks

| Raw | Rank |
|---|---|
| 0–49 | 0 |
| 50–119 | 1 |
| 120–299 | 2 |
| 300–499 | 3 |
| 500–799 | 4 |
| 800–1000 | 5 |

Hunger and exhaustion use their own cuts on the same scale.

### These ranks are Huginn's, not the game's

**Huginn consumes the rank, never the name.** The ranks are its own
quantization of a 0–1000 scale, chosen so that context weights and thresholds
like "is this player exhausted" have something ordered to work with. They are
deliberately *not* a mirror of the stage names Skyrim shows in Active Effects,
and they do not line up with them one-for-one.

Observed on a vanilla+AE profile: at exhaustion 212 and again at 302 the game
displayed `Fatigue - Drained` both times, while Huginn's rank moved from 1 to
2 across its own boundary at 300. Cold and hunger happened to agree at the
same moment. None of that is a malfunction — one system's display bands and
another's scoring bands have no reason to coincide.

The practical consequence is for anyone reading the debug widget: if its
fatigue label disagrees with the game's, the label is the thing that is
approximate. The raw value is logged on every rank change and is the thing to
trust:

```
[StateManager] Survival (vanilla CC) - cold 0->lvl0 hunger 413->lvl3 exhaustion 302->lvl2
```

---

## Supported mods

| Mod | Need levels | True base max |
|---|---|---|
| CC Survival Mode | Yes, via globals | Partial — depends on Variable AV use |
| Survival Mode Improved | Yes, via stage globals + per-need flags | Yes, full |
| Frostfall / Campfire | No — own globals | Only if it uses Variable AVs |
| iNeed | No — own tracking | Only if it uses Variable AVs |
| Sunhelm | No — own implementation | Only if it uses Variable AVs |
| No survival mod | Neutral, everything reads 0 | Yes, trivially |

Unsupported here means **inert, not broken**: the global lookups return null,
every need reports neutral, `survivalModeActive` stays false, and nothing warns
or errors. Huginn simply stops making survival-driven recommendations.

### Adding another mod

1. Find the mod's global variable FormIDs.
2. Cache pointers in `StateManager.h`.
3. Look them up in `CacheSurvivalGlobals()`.
4. Read them in `PollPlayerSurvival()` with thresholds to match.

Pull requests welcome.

---

## Checking what was detected

One line at load says what resolved:

```
[StateManager] Survival globals cache: Cold=found, Hunger=found, Exhaustion=found, Enabled=found
[StateManager] SMI not installed
[StateManager] Native warmth function cached
```

`Cold=null, Hunger=null, ...` means CC Survival Mode is not installed, which is
the inert case above and not an error.

## References

- [Survival Mode Improved SKSE](https://github.com/colinswrath/Survival-Mode-Improved-SKSE)
- [UESP: Skyrim Survival Mode](https://en.uesp.net/wiki/Skyrim:Survival_Mode)
- [UESP: Actor Value Indices](https://en.uesp.net/wiki/Skyrim_Mod:Actor_Value_Indices)
- [CommonLibSSE-NG ActorValueOwner](https://ng.commonlib.dev/_actor_value_owner_8h_source.html)
