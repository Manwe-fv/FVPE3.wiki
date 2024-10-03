**Ifs** allows you to add custom conditionals to each individual nuke, dot, debuff, or buff line. For example, you can set a spell to only cast when the assist target is below 80% health or only when you have less than 40% aggro.

An **If** statement is a piece of code that evaluates to either **TRUE** or **FALSE**. Using Ifs gives you more control over your spells, avoiding issues like nuking too soon and stealing aggro.

### How to Use Ifs

To use Ifs, add a section called `[IFS]` to the bot's INI file. You can then create multiple entries to handle different checks.

### Example Ifs Setup

```[IFS] 70PctHealth=${Spawn[${AssistTarget}].PctHPs} < 70 80PctHealth=${Spawn[${AssistTarget}].PctHPs} < 80 90PctHealth=${Spawn[${AssistTarget}].PctHPs} < 90```

In this example, three different Ifs entries are created. Each will result in **TRUE** if the assist target has less than 70%, 80%, or 90% health, respectively. However, these entries alone do not change spell-casting behavior until referenced in the spell settings.

### Example Nukes Setup

```[Nukes] Main=Spark of Ice/Ifs|70PctHealth Main=Spark of Fire/Ifs|80PctHealth```

In this case, when the bot engages in combat, it evaluates the condition before casting:
- For `Spark of Ice`, the bot checks `70PctHealth`. If the target has more than 70% health, it skips this spell.
- For `Spark of Fire`, it checks `80PctHealth` and casts the spell if the condition is met.

This adds more control over spellcasting, particularly in terms of managing hate generation.

### Multiple Conditionals

You **cannot** have multiple `/ifs` on the same spell line. If you need multiple conditions, create a new entry combining them using `&&`. There is no limit to how many conditions you can chain together.

### Example of Combined Ifs Setup

```[IFS] 90PctHealth=${Spawn[${AssistTarget}].PctHPs} < 90 90Health60Aggro=${Spawn[${AssistTarget}].PctHPs} < 90 && ${Me.PctAggro} < 60```


### Inspiration

Here are a few example Ifs for various purposes:

```[IFS] 
70PctHealth=${Spawn[${AssistTarget}].PctHPs} < 70 
80PctHealth=${Spawn[${AssistTarget}].PctHPs} < 80 
90PctHealth=${Spawn[${AssistTarget}].PctHPs} < 90 
60PctAggro=${Me.PctAggro} < 60 
90Health60Aggro=${Spawn[${AssistTarget}].PctHPs} < 90 && ${Me.PctAggro} < 60 NotRedCon=${Spawn[${AssistTarget}].ConColor.NotEqual[RED]}
IsFleeing=${Spawn[${AssistTarget}].Fleeing} IsUndead=${Spawn[${AssistTarget}].Body.Name.Equal[Undead]}
IsNotUndead=${Spawn[${AssistTarget}].Body.Name.NotEqual[Undead]}
IsMelee=${Select[${Spawn[${AssistTarget}].Class.ShortName},WAR,SHD,PAL,RNG,BER,BST,BRD,MNK,ROG]}
IsPriest=${Select[${Spawn[${AssistTarget}].Class.ShortName},CLR,DRU,SHM]} IsCaster=${Select[${Spawn[${AssistTarget}].Class.ShortName},NEC,MAG,WIZ,ENC]}
HasAssist=${Spawn[${AssistTarget}].ID}```


**Note:** `HasAssist` is not relevant for combat spells but serves as a workaround to prevent combat buffs from being cast repeatedly out of combat, which may not always be desired.

For additional inspiration, check the MQ2 Wiki for [Spawn datatype](https://www.macroquest2.com/wiki/index.php/DataType:spawn) and [Character datatype](https://www.macroquest2.com/wiki/index.php/DataType:character).
