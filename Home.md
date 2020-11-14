# Welcome to the AdvancedSubclassing wiki!

### This wiki will teach you all you need to know about making your own subclasses.

Check out [making classes](https://github.com/steven4547466/AdvancedSubclassing/wiki/Making-Classes)!

#### Default config:
```yml
Subclass:
  is_enabled: false
  # Enable debug logs?
  debug: true
  # Makes chance to get classes additive instead of individual.
  additive_chance: false
  # The seperator for spawn parameter arguments. Set this to (a) character(s) that are unique in class names, team names, etc.
  spawn_parameter_seperator: _
  # The default time the got class broadcast lasts, still can be overridden by specific classes.
  global_broadcast_time: 5
  # The message shown to players when they try to go invisible, but already are.
  already_invisible_message: You're already invisible!
  # The message shown to players when they fail to disguise.
  disguise_failed_message: Disguise failed, your team, or SCPs, are the most within range.
  # The message shown to players when their revive fails because they aren't near a dead body.
  revive_failed_no_body_message: You must be near a dead body.
  # The message shown to players when their revive fails because the body is not revivable.
  cant_revive_message: This player is not revivable.
  # The message shown to players when they use the help command and the class provided is not found.
  help_no_class_found: Class not found!
  # The message shown to players when they use the help command and the class provided has no help string.
  help_no_help_found: Class has no help message!
  # The message shown to players when they use the help command and provided no arguments.
  help_no_arguments_provided: Please provide the class name if you don't have a subclass
  # The message shown to players when they use the an ability that requires spectators and there are none.
  no_available_spectators: There are no available spectators.
```

#### Example Class config:
```yml
name: Example Class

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