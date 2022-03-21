The Debug Console allows you to use commands. You can make any type of commands you want and make them do whatever you want.

( Alpha State - Might be refactored later )

## Basic Command

Let's say that we want to make a simple command that sends a "Hello World!" to Unity's Console. A possible implementation might be:

**DebugConsole.cs**

```csharp
private void Awake()
{
...
    Action HelloWorldCommand = () => Debug.Log("Hello World!");

    var basicCommand = new DebugCommand(name = "Hello World", 
                                        description = "Sends a \"Hello World!\" to Unity Editor Console.", 
                                        format = "helloworld", 
                                        command = HelloWorldCommand)

    commandList.Add(basicCommand);
...
}
```

## Command with Arguments

You can add arguments to your commands by passing them through the `delegate`. Here's an example of how you would do it:

** DebugConsole.cs **

```csharp
private void Awake()
{
...
    Action<string[]> SayCommand = (args) => Debug.Log(args);

    var sayCommand = new DebugCommand<string[]>(name = "Say", 
                                                description = "Sends the arguments as a message in the Unity Editor Console.", 
                                                format = "say", 
                                                command = SayCommand)

    commandList.Add(sayCommand);
...
}
```