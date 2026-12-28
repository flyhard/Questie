# Dungeon quests

Questie marks dungeon quests with purple icons: a purple **!** where one can be picked up and a purple **?** where it can be handed in. This covers what players see, how Questie decides that a quest is a dungeon quest, and where each part lives in the code.

The purple icons came with v12.23.0 ([#2904](https://github.com/Questie/Questie/issues/2904)). The filter for dungeon quests and the icons at dungeon entrances are older, and work independently of them.

## What players see

| Icon | Meaning |
| --- | --- |
| Purple **!** ([`dungeonquest`](../Icons/dungeonquest.png)) | A dungeon quest you can pick up |
| Purple **?** ([`dungeonquest_complete`](../Icons/dungeonquest_complete.png)) | A dungeon quest you can hand in |
| Gray **!** | A quest you are too low level for, or one that is trivial for you. Dungeon quests are no exception |

The icons appear on the map and minimap, in the quest list of an NPC's dialog, and in the Journey. The objectives of a dungeon quest keep their normal icons.

Raid and heroic quests are separate types and don't get the purple icons.

### Settings

All of these are on the **Icons** page of the options:

| Section | Setting | Effect |
| --- | --- | --- |
| Show icons for... | Available Dungeon Quests | Shows or hides the pick-up icons of dungeon quests on the map and minimap. On by default |
| Show icons for... | Completed Quests | Shows or hides hand-in icons of all quests, dungeon quests included |
| Icon Overrides | Available dungeon quests | Replaces the purple **!** on the map and minimap |
| Icon Overrides | Complete dungeon quests | Replaces the purple **?** on the map and minimap |

"Available Dungeon Quests" doesn't affect quests already in the quest log: their objectives and hand-in icons stay. The overrides don't change NPC dialogs or the Journey, which always use the default icons.

To get the look from before v12.23.0 back on the map, set the two overrides to the normal available and complete icons.

## What counts as a dungeon quest

`QuestieDB.IsDungeonQuest(questId)` in [`QuestieDB.lua`](../Database/QuestieDB.lua) is true when the quest's tag is `questTagIds.DUNGEON` (81). The location of its NPCs or objectives plays no part. A quest has one tag, so one tagged Raid, Heroic or Elite isn't a dungeon quest, even if it takes place in a dungeon.

`QuestieDB.GetQuestTagInfo` looks the tag up in this order:

1. Its cache.
2. [`questTagInfoCorrections.lua`](../Database/Corrections/questTagInfoCorrections.lua), for quests Blizzard tags wrongly. Some corrections apply only to certain expansions.
3. The game's own API, through `QuestieCompat.GetQuestTagInfo`.

**A quest with the wrong icon usually needs a correction.** Add it by quest ID, for example `[971] = {81, l10n("Dungeon")}, -- Knowledge in the Deeps`.

**The tag can arrive late.** The game may not have loaded a quest's data when Questie first asks. The missing tag then isn't cached, and Questie asks again a second later. That retry only fills the cache. An icon drawn in the meantime is a normal one until the next `AvailableQuests.CalculateAndDrawAll` pass, which updates its texture.

## Which icon wins

A quest can be several things at once, such as a repeatable dungeon quest. Each place checks the types in its own order, and the first match wins:

| Place | Function | Order |
| --- | --- | --- |
| Map, pick-up | `QuestieLib.GetQuestIcon` | SoD rune, event, PvP, too high level (gray), repeatable, trivial (gray), **dungeon**, normal |
| Map, hand-in | `_GetIcon` in `QuestFinisher.lua` | event, PvP, **dungeon**, repeatable, normal |
| NPC dialog, both | `determineAppropriateQuestIcon` in `QuestgiverFrame.lua` | PvP, event, **dungeon**, repeatable, normal |
| Journey, pick-up | `_GetKind` in `JourneyQuestCategories.lua` | SoD rune, event, PvP, **dungeon**, repeatable, normal |
| Journey, hand-in | `JourneyQuestCategories.GetCompleteIcon` | event, PvP, **dungeon**, repeatable, normal |

Two differences follow from this:

- **Repeatable dungeon quests** show the repeatable icon where they are picked up on the map, but the dungeon icon everywhere else. Unit tests cover both orders.
- **Gray** exists only for pick-up icons on the map. NPC dialogs show the purple icon at any level. The Journey's quest list darkens the icon of a trivial quest instead.

## Icons at dungeon entrances

A dungeon's interior often has no usable coordinates, so an NPC or object in there has the spawn `{-1, -1}`. For those, Questie draws the icon at the dungeon's entrance, or at each of them if there are several. The entrances come from `ZoneDB:GetDungeonLocation(areaId)`.

This depends on **where the NPC or object is**, not on the quest's tag:

- A dungeon quest given by an NPC in a city has its purple **!** in the city.
- A quest without the dungeon tag that starts inside a dungeon has its normal **!** at the entrance.

When a quest starts from an item that several monsters or objects in the same dungeon drop, `AvailableQuests.DrawAvailableQuest` draws that dungeon's entrance icons only once. Every one of those monsters and objects still names the quest in its tooltip.

## Code map

| Part | Where |
| --- | --- |
| Icon files, `ICON_TYPE_DUNGEONQUEST` (25), `ICON_TYPE_DUNGEONQUEST_COMPLETE` (26), overrides | [`Questie.lua`](../Questie.lua) |
| Stacking of overlapping icons | [`QuestieMapUtils.lua`](../Modules/Map/QuestieMapUtils.lua) |
| Pick-up icons and the filter that skips hidden types | [`AvailableQuests.lua`](../Modules/Quest/AvailableQuests/AvailableQuests.lua) |
| Hand-in icons | [`QuestFinisher.lua`](../Modules/Quest/QuestFinisher.lua) |
| Hiding icons that are already drawn | `ShouldBeHidden` in [`QuestieFrame.lua`](../Modules/FramePool/QuestieFrame.lua) |
| NPC dialogs | [`QuestgiverFrame.lua`](../Modules/Quest/QuestgiverFrame.lua) |
| Journey | [`JourneyQuestCategories.lua`](../Modules/Journey/Data/JourneyQuestCategories.lua) |
| Settings | [`NativeOptionsIcons.lua`](../Modules/Options/NativeOptions/NativeOptionsIcons.lua) |
| Deadly Boss Mods HUD: both icons follow its quest icon setting | [`QuestieDBMIntegration.lua`](../Modules/QuestieDBMIntegration.lua) |

`DRAW_ORDER_BY_ICON_TYPE_LOOKUP` in `QuestieMapUtils.lua` is a list indexed by the `ICON_TYPE_*` numbers. A new icon type has to be added at the matching position there too.
