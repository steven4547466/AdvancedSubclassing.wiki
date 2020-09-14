# Welcome to the AdvancedSubclassing wiki!

### This wiki will teach you all you need to know about making your own subclasses.

Check out [getting started](https://github.com/steven4547466/AdvancedSubclassing/wiki/Getting-Started)!

#### Default config:
```yml
Subclass:
  is_enabled: true
  # Enable debug logs?
  debug: false
  # Makes chance to get classes additive instead of individual.
  additive_chance: false
  # The list of subclasses. Please see the github wiki for more info.
  classes:
    ExampleClass:
    - ClassD
  # The list of subclass string options. Please see the github wiki for more info.
  classes_options_strings:
    ExampleClass:
      GotClassMessage: You are an ExampleClass, this is an example.
      AbilityCooldownMessage: Your {ability} ability is on cooldown for {seconds} seconds!
  # The list of subclass true/false options. Please see the github wiki for more info.
  classes_options_bool:
    ExampleClass:
      Enabled: false
      DisregardHasFF: false
      HasFriendlyFire: false
      DisregardTakesFF: false
      TakesFriendlyFire: false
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
    - Unknown
  # The list of subclass spawn items. Please see the github wiki for more info.
  classes_options_spawn_items:
    ExampleClass:
      0:
        GunCOM15: 100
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
    - GodMode
    - InvisibleUntilInteract
  # The list of subclass ability cooldowns. Please see the github wiki for more info.
  classes_options_ability_cooldowns:
    ExampleClass:
      PryGates: 5
      InvisibleUntilInteract: 5
  # The list of subclasses that this subclass can fire upon regardless of other friendly fire rules.
  advanced_ff_rules:
    ExampleClass: []
  # The list of effects this player could apply when they deal damage to another player. Please see the wiki for more info.
  on_hit_effects:
    ExampleClass: []
  # The list of effects this player has on spawn. Please see the wiki for more info.
  on_spawn_effects:
    ExampleClass: []
  # The list of RoleTypes that can't damage anyone with the class. Please see the wiki for more info.
  roles_that_cant_damage:
    ExampleClass:
    - FacilityGuard
  # The team that this class can end the round with. Please see the wiki for more info.
  ends_round_with:
    ExampleClass: MTF
```