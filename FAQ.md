# Frequently asked questions

- Q: I'm getting an error that looks like this: `An error has occurred while loading subclasses! System.ArgumentException: Requested value 'X' was not found.` fix your plugin!
  - A: This means that one of your values is incorrect, this can happen to abilities, items, rooms, roles and any other value that has predefined possibilities.

***

- Q: Why are people with subclasses switching teams mid game?
  - A: When you set `ends_round_with` as something other than `RIP`, if there are no other players on that team alive, the player with that subclass will switch to their real team.

***

- Q: I'm getting an error that looks like this: `RefrenceException: Object reference not set to an instance of an object
  at Subclass.Managers.SubclassManager.LoadClasses ()`
  - A: Although there's a small chance this is on my side, it's more likely that a config option was not found. To debug this, enable debug mode and see where it errors as it tells you what is loading at any given time.

***

- Q: I'm getting an error that looks like this: `An error has occurred while loading subclasses! YamlDotNet.Core.SemanticErrorException`
  - A: Most likely one of your configs has a syntax error, usually found when a dictionary is formatted as a list and vice versa. Lists look like this (`[]` for empty): 
```yml
some_list:
- Item
- Item2
```
while dictionaries look like this (`{}` for empty):
```yml
some_dictionary:
  Item: value
  Item2: value2
``` 

***

- Q: Subclasses aren't spawning where I want them to!
  - A: This is most likely because the place you're attempting to spawn the players at is out of the map. Some rooms have their positions set outside of the map. It's very frustrating, but because the map always changes, I haven't found a good way to get correct offsets for all rooms based on the map.

***

- Q: uAFK... support?
  - A: This is a tricky subject, I looked into uAFK's code and found that it spawns the new player before killing the AFK one... Which would mean I'd have to delay my call by seeing if the player was afk. Even then, there is no guaranteed way to prove the player was afk because uAFK sets their AFK time to 0 when they get killed for being afk, which means they aren't afk (0 in this context means that the player recently moved). This would mean that there would be cases where players would be prevented from getting subclasses because someone that was walking around died and they spawned shortly after. If uAFK were to set a boolean tracker and killed the AFK player before spawning the new one, this would be easily possible, but for now, due to complications, it's out of the question.