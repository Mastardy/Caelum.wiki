## Animal GameObject

The Animal GameObject contains a *Navmesh Agent* that allows us to control its position and behaviour. It also contains an *Animator* and the `Animal.cs` script.

## Animal Script

The *Animal* script is not much complex as it contains pretty much only the logic for the animals and its State Machine.

### Animal State Machine

The animal state machine is pretty simple. It's comprised of four common states, "Idle", "Roam", "Attack" and "Flee". You can easily understand what they do by reading their own names. Idle means the creature is doing nothing at all. Roam means it's just wandering around searching for food or water. Attack means they've considered the Player a threat. Flee means they're afraid to die and they try to run away

![image](https://user-images.githubusercontent.com/54981266/178764785-3dd83925-e6b6-47ee-8dfe-b7969ac65fbe.png)
