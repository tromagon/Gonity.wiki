# Overview
Commands can be very useful for encapsulating and hiding blocks of functionalities in the game. 

# DirectCommand
One possible way to use commands is by simply using a `DirectCommandMap` object alongside with an optional [Injector](https://github.com/tromagon/gonity/wiki/Dependency-Injection). This is particularly useful for initializing your game.

```c#
public class DirectCommandExample 
{
    public DirectCommandExample()
    {
        IInjector injector = new Injector();
        injector.Inject(new Config());

        IDirectCommand directCommand = new DirectCommand(injector);
        directCommand.Execute(new BootstrapCommand());
        directCommand.Execute(new StartGameCommand());
    }
}

public class BootstrapCommand : ICommand
{
    [Injected]
    public Config config;

    public void Execute()
    {
        // add instructions here
    }
}

public class StartGameCommand : ICommand
{
    public void Execute()
    {
        // add instructions here
    }
}

public class Config
{
    public int someVar;
}
```

By doing so, the `Execute()` method of each `Command` is being called immediately in the order of instantiation, while at the same time getting dependencies resolved.

# DirectCommandMap
Very similar as above, the only difference is that the `Execute()` method of each command is delayed. They get executed by explicitly calling  `Execute()` on the `DirectCommandMap` itself. Using this method allows the advance preparation of a set of commands before executing them.

# EventCommandMap
Here, a registered Command gets its `Execute()` method called only when a specific event is being dispatched by an [EventDispatcher](https://github.com/tromagon/gonity/wiki/Event-Handling).

```c#
public class EventCommandExample 
{
    public EventCommandExample()
    {
        IEventDispatcher eventDispatcher = new EventDispatcher();
        IEventCommandMap eventCommandMap = new EventCommandMap(eventDispatcher);

        eventCommandMap.Map(SomeEvent.BootComplete, new StartGameCommand());
        eventCommandMap.Map(SomeEvent.QuitRequest, new QuitGameCommand());

        eventDispatcher.Dispatch(SomeEvent.BootComplete, "Jean");
        eventDispatcher.Dispatch(SomeEvent.QuitRequest);
    }
}

public enum SomeEvent
{
    BootComplete,
    QuitRequest
}

public class PlayerInfo
{
    public string playerName;
}

public class StartGameCommand : ICommand<string>
{
    public void Execute(string playerName)
    {
        Debug.Log(playerName); // output: "Jean"
    }
}

public class QuitGameCommand : ICommand
{
    public void Execute()
    {
        // instructions to quit the game
    }
}
```

A command can receive up to 3 parameters by implementing `ICommand<T, U, V>`
Again here, an optional injector can be passed as second parameter when declaring an EventCommandMap, so that dependencies can be resolved within Commands executed by Events.