The config may seem really daunting at first. But if you keep it organized (it will get really big regardless of how you organize), you'll be able to find your way around everything easily.

# Debugging
If you believe you've encountered an issue, there is a `debug` option that is set to false by default, toggle this on for some more information.

# Additive chance
Maybe you don't want each chance to be individually calculated, this option allows you to make chances for classes additive. This affects all classes. The option is called `additive_chance`, it's false by default.
  - This basically means that if you have a subclass with a 50% chance and another with 50% chance that affect the same role, you're bound to get one or the other.

# Making a subclass
Making a subclass is really easy, under `classes:` you're going to write `Name of class: Role to apply to`, please make sure you're using a decent text editor (or a yml editor, preferably). For example, if I wanted a class called "Elite MTF" and apply it to NTFCommander, it'd look like this:
```yml
  classes:
    Elite MTF: 
    - NtfCommander
```

While everything before the colon (`:`) is up to you, what comes after is a list of what is called a RoleType, you can find a list of RoleTypes [here](https://github.com/steven4547466/AdvancedSubclassing/wiki/RoleTypes). This is the role(s) that players can be to get this subclass.

Once you do this, you **must** complete the following steps or the plugin will error somewhere.

This guide will use `Elite MTF` as the class, replace it appropriately.

# Editing subclass options - Strings
You may find it weird that everything is split up, but this needs to be this way to keep the code clean.
```yml
classes_options_strings:
    Elite MTF:
      GotClassMessage: You are an Elite MTF Commander.
      AbilityCooldownMessage: Your {ability} is on cooldown for {seconds} seconds!
```

- GotClassMessage - The message the user sees when they get the class.
- AbilityCooldownMessage - The message players see when they attempt to use an ability that's on cooldown.
- Badge (optional) - A badge for the player.
- BadgeColor (optional) - The color of the badge. See [here](https://github.com/steven4547466/AdvancedSubclassing/wiki/Colors) for a list of acceptable colors.
- CassieMessage (optional) - A message that will be announced by CASSIE when this subclass spawns. This list does not repeat. See [here](https://steamcommunity.com/sharedfiles/filedetails/?id=1577299753) for a list of words and phrases CASSIE can say.

You can put whatever you want in them, but you must have these values. Though, if you have no abilities, you don't really need `AbilityCooldownMessage`, but it's safe to have the default in there.

You may notice `{ability}` and `{seconds}` in the AbilityCooldownMessage, these are replaced with the ability name and remaining cooldown respectively.

# Editing subclass options - booleans
Every value in this must be in your config for every subclass, each value may be `true` or `false`:
```yml
  classes_options_bool:
    Elite MTF:
      Enabled: true
      DisregardHasFF: false
      HasFriendlyFire: false
      DisregardTakesFF: false
      TakesFriendlyFire: false
```

Here's what each option does:
- Enabled - Enables the class.
- DisregardHasFF - Disregards the value beneath it and uses the server default for friendly fire.
- HasFriendlyFire - Enables friendly fire for this subclass, useful for traitorous subclasses, when a player with this option shoots a person on their team, everyone may shoot them regardless of `DisregardTakesFF` and `TakesFriendlyFire`.
- DisregardTakesFF - Disregards the value beneath it and uses the server default for friendly fire.
- TakesFriendlyFire - Whether players on the same team of this subclass may shoot the player and may not be shot back.
- OnlyAffectsSpawnWave (optional) - If set to true, the subclass can only be given to a spawn wave. Defaults to false.
- AffectsSpawnWave (optional) - If set to true, the subclass can be given to both individuals and spawn waves. Defaults to false.

# Editing subclass options - integers
These are normally base stats of the class. It looks like this, all values must be present, even if they are 0, use -1 for default.
```yml
  classes_options_int:
    Elite MTF:
      MaxHealth: 100
      HealthOnSpawn: 100
      MaxArmor: 100
      ArmorOnSpawn: 100
```

As stated above, you must have every value, use -1 for the default value.

- MaxHealth - Max health of the class.
- HealthOnSpawn - The health the class spawns with.
- MaxArmor - The max amount of armor the class has.
- ArmorOnSpawn - The armor the class has on spawn.
- MaxAlive (optional) - The max number of people that can have this class at any given moment - disregarding spawn waves.

Armor is a value that decreases over the course of the game.

# Editing subclass options - floats
Currently, the only required float option is the chance to get the class. It's worth noting each chance is individual, internally, it goes over every class and calculates the chance separately, so you can technically have classes with subclasses that have more than 100% chance of occurring in total and not get one.

A float is basically a decimal value.
```yml
  classes_options_float:
    Elite MTF:
      ChanceToGet: 2
```

- ChanceToGet - The chance to get this class, not calculated with other classes for the same role.
- ScaleX (optional) - The player's model scale across the X axis.
- ScaleY (optional) - The player's model scale across the Y axis.
- ScaleZ (optional) - The player's model scale across the Z axis.
- SpawnOffsetX (optional) - The player's spawn offset relative to the X axis.
- SpawnOffsetY (optional) - The player's spawn offset relative to the Y axis.
- SpawnOffsetZ (optional) - The player's spawn offset relative to the Z axis.


# Editing subclass options - spawns
You may have a list of [RoomTypes](https://github.com/steven4547466/AdvancedSubclassing/wiki/RoomTypes) where this class is teleported to at the start of the round. Use `Unknown` for the default spawn location.
```yml
  classes_options_spawns:
    Elite MTF:
    - Unknown
    - HczChkpA
```

For a list of RoomTypes, go [here](https://github.com/steven4547466/AdvancedSubclassing/wiki/RoomTypes).

This value is a list, there must be at least one value in this list.

# Editing subclass options - spawn items
These are the items the class will spawn with, this will override the default spawn items. To use the default, this should be empty (`Elite MTF: {}`). This is a dictionary (key/value pair) of integers (non-decimal numbers) to another dictionary of [ItemTypes](https://github.com/steven4547466/AdvancedSubclassing/wiki/ItemTypes) to floats (decimal numbers).
```yml
  classes_options_spawn_items:
    Elite MTF:
      0:
        KeycardO5: 100
      1:
        GunE11SR: 100
      2:
        Flashlight: 50
      3:
        GrenadeFrag: 75
```

The value after the item is the chance to get that item **individually**. The number that the items are in (in this case 0, 1, 2, or 3) can technically be anything as it's just there to separate slots (but it doesn't put it in any specific slot). This was changed in order to allow duplicate items in the inventory. Any items past the 8th number will be disregarded as there's no where for the item to go. If you want the player to spawn with nothing, the easiest setup would be 
```yml
    0:
      None: 100
```
"None" means nothing would be added, but because the dictionary isn't empty it still clears the player's inventory.

This value is a dictionary, it may be empty, if that's the case the value is `Elite MTF: {}`

# Editing subclass options - ammo
You can edit the default values of how must ammo a player has. This is a list that **must** contain the following 3 items. Use -1 for default.
```yml
  classes_options_ammo_on_spawn:
    Elite MTF:
      Nato556: 500
      Nato762: 500
      Nato9: 500
```

These are the 3 ammo types in the game and they must be present, you can use -1 for the default value.

# Editing subclass options - abilities
This is where the cooler custom stuff comes in. This is a list, it may be empty. Not all abilities are good, but they all add new things to the game.
```yml
  classes_options_abilities:
    Elite MTF:
    - InvisibleUntilInteract
```

This value is a list of [AbilityTypes](https://github.com/steven4547466/AdvancedSubclassing/wiki/AbilityTypes). It may be empty, if that's the case, the value should be `Elite MTF: []`. If the ability has certain options, you will need to place them in the correct place, some abilities have options that are required, some don't this is further explained in the list of abilities.

# Editing subclass options - ability cooldowns
You can set custom cooldowns for abilities that have cooldowns, currently only 2 do. For more info, [see here](https://github.com/steven4547466/AdvancedSubclassing/wiki/AbilityTypes).
```yml
  classes_options_ability_cooldowns:
    Elite MTF:
      InvisibleUntilInteract: 5
```

This value is a map of floats, you may use decimals. It may be empty, if that's the case, the value should be `Elite MTF: {}`. This list should contain all abilites that could have cooldowns that the class has, even if you set them to 0.

# Editing subclass options - advanced friendly fire rules
With this list, you can give a subclass a list of other subclasses they can friendly fire upon.
```yml
  advanced_ff_rules:
    Elite MTF:
    - Other MTF Class
```

This value is a list of strings (which are other subclass names). It may be empty, if that's the case, the value should be `Elite MTF: []`.

# Editing subclass options - roles that can't damage
This is essentially a list of roles that are unable to damage the subclass regardless of team. This is completely optional, your subclass does not need to be present here.
```yml
  roles_that_cant_damage:
    Elite MTF:
    - ChaosInsurgency
```

If you want it to me empty, you can use `Elite MTF: []` or just not include your class here. This has nothing to do with friendly fire, it's quite the opposite. This allows you to make spy classes where the normal classes can't fire on this particular subclass. If you're doing something like this, you may also want to edit the "EndsRoundWith" option (explained below).

## Editing subclass options - ends round with
This is the [Team](https://github.com/steven4547466/AdvancedSubclassing/wiki/Teams) that players with this class can end the game with.
```yml
  ends_round_with:
    Elite MTF: CHI
```

This will change the player's role if they would be the last person alive for their real team, or their team would win if they were the role.

# Others
There are other config options not explained here, see [here](https://github.com/steven4547466/AdvancedSubclassing/wiki/On-hit-effects) for information about on hit effects, and [here](https://github.com/steven4547466/AdvancedSubclassing/wiki/On-spawn-effects) for information about on spawn effects.

# Final words

Please take time to think of abilities I can add. The more customization, the better!