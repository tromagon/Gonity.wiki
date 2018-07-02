# Overview
Projects might require event-driven functionalities. Gonity comes with a very straightforward solution.

```c#
public class EventExample 
{
    public EventExample()
    {
        IEventDispatcher eventDispatcher = new EventDispatcher();
        eventDispatcher.Add(Event.GameStarted, OnGameStarted);
        eventDispatcher.Add<int>(Event.GameEnded, OnGameEnded);
        eventDispatcher.Add<int, string, float>(Event.SomeGenericEvent, OnSomeGeneric);

        eventDispatcher.Dispatch(Event.GameStarted);
        eventDispatcher.Dispatch(Event.GameEnded, 600);

        eventDispatcher.Remove(Event.GameStarted, OnGameStarted);
        eventDispatcher.Dispatch(Event.GameStarted); // nothing happens
    }

    private void OnGameStarted()
    {
    }

    private void OnGameEnded(int score)
    {
        Debug.Log(score); // output: 600
    }

    private void OnSomeGenericEvent(int paramA, string paramB, float paramC)
    {
    }
}

public enum Event
{
    GameStarted,
    GameEnded,
    SomeGenericEvent
}
```

A callback with up to three different parameters can be registered. If more than three is needed, it would be wise to reevaluate the structure of the game and use instead one object as parameter that contains all needed variables.

Events can be useful in the context of [View Mediator](https://github.com/tromagon/gonity/wiki/View-Mediator). When a view gets opened, a mediator can subscribe to an injected EventDispatcher for particular events, and can also dispatch events when required.

Finally, Events can also be used alongside [Commands](https://github.com/tromagon/gonity/wiki/Commands).
