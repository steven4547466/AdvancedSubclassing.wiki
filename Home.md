# Welcome to the AdvancedSubclassing wiki!

### This wiki will teach you all you need to know about making your own subclasses.

Check out [making classes](https://github.com/steven4547466/AdvancedSubclassing/wiki/Making-Classes)!

#### Default config:
```yml
Subclass:
  is_enabled: true
  # Enable debug logs?
  debug: true
  # Makes chance to get classes additive instead of individual.
  additive_chance: false
  # The default time the got class broadcast lasts, still can be overridden by specific classes.
  global_broadcast_time: 5
```

#### Example Class config:
```yml
name: Example Class2

affects_roles:
- ClassD

string_options:
  GotClassMessage: You are an ExampleClass, this is an example test.
  AbilityCooldownMessage: Your {ability} ability is on cooldown for {seconds} seconds!

boolean_options:
  Enabled: true
  DisregardHasFF: false
  HasFriendlyFire: false
  DisregardTakesFF: false
  TakesFriendlyFire: false

integer_options:
  MaxHealth: 100
  HealthOnSpawn: 100
  MaxArmor: 100
  ArmorOnSpawn: 100

float_options:
  ChanceToGet: 100

spawn_locations:
- Unknown

spawn_items:
  0:
    GunCOM15: 100

spawn_ammo:
  Nato556: -1
  Nato762: -1
  Nato9: -1

abilities:
- PryGates
- InvisibleUntilInteract
- Disable173Stop
- FlashOnCommand

ability_cooldowns:
  PryGates: 5
  InvisibleUntilInteract: 5
  FlashOnCommand: 5

advanced_ff_rules:
- Test Class

on_hit_effects: []

on_spawn_effects: []

roles_that_cant_damage:
- ClassD

ends_round_with: RIP

spawns_as: Scientist
```