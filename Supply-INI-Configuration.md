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
| `SpellName`  | The name of the spell/ability/item used to create the item. For AAs, use the **alt ID** of the ability. *Note* You still must give a gem number even if using an ability or item. This will be ignored and will not disrupt your spell sets.        |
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
- Uses spell gem slot **8**.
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

## Setup Instructions

### Add Subroutine
- Add the `check_Supply` subroutine to your `e3 Includes/e3_Basics.inc` file.

### Update Advanced Settings
- Add the following to your character's `Advanced Settings.ini` file:
  ```ini
  MAG Function#10=check_Supply

