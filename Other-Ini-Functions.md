## Other INI Functions

**Important:** These functions are set up by modifying your bot's INI file (located in your Bot INI folder, within your Macros folder). Please reference them while using this portion of the guide.

### Swap Items

Under the **Swap Items** section, you can create names of weapon sets you want to use for different situations. These sets allow your bot to quickly swap between different equipment setups based on specific commands.

#### Example Swap Item Setup

| Set Name   | Items                                                                                      |
|------------|---------------------------------------------------------------------------------------------|
| Ranged     | Bow of the Tempest&#124;Ranged                                                              |
| Melee      | Ruby of Determined Assault&#124;Ranged                                                      |
| NotBlunt   | Discordant Dagger of Night&#124;Mainhand / Chaotic Black Scimitar&#124;Offhand               |
| NotPierce  | Death's Head Mace&#124;Mainhand / Demerix the Painsipper&#124;Offhand                       |
| Main       | Discordant Dagger of Night&#124;Mainhand / Death's Head Mace&#124;Offhand                   |

Once you have input your items into the Bot INI, you can use the following commands to swap between weapon sets:
- `/Swap Ranged`
- `/Swap NotBlunt`
- `/Swap Melee`

### Use Items

The **Use Item** list works similarly to assigning spell aliases. You can define a short command to activate specific items. This allows you to trigger items quickly using custom commands.

#### Example Use Item List

| Command   | Item                                    |
|-----------|-----------------------------------------|
| Shrink    | Bracelet of the Shadow Hive             |

You can then use the command `/UseItem Shrink` to activate the **Bracelet of the Shadow Hive** on your bot.

### Life Support

**Life Support** functions are short-burst or long cooldown healing functions designed to activate in emergencies, helping prevent your bot from dying. These functions can include:
- **Heal Potions**
- **Invulnerability Spells** (e.g., Divine Aura)
- **AA Abilities** (e.g., Paladin's Lay on Hands)
- **Combat Disciplines** (e.g., Ranger's Weapon Shield Discipline)

Life Support items are triggered by their item name, spell name, ability name, or discipline name, along with the `/HealPct|##` tag, similar to normal heals.

#### Example Life Support Setup

| Command          | Description                                    |
|------------------|------------------------------------------------|
| Life Support      | Lay on Hands&#124;HealPct&#124;10             |
| Life Support      | Nimble Discipline&#124;HealPct&#124;45        |

**Note:**  
Clerics cannot cast if they have **DA** (Divine Aura) or **DB** (Divine Barrier) active. If these are used, you are much more likely to crash if they try to cast with the effects still on.
