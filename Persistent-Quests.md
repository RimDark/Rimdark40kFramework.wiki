# Persistent Quests

A **persistent quest** is a quest incident the storyteller keeps offering until the colony has
resolved it: a one-time story beat that should not be lost to a declined letter or a failed
attempt, and should not be offered twice once done. The framework provides the storyteller comp,
the per-save state and the debug tools; a submod supplies the `IncidentDef` / `QuestScriptDef`
and registers the quest with a `PersistentQuestDef`, or adds the comp to the storytellers it wants.

| Piece | Type | Role |
|---|---|---|
| `StorytellerCompProperties_PersistentQuest` | `StorytellerCompProperties` | One entry per quest on a `StorytellerDef`: which incident, when it may fire, when it counts as done |
| `StorytellerComp_PersistentQuest` | `StorytellerComp` | Offers the incident through the normal storyteller interval when every gate passes |
| `GameComponent_PersistentQuests` | `GameComponent` | Per-save state keyed by incident `defName`; tracks the live quest and latches completion |
| `PersistentQuestState` | `IExposable` | `completed`, `occurrences`, `trackedQuestId`, `nextEarliestFireTick` |

## Registering a quest

The simplest way is a `PersistentQuestDef`. At startup the framework adds its comp to every
`StorytellerDef` that does not already carry one for the same incident, so custom storytellers
are covered and no patch is needed:

```xml
<Core40k.PersistentQuestDef>
  <defName>BEWH_Quest_LostBrotherhood</defName>
  <quest>
    <incident>BEWH_Quest_LostBrotherhood</incident>
    <minDaysPassed>30</minDaysPassed>
    <retryDelayDaysRange>25~40</retryDelayDaysRange>
    <completionMode>QuestSuccess</completionMode>
  </quest>
</Core40k.PersistentQuestDef>
```

`quest` takes the same fields as the comp below. To offer a quest only on chosen storytellers,
add the comp to them directly instead — usually with a patch:

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/StorytellerDef/comps</xpath>
  <value>
    <li Class="Core40k.StorytellerCompProperties_PersistentQuest">
      <incident>BEWH_Quest_LostBrotherhood</incident>   <!-- an IncidentDef with a questScriptDef -->

      <retryDelayDaysRange>25~40</retryDelayDaysRange>         <!-- after an offer ends without success -->
      <failedFireRetryDaysRange>1~3</failedFireRetryDaysRange> <!-- after the incident refused to fire -->

      <minTechLevel>Industrial</minTechLevel>
      <requiredResearch><li>MicroelectronicsBasics</li></requiredResearch>
      <requireHomeMap>true</requireHomeMap>
      <skipIfOnExtremeBiome>false</skipIfOnExtremeBiome>

      <maxOccurrences>-1</maxOccurrences>          <!-- -1 = unlimited offers until completed -->
      <completionMode>QuestSuccess</completionMode>
    </li>
  </value>
</Operation>
```

The incident must have a `questScriptDef`; `ConfigErrors` reports one that does not, an invalid
day range, or `maxOccurrences` of `0`.

## When it fires

Each storyteller interval the comp yields the incident as a `FiringIncident` only if **all** of the
following hold; the first failing check ends the attempt silently:

1. The quest is not `completed`.
2. `maxOccurrences` is unlimited or not yet reached.
3. The retry delay (`nextEarliestFireTick`) has passed.
4. No quest from the same `questScriptDef` is currently *not yet accepted* or *ongoing*.
5. There is a player home map (`requireHomeMap`), and it is not an extreme biome when
   `skipIfOnExtremeBiome` is set.
6. Every `requiredResearch` project is finished.
7. The colony's tech level is at least `minTechLevel` — the player faction's baseline raised by the
   highest tech level of any finished research project (`PlayerTechLevel`, cached).
8. `incident.TargetAllowed(target)`.

Before yielding, the comp records a fire attempt: if the incident then refuses to fire (its own
worker's `CanFireNow`, points, etc.) the next attempt waits `failedFireRetryDaysRange`. The
incident is generated with the storyteller's normal `GenerateParms`, so points, target and
letter handling are vanilla's.

## Tracking and completion

`GameComponent_PersistentQuests` polls every 2500 ticks. When it sees a live quest of the incident's
script it records its id, counts an occurrence and arms the `retryDelayDaysRange` delay. When that
quest is no longer live:

| `completionMode` | Outcome |
|---|---|
| `QuestSuccess` (default) | If the tracked quest ended with `QuestState.EndedSuccess`, the quest is latched `completed` and never offered again. Any other ending (failed, expired, declined) re-arms the retry delay. |
| `Manual` | The quest never completes on its own. The submod calls `GameComponent_PersistentQuests.MarkCompleted(incidentDefName)` when its own condition is met — a building constructed, a pawn recruited, a hediff reached. Until then it is re-offered after each attempt. |
| `Never` | Never latches. Re-offered after every attempt, bounded only by `maxOccurrences`. |

`MarkCompleted` works in every mode and is the right call whenever success is not expressible as a
vanilla quest outcome.

## API

```csharp
GameComponent_PersistentQuests.MarkCompleted("BEWH_Quest_LostBrotherhood");
bool done = GameComponent_PersistentQuests.IsCompleted("BEWH_Quest_LostBrotherhood");
GameComponent_PersistentQuests.ResetQuest("BEWH_Quest_LostBrotherhood");   // forget all state

var registry = GameComponent_PersistentQuests.Instance;
registry.StateFor(incidentDefName);        // the PersistentQuestState, created on first use
registry.QuestActiveFor(incidentDef);      // a not-yet-accepted or ongoing quest of that script exists
registry.PlayerTechLevel;                  // faction tech level raised by finished research
GameComponent_PersistentQuests.RegisteredQuests();   // every comp on the current storyteller
```

### Migrating from a mod's own tracking

A mod that tracked its quest itself before the framework did can hand that state over once:

```csharp
GameComponent_PersistentQuests.SeedState(incidentDefName, completed, nextEarliestFireTick, trackedQuestId, occurrences);
```

`SeedState` is ignored if the framework already holds any state for that quest, so calling it on
every load can never clobber a live game.

## Debug actions

Under **RimDark** in the debug actions menu, while playing:

- **Persistent quests: log state** — prints every registered quest with completed/pending,
  offer count, tracked quest id and time until the next offer.
- **Persistent quests: offer now** — clears the retry delay for one quest so the next storyteller
  interval can offer it.
- **Persistent quests: mark completed** / **reset** — latch or fully clear one quest's state.

## Save compatibility

State lives in `GameComponent_PersistentQuests` keyed by incident `defName`, scribed as a
dictionary. A save without the component starts with no state; removing a quest's content leaves an
orphaned entry that is never read.
