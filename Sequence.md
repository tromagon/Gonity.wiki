# Overview
A Sequence is a way to prepare a series of instructions in advance to execute asynchronously. The implementation of this Sequence is event driven and work closely with an [EventDispatcher](https://github.com/tromagon/gonity/wiki/Event-Handling).

# Usage
In the following example we prepare a sequence that execute the following steps in that order:
* call `Initialize()` method
* wait for an event `SequenceEvent.Initialized`, and when receiving it call `OnInitialized`
* call `StartGame()` method
* wait for an event `SequenceEvent.GameStarted`, and when receiving it call `OnGameStarted`

On `sequence.Start()`, the sequence simply executes steps one after another.

```c#
public class SequenceExample 
{
    private IEventDispatcher _eventDispatcher;

    public SequenceExample()
    {
        _eventDispatcher = new EventDispatcher();

        ISequence sequence = new Sequence(_eventDispatcher)
            .Call(Initialize)
            .WaitFor(SequenceEvent.Initialized, OnInitialized)
            .Call(StartGame)
            .WaitFor<int>(SequenceEvent.GameStarted, OnGameStarted);

        sequence.Start();
    }

    private void Initialize()
    {
        _eventDispatcher.Dispatch(SequenceEvent.Initialized);
    }

    private void OnInitialized(Enum eventId)
    {
        // instructions
    }

    private void StartGame()
    {
    }

    private void OnGameStarted(Enum eventId, int someParam)
    {
    }
}

public enum SequenceEvent
{
    Initialized,
    GameStarted
}
```
