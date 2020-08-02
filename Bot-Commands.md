# !Roll

| tag                 | description                                                                                                            |
|---------------------|------------------------------------------------------------------------------------------------------------------------|
| xdx (Dice Notation) | Specifies dice to be rolled. If not provided, the default system dice will be rolled.                                  |
| +/-Modifier         | integer value to add to the roll result                                                                                |
| +Stat               | adds the associated value (and debility, if present) from the sheet                                                    |
| MoveName            | Prints the move text out as part of the roll. If a single "Roll +Stat occurs in the move text, will also add that stat |
| adv                 | advantage, rolls an extra die drops the lowest                                                                         |
| dis                 | disadvantage, rolls an extra die and drops the highest                                                                 |

## Example Commands

| Example Commands | Result                                                                                                                                                                       |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _!roll_            | rolls the dice specified in the default_system_dice property                                                                                                                 |
| _!roll +2_         | rolls default dice, adds 2 to the result                                                                                                                                     |
| _!roll +STR_       | rolls the default dice, retrieves the STR stat from the players sheet, and if a debility is marked against it applies the debility defined in the stat_debility_tag property |
| _!roll hack_       | rolls the default dice, and prints the move text for a move that starts with "hack" (e.g. hack and slash).                                                                   |
| _!1d8 +2 adv_      | rolls 1d8 +2 with advantage                                                                                                                                                  |
| _!hack_            | prints the text for a move starting Hack (e.g. hack and slash)                                                                                                               |

## !Resource
Resources registered on the sheet can be modified with bot commands. Type the resource name, and the amount to add

Example: _!hp +2_
