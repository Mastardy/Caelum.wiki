The pipeline we use is pretty straight-forward. If you want to change, add or fix something, you start by making your branch, developing the solution and finally, making a Pull Request. If it doesn't get accepted, repeat the process, or else, good job! It's done.

## Gitkraken
I strongly recommend the use of [Gitkraken](https://github.com/GelaPT/Sky-Isles/wiki/) it's one of the best git clients out there!

## Branching
Name your branches smart! If it's a small patch, you can use a prefix like `fix/` or `feat/`. If it's a big patch, you can just use a name that people can relate to.

## Developing
### Commits
Try to commit every often during the development and try to use comprehensive titles!

### Code
Always comment on your code wisely, don't comment too much and don't forget to comment!

```CSharp
/// <summary>
/// Returns a player given it's index
/// </summary>
/// <param name="index">Player Index</param>
public static Player GetPlayer(int index) {
    Players.FirstOrDefault(ply => ply.id == index);
}
```

## Pull Request
