On damaged effects allow you to control effects given to the player when they are damaged. They look like this:
```yml
float_options:
  OnDamagedExhaustedChance: 100
  OnDamagedExhaustedDuration: 30
  OnDamagedExhaustedIntensity: 2
  

on_damaged_effects:
  Falldown:
  - Exhausted
```
While this may look complicated, it isn't too bad. The key (`Falldown`) is the [DamageType](https://github.com/steven4547466/AdvancedSubclassing/wiki/DamageTypes) (the type of damage needed to get the effects in the list), its value is a list of [EffectTypes](https://github.com/steven4547466/AdvancedSubclassing/wiki/Effects).

All on damage effects must have a `Chance` in float options, like the example above. `Duration` and `Intensity`, however are optional.