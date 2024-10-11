# Manastone Automation

The `check_Manastone` function automates the use of the Manastone item based on customizable conditions defined in your character's INI file. This allows for efficient mana management during gameplay without manual intervention.

---

## Table of Contents

- [Overview](#overview)
- [INI File Configuration](#ini-file-configuration)
  - [Example INI Settings](#example-ini-settings)
- [Functionality Details](#functionality-details)
  - [In-Combat Usage](#in-combat-usage)
  - [Out-of-Combat Usage](#out-of-combat-usage)
- [Examples](#examples)
  - [Example 1: Out of Combat](#example-1-out-of-combat)
  - [Example 2: In Combat with Use in Combat Off](#example-2-in-combat-with-use-in-combat-off)
  - [Example 3: In Combat with Use in Combat On](#example-3-in-combat-with-use-in-combat-on)
- [Additional Notes](#additional-notes)

---

## Overview

The `check_Manastone` function checks your character's health, mana, and combat state to determine when to use the Manastone item. It is highly customizable through INI settings, allowing you to define precise conditions under which the Manastone should be activated.

---

## INI File Configuration

The `check_Manastone` function relies on settings defined in your character's INI file. These settings determine when the Manastone is used based on your character's health, mana, and combat state.

### Example INI Settings

Manastone<br>Manastone Enabled (On/Off)=On<br>
Min HP=75<br>
Out of Combat MinMana=85<br>
Use in Combat (On/Off)=Off<br>
In Combat MinMana=40<br>
DelayBetweenLoops (in milliseconds)=0<br>

## Functionality Details

| Setting                             | Description                                                                                   | Values                    | Example                                 |
|-------------------------------------|-----------------------------------------------------------------------------------------------|---------------------------|-----------------------------------------|
| **Manastone Enabled (On/Off)**      | Enables or disables the automatic use of the Manastone.                                       | On or Off                 | `Manastone Enabled (On/Off)=On`         |
| **Min HP**                          | The minimum health percentage required to use the Manastone.                                  | Integer between 0 and 100 | `Min HP=75`                             |
| **Out of Combat MinMana**           | The mana percentage below which the Manastone will be used when out of combat.                | Integer between 0 and 100 | `Out of Combat MinMana=85`              |
| **Use in Combat (On/Off)**          | Enables or disables the use of the Manastone during combat.                                   | On or Off                 | `Use in Combat (On/Off)=Off`            |
| **In Combat MinMana**               | The mana percentage below which the Manastone will be used during combat (if enabled).        | Integer between 0 and 100 | `In Combat MinMana=40`                  |
| **DelayBetweenLoops (in milliseconds)** | The delay between each use of the Manastone when it is being used repeatedly.             | Integer (milliseconds)    | `DelayBetweenLoops (in milliseconds)=0` |

### In-Combat Usage

**Conditions:**

- You are in combat.
- `Use in Combat` is set to `On` in your INI file.
- Your mana percentage is less than `In Combat MinMana`.
- Your health percentage is above `Min HP`.
- You are **not** invisible.
- You have less than 1% aggro.
- You are **not** in a `DEBUFFED` combat state.

**Action:**

- The Manastone is used to replenish mana.

---

### Out-of-Combat Usage

**Conditions:**

- You are **not** in combat.
- Your mana percentage is less than `Out of Combat MinMana`.
- Your health percentage is above `Min HP`.
- You are **not** invisible.
- You have less than 1% aggro.
- You are **not** in a `DEBUFFED` combat state.

**Action:**

- The Manastone is used to replenish mana.

## Additional Notes

- **Health Threshold:** Ensure that `Min HP` is set to a safe value to prevent using the Manastone when health is too low, as using it consumes health.

- **Aggro Management:** The function checks that your character's aggro percentage is less than 1% to avoid using the Manastone when targeted by enemies.

- **Invisibility:** The Manastone will not be used if your character is invisible.

- **Delay Between Uses:** Adjust `DelayBetweenLoops` to control how frequently the Manastone can be used when conditions are met. Setting it to `0` allows immediate re-use without delay.

- **INI File Formatting:** Ensure that your INI file is correctly formatted, with each setting on a new line under the `[Manastone]` section.

