# Welcome to the AdvancedSubclassing wiki!

### This wiki will teach you all you need to know about making your own subclasses.

Check out [getting started](https://github.com/steven4547466/AdvancedSubclassing/wiki/Getting-Started)!

#### Default config:
```yml
Subclass:
  is_enabled: true
  # Enable debug logs?
  debug: false
  # The list of subclasses. Please see the github wiki for more info.
  classes:
    ExampleClass: ClassD
  # The list of subclass string options. Please see the github wiki for more info.
  classes_options_strings:
    ExampleClass:
      GotClassMessage: You are an ExampleClass, this is an example.
      AbilityCooldownMessage: Your {ability} is on cooldown for {seconds} seconds!
  # The list of subclass true/false options. Please see the github wiki for more info.
  classes_options_bool:
    ExampleClass:
      Enabled: false
      DisregardHasFF: false
      HasFriendlyFire: false
      DisregardTakesFF: false
      TakesFriendlyFire: false
      DisregardTakesFFAfterFF: false
      TakesFriendlyFireAfterFriendlyFire: false
  # The list of subclass integer options. Please see the github wiki for more info.
  classes_options_int:
    ExampleClass:
      MaxHealth: 100
      HealthOnSpawn: 100
      MaxArmor: 100
      ArmorOnSpawn: 100
  # The list of subclass float options. Please see the github wiki for more info.
  classes_options_float:
    ExampleClass:
      ChanceToGet: 2
  # The list of subclass spawn locations. Please see the github wiki for more info.
  classes_options_spawns:
    ExampleClass:
    - LczClassDSpawn
  # The list of subclass spawn items. Please see the github wiki for more info.
  classes_options_spawn_items:
    ExampleClass:
    - GunCOM15
  # The list of subclass ammo on spawn. Please see the github wiki for more info.
  classes_options_ammo_on_spawn:
    ExampleClass:
      Nato556: -1
      Nato762: -1
      Nato9: -1
  # The list of subclass abilities. Please see the github wiki for more info.
  classes_options_abilities:
    ExampleClass:
    - PryGates
  # The list of subclass ability cooldowns. Please see the github wiki for more info.
  classes_options_ability_cooldowns:
    ExampleClass:
      PryGates: 5

```