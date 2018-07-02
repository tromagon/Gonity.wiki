# Overview
The implementation of this State Machine favors the use of internal method within a class, rather than a bunch of classes used as state. In short, this is not an implementation of the State Pattern.

This implementation is mostly recommended as a way to organise code within a class rather than a larger scale operation on the whole project.

# Usage
```c#
public class StateMachineExample : MonoBehaviour
{
    private enum PlayerState
    {
        Idle,
        Walk,
        Run
    }

    private StateMachine _stateMachine;
    private bool _buttonPressed;

    private void Awake()
    {
        _stateMachine = new StateMachine();
        _stateMachine.RegisterState(PlayerState.Idle, EnterIdle, UpdateIdle, ExitIdle);
        _stateMachine.RegisterState(PlayerState.Walk, EnterWalk, UpdateWalk);
        _stateMachine.ChangeState(PlayerState.Idle);
    }

    private void Update()
    {
        _stateMachine.Update();
    }

    private void EnterIdle()
    {
        // play idle animation
    }

    private void UpdateIdle()
    {
        if (_buttonPressed)
        {
            _stateMachine.ChangeState(PlayerState.Walk);
        }
    }

    private void ExitIdle()
    {
    }

    private void EnterWalk()
    {
        // play walk animation
    }

    private void UpdateWalk()
    {
        if (!_buttonPressed)
        {
            _stateMachine.ChangeState(PlayerState.Idle);
        }
    }
}
```