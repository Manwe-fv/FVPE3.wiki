## Basic Commands

E3 works with EQBC and checks for 3 parameters when a command is issued:

1. Is the command giver in the EQBC? (U)
2. Is the command giver in the same zone? (Z)
3. Is the command giver in range? (R)

You will see upon reading the includes files that the UZR argument can be found on pretty much all the E3 commands listed below. This prevents other players from making your toons throw out, evacuate, etc.

**Commands are not case-sensitive.**

## Movement and Zoning

| Command                   | Usage                                                                  |
|---------------------------|------------------------------------------------------------------------|
| /Followon                 | All bots will follow you.                                              |
| /Followme                 | All bots will follow you.                                              |
| /Followoff                | All bots will stop following you.                                      |
| /Stop                     | All bots will stop following you.                                      |
| /StopF                    | Better Stop - No response from command. See the "I’m Special" section. |
| /MTT                      | Move To Target. All bots will move to your currently selected target.  |
| /Movetotarget             | Move To Target. All bots will move to your currently selected target.  |
| /MTM                      | Move to Me. All bots will move to your current location.               |
| /MovetoMe                 | Move to Me. All bots will move to your current location.               |
| /ClickIt                  | All bots will move to your location and click the door/object in front of you. Everyone will click their nearest object. |
| /OClickit                 | Old Clickie - Use if you have issues with /ClickIt.                    |
| /RTZ                      | Run Through Zone. All bots move to your location, face the same direction, and run until they zone. |
| /ConsentMe                | All bots will /Consent you to drag their corpses.                      |
| /BotConsent NAME          | All bots will /Consent the specified bot.                              |
| /Evac                     | Attempts to cast Evac spells set up in the Druid and Wizard Bot Inis.  |
| /Gate                     | All bots attempt to cast the Spell: Gate or use items with Gate effect.|

## Buffs

**These commands are for the triggered only buffs (Group Buff=).**

| Command                   | Usage                                                                  |
|---------------------------|------------------------------------------------------------------------|
| /Buff                     | All bots with Group Buffs listed in their Bot Inis will cast those buffs on you. |
| /BuffIt                   | All bots with Group Buffs listed in their Bot Inis cast those buffs on your target. |
| /BuffGroups               | All bots with Group Buffs listed in their Bot Inis cast buffs on all netbots' group leaders. |
| /BuffPet                  | All bots with Group Buffs listed in their Bot Inis cast buffs on your target's pet. |
| /buffAll                  | All group leaders do a /buffme.                                        |
| /giveme                   | Requests a buff by name from all bots.                                 |
| /addalias                 | Saves a spell alias.                                                   |
| /CheckBuff Buff Name      | All bots report whether they have the specified buff.                  |
| /RemoveBuff Buff Name     | Works on the caller only; this is a default MQ command.                |
| /dropinvis                | All bots will drop invis.                                              |
| /dropbuff Buff Name       | Drops a buff on all bots.                                              |
| /dropbuff all             | Drops all buffs on all bots.                                           |
| /medon                    | All bots will med up until full.                                       |
| /medon hold               | All bots will med up and remain seated, only standing to cast during combat. |
| /medoff                   | All bots will stop trying to med.                                      |
| /mana                     | All bots with less than full mana report their current % of mana.      |
| /BuffCheck on/off         | Toggles on and off the automatic buffs. Example: /BuffCheck off or /BuffCheck on. |

## Combat Assist

| Command                   | Usage                                                                  |
|---------------------------|------------------------------------------------------------------------|
| /AssistOn                 | All bots will assist on your current target.                           |
| /BackOff                  | All bots will back off a target they are currently assisting on.       |
| /TauntOn and /TauntOff    | Turns on/off auto-taunting functions and warrior auto-bellows.        |
| /QuickBurns               | All bots will use disciplines and AAs set up for quick burn in their Bot Inis. |
| /LongBurns                | All bots will use disciplines and AAs set up for long burn, ideal for longer boss fights. |
| /FullBurns                | All bots will use disciplines and AAs set up for full burn, for all-out DPS. |
| /Epicburns                | All bots will use predefined epic clickies.                            |
| /PVPon and /PVPoff        | Turns on/off targeting and attacking PCs.                              |

## Combat Spells

| Command                   | Usage                                                                  |
|---------------------------|------------------------------------------------------------------------|
| /DebuffsOn /DebuffsOff    | Turns on/off any debuffs set up in your Bot Inis.                      |
| /DoTsOn and /DoTsOff      | Turns on/off any DoTs set up in your Bot Inis.                         |
| /AEOn and /AeOff          | Turns on/off any TargetAE and PBAE spells set up in your Bot Inis.     |
| /TargetAEOn and /TargetAEOff | Turns on/off any TargetAE spells set up in your Bot Inis.           |
| /PBAEOn and /PBAEOff      | Turns on/off any PBAE spells set up in your Bot Inis.                  |
| /SuspendPets              | All bots suspend or destroy their pets.                                |
| /ReturnPets               | All bots return or resummon their pets.                                |
| /ShrinkPets               | All bots will attempt to shrink their pets.                            |

## Group Functions

| Command                   | Usage                                                                  |
|---------------------------|------------------------------------------------------------------------|
| /SaveGroup GROUPNAME      | Saves your current group with the specified GROUPNAME.                 |
| /Group GROUPNAME          | Auto-invites members and re-forms any saved GROUPNAME.                 |
| /ListGroups               | Lists all saved groups on your current server.                         |
| /DisbandAll               | All bots disband from their groups and raids.                          |
| /Bark Type Message Here   | All bots bark the given message at your current target.                |
| /Count                    | Displays the total number of netbots connected, reporting which are out of range or not in zone. |

## SmoothMoves

| Command                   | Usage                                                                  |
|---------------------------|------------------------------------------------------------------------|
| /RecordRoute              | Begins recording a route.                                              |
| /StopRecording            | Stops recording a route.                                               |
| /AddDoorClick             | Adds a door click to a route.                                          |
| /AddZoneClick             | Adds a zone click to a route.                                          |
| /AddRTZ                   | Adds a Run Through Zone point to a route.                              |
| /AddBark Type Message Here| Adds an NPC bark of the specified message to a route.                  |
| /SaveRoute NAME           | Saves the most recently recorded route under the specified NAME.       |
| /ListRoutes               | Lists all routes you have that begin in your current zone.             |
| /Run #                    | Runs a saved route listed for that zone.                               |
| /StopRoute                | Stops a route you are currently running.                               |

## Class AE

| Command                   | Usage                                                                  |
|---------------------------|------------------------------------------------------------------------|
| /tell Cleric AECR         | Activates MGB Celestial Regeneration.                                  |
| /tell Druid AESOW         | Activates MGB Spirit of Wood.                                          |
| /tell Druid AEFOE         | Activates MGB Flight of Eagles.                                        |
| /tell Necro AEDMF         | Activates MGB Dead Man Floating.                                       |
| /tell Ranger AEAOH        | Activates MGB Auspice of the Hunter.                                   |
| /tell Shaman AEAA         | Activates MGB Ancestral Aid.                                           |
| /tell Beastlord AEPOS     | Activates MGB Paragon of Spirit.                                       |

## Other

| Command                   | Usage                                                                  |
|---------------------------|------------------------------------------------------------------------|
| /BotExit                  | All bots, except the user, exit. Can be used with /not|Group, /not|Raid, /not|Zone. |
| /Yes                      | All bots click 'Yes' on an open dialogue box. Also: /clickyes.         |
| /No                       | All bots click 'No' on an open dialogue box. Also: /clickno.           |
| /DebugOn and /DebugOff    | Turns debug mode on/off.                                               |
| /UpdateAliases            | Updates E3 with modified macro aliases.                                |
| /FindItem Name            | All bots report whether they have the specified item in their inventory or bank. |
| /Findmissingitem Name     | All bots report whether they are missing the specified item in their inventory or bank. |
| /finditemC                | Find item in a compact format. Also: /fic.                             |
| /findslot SLOTNAME        | All bots report what item is currently in the specified slot.          |
| /reportaa                 | Shows how many unspent AAs you currently have.                         |
| /setaaxp                  | Sets
