There are on spawn effects in AdvancedSubclassing as of 1.0.0-pre011. This adds the ability to give players with certain subclasses any of [these effects](https://github.com/steven4547466/AdvancedSubclassing/wiki/Effects) on spawn.

On spawn effects add 3 float options, 1 of them is optional. There's the `OnSpawn<EFFECT_NAME>Chance` which is the chance for the effect to be applied, this is the required field. Also, there's `OnSpawn<EFFECT_NAME>Duration` this is optional and is the duration of the effect and `OnSpawn<EFFECT_NAME>Intensity` that defines the intensity of the effect.
  - Replace `<EFFECT_NAME>` with the name of the effect ex: `OnSpawnBleedingChance: 5`

Example:
```yml
float_options:
  OnSpawnBleedingChance: 100
  OnSpawnBleedingDuration: 10
  OnSpawnBleedingIntensity: 2

on_spawn_effects:
- Bleeding
```