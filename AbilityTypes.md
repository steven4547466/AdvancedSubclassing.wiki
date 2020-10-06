Active abilities (ones that you need to use commands for, or require the user to do something, e.g. PryGates) has optional `MaxUses`. All of them are int options. They all follow the format `AbilityMaxUses`. For example, you can put this in int option to limit the amount of times a user can pry a gate:
`PryGatesMaxUses: 5`. When using this, you must have `OutOfAbilityUses` in your string options, `{ability}` is replaced with the ability name.

- PryGates (cooldown) - Gives the player the ability to pry open gates.
- GodMode - Gives the player god mode.
- InvisibleUntilInteract (cooldown) - Turns the player invisible until they interact with something, it comes back after the cooldown.
- BypassKeycardReaders (cooldown) - Allows the player to bypass all keycard readers.
- HealGrenadeFrag - Turns the player's frag grenades into heal grenades that heal their team.
  - This ability has an additional float option called `HealGrenadeFragHealAmount`, it is not required, the default amount is a full heal.
- HealGrenadeFlash - Turns the player's flashbangs into heal grenades that heal their team.
  - This ability has an additional float option called `HealGrenadeFlashHealAmount`, it is not required, the default amount is a full heal.
- BypassTeslaGates (cooldown) - Allows the player to bypass all tesla gates.
- InfiniteSprint - Allows the player to sprint infinitely.
- Disable096Trigger - Stops the player from triggering 096.
- Disable173Stop - Stops the player from stopping 173.
- Revive (cooldown) - Allows the player to revive people that were on their team and have not yet respawned.
  - This ability uses a command. Typing `.revive` into the console will trigger it. You can bind this to a key by typing `cmdbind <key> .revive` into your console.
- Echolocate (cooldown) - Allows 939 to type `.locate` in their console to show all players in a configurable radius, defaulting to 10.
  - This ability has an additional float option called `EcholocateRadius`, it is not required, the default value is 10. You can bind this to a key by typing `cmdbind <key> .locate` into your console.
- Scp939Vision - Gives the player 939-like vision and allows them to use `.locate`, if given the Echolocate ability. 
- NoArmorDecay - Disables natural armor decay.
- NoClip (cooldown) - Allows the player access to `.noclip` in console
  - This ability has an additional float option called `NoClipTime` that will auto disable/enable noclip after a certain amount of time. This is not required and by default, it won't disable noclip automatically. You can bind this to a key by typing `cmdbind <key> .noclip` into your console.
- NoSCP207Damage - Disables damage from SCP-207.
- NoSCPDamage - Disables damage from playable SCPs.
- NoHumanDamage - Disables damage from any human.
- InfiniteAmmo - Gives the player infinite ammo in reserve.
- Nimble - Adds the chance to not take damage, when you otherwise would have.
  - This ability has an additional float option called `NimbleChance`, it is optional and its default value is 15.
- Necromancy (cooldown) - Gives the player the ability to revive dead people from any team and they can hurt anyone but you.
  - This ability is a command. Type `.necro` into your console while near a dead body to activate. You can bind this to a key by typing `cmdbind <key> .necro` into your console.
- FlashImmune - Makes the player immune to flashbangs, but blurs their vision and slows them.
- GrenadeImmune - Makes the player immune to frag grenades, but heavily blurs their vision and slows them.
- CantBeSacraficed - Prevents the player from going into the femur breaker.
- CantActivateFemurBreaker - Prevents the player from activating the femur breaker.
- LifeSteal - Lets the player heal based on damage dealt.
  - This ability has an additional optional float option called `LifeStealPercent` where the value provided is the percent of health they heal based on the amount of damage they did. The default value is 2. 
- Zombie106 (106 specific) - Instead of dying in the pocket dimension, players are turned into zombies and teleported to a random room in the Heavy Containment Zone
  - This ability has an additional optional int option called `Zombie106Health` which defines how much health the player gets on spawn when failing an escape.
- FlashOnCommand (cooldown) - Drops a flash on the player that ignites in 300 milliseconds, acts as if the player threw the flash.
  - This ability is a command. Type `.flash` into your console to activate. You can bind this to a key by typing `cmdbind <key> .flash` into your console.
  - This ability has an additional float option called `FlashOnCommandFuseTimer` which is the fuse time (in seconds) of the flashbang. The default fuse timer is `0.3`, or 300 milliseconds.
- ExplodeOnDeath - Drops a frag grenade on the player after they die that will explode after a configurable time (defaulting to 2 seconds).
  - This ability has an additional float option called `ExplodeOnDeathFuseTimer` which defines the time it takes for the grenade to explode.
- InvisibleOnCommand (cooldown) - Makes the player invisible when they type `.invis` into the console, lasts a configurable amount of time defaulting to 30 seconds.
  - This ability is a command. Type `.invis` into your console to activate. You can bind this to a key by typing `cmdbind <key> .invis` into your console.
  - This ability has an additional float option called `InvisibleOnCommandDuration` which defines the time they are invisible for. **Note:** The cooldown starts as soon as they run the command, not when it ends.
- Disguise (cooldown) - Turns the player into the role of the most people around them for a specified amount of time.
  - This ability is a command. Type `.disguise` into your attempt to activate. You can bind this to a key by typing `cmdbind <key> .disguise` into your console.
  - This ability has a **required** float option called `DisguiseDuration` that is the duration (in seconds) disguise will last for. The cooldown starts as soon as the disguise command is ran, not after it's over.

Abilities with `(cooldown)` mean they have a cooldown and must be required in the ability cooldowns, even if you set it to 0.

Please suggest abilities to me on discord or in an issue!