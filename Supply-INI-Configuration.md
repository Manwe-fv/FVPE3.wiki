# Supply INI Configuration

*********WARNING***: Using MQ2BardSwap with Supply has been known to cause disconnects. We will eventually create a workaround for this. - 11/20/24******

The **Supply** section in your character's INI file allows you to automate the creation of specific items when they are needed. This is particularly useful for summoning consumables or other items required during gameplay.

## Overview

The **Supply** feature works by periodically checking if the specified items are in your inventory. If an item is missing or below the desired quantity, the bot will cast the associated spell to create it.

### Format

Each line in the `[Supply]` section should follow this format:

`Supply=ItemName|SpellName|RetryTime|GemSlot|Quantity`


| Parameter    | Description                                                                                                  |
|--------------|--------------------------------------------------------------------------------------------------------------|
| `ItemName`   | The name of the item to create.                                                                              |
| `SpellName`  | The name of the spell/ability/item used to create the item. For AAs, use the **alt ID** of the ability. *Note*: You must give a gem number if using an item. This will be ignored and will not disrupt your spell sets.        |
| `RetryTime`  | The time (in seconds) to wait before retrying if the item is not created.                                    |
| `GemSlot`    | The spell gem slot to use for the spell. If the spell does not need to be memorized, leave this field blank.  |
| `Quantity`   | The number of the item to keep in your inventory. If a quantity is not given, it will default to one.                                                            |

---

## Example Configuration

Below is an example configuration for the `[Supply]` section:

```ini
[Supply]
Supply=Cooked Turkey|Endless Turkeys|10s|8|10
Supply=Lava Orb|Summon: Lava Orb|10s|8|10
Supply=Summoned: Large Modulation Shard|Large Modulation Shard|10s|1
```

## Explanation of Examples

### Cooked Turkey
- Creates **Cooked Turkey** using the **Endless Turkeys** spell.
- Retries every 10 seconds if needed.
- Gem slot is given, but will not be used.
- Ensures a supply of **10 turkeys** in the inventory.

### Lava Orb
- Summons **Lava Orb** using the spell **Summon: Lava Orb**.
- Retries every 10 seconds.
- Uses spell gem slot **8**.
- Keeps **10 orbs** in the inventory.

### Large Modulation Shard
- Summons **Large Modulation Shard** using the spell **Large Modulation Shard**.
- Retries every 10 seconds.
- No gem slot specified, as the spell does not need to be memorized.

---

## Conditions for Supply to Start

The supply creation process will only begin when all the following conditions are met. If any condition fails, the supply process will not start or will terminate early.

| **Condition**                         | **Description**                                                                                  | **Check**                                                   |
|---------------------------------------|--------------------------------------------------------------------------------------------------|------------------------------------------------------------|
| **Not Waiting for Resurrection**      | Supply will not start if the character is flagged as waiting for resurrection.                  | `${Waiting4Rez}`                                            |
| **No Resurrection Sickness**          | The character must not have the "Resurrection Sickness" buff.                                   | `${Me.Buff[Resurrection Sickness]}`                        |
| **Character is Alive**                | Extra checks are performed to confirm the character is not dead.                                | `/call check_AmIDead`                                       |
| **Spell, Item, or Ability Defined**   | The character's INI file must have at least one spell, item, or ability listed under `[Supply]`. | `${SupplyEnabled}`                                          |
| **Cursor is Clear**                   | The cursor must not already have an item on it.                                                 | `${Cursor.ID}`                                              |
| **Not in a Debuffed or Combat State** | The character's combat state must not be **DEBUFFED** or **COMBAT**.                            | `${Me.CombatState.Equal[DEBUFFED]}` and `${Me.CombatState.Equal[COMBAT]}` |
| **Not Invisible**                     | The character must not be invisible.                                                            | `${Me.Invis}`                                               |
| **Not Moving**                        | The character must be stationary.                                                               | `${Me.Moving}`                                              |
| **Not Actively in Combat**            | The character must not be actively engaged in combat.                                           | `${Me.Combat}`                                              |
| **Not Assisting Another Character**   | The character must not be assisting another player or NPC.                                      | `${Assisting}`                                              |
| **No Aggro**                          | The character must not have any aggro.                                                          | `${Me.PctAggro} > 0`                                        |
| **Sufficient Health and Mana**        | The character must have at least **60% health** and **60% mana**.                               | `${Me.PctMana} >= 60 && ${Me.PctHPs} >= 60`                |

---

## Notes

- Ensure that the gem slot you specify matches a valid spell slot for the character.
- If an item is **Lore**, you cannot specify a quantity greater than one (except for specific exceptions, like Modulation Shards).
- The bot requires at least **60% health** and **60% mana** to cast supply spells.
- This setup automates item creation efficiently, ensuring your character always has the necessary supplies during gameplay.




