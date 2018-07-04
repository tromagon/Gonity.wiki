There are several utilities that are currently used internally in Gonity with the tools described in this wiki. These tools can also be used within your project.

# Delegate Handler
Delegate Handlers are useful to notify its users of a particular change within a class, through the use of callbacks. For instance, in the ECS when an Entity gets destroyed, if this entity is referenced within a ECSComponentList or a  ECSComponentMap, they automatically get notified through the use of `onDestroy` DelegateHandler.

```c#
public sealed class Entity : IEntityProfiled, IEntityCallbacks
{
    private DelegateHandler<Entity> _destroyHandler;
    public IDelegateHandler<Entity> onDestroy { get { return _destroyHandler; } }

    public Entity(IEntityDatabaseCallbacks callbacks)
    {
        _destroyHandler = new DelegateHandler<Entity>();
    }

    void IEntityCallbacks.Destroy()
    {
        _destroyHandler.Invoke(this);
    }
}

public abstract class ECSComponentList : ECSComponent, IEntityCollection
{
    public void Add(Entity entity)
    {
        entity.onDestroy.Add(OnEntityDestroyed);

        _entityReferences.Add(entity);

        _onAdd.Invoke(entity);
    }

    private void OnEntityDestroyed(Entity entity)
    {
        entity.onDestroy.Remove(OnEntityDestroyed);

        var enumerator = _entityReferences.GetEnumerator();
        while (enumerator.MoveNext())
        {
            if (enumerator.Current != entity) continue;

            _onRemove.Invoke(enumerator.Current);

            _entityReferences.Remove(enumerator.Current);
                
            break;
        }
    }    
}
```
Any number of methods can be added or removed from a Delegate Handler, you can use this feature to your advantage.

# Property

A property contains one single value of any type. Users can subscribe to the `onChanged` Delegate Handler, and act accordingly when the value is modified.

```c#
public class WalletModel
{
    public Property<float> cash = new Property<float> { value = 0 };
}

WalletModel walletModel = new WalletModel();
walletModel.cash.onChanged.Add(OnCashChanged);
walletModel.cash.value += 100;

void OnCashChanged()
{
    // Display cash change on screen
    someText.text = walletModel.cash.value;
}

```
Sometimes you might want to pass some parameters in the callback method. To do so you need to prepare an anonymous C# delegate instead. However, when it's time to unsubscribe from the property, it is necessary to store the DelegateCall object created when registering the callback.

```c#
DelegateCall cashChangedDelegate = walletModel.cash.onChanged.Add(delegate { OnCashChanged("You gained ") });
walletModel.cash.onChanged.Remove(cashChangedDelegate);

void OnCashChanged(string somePrefix)
{
    someText.text = somePrefix + walletModel.cash.value.ToString();
}
```
# Argument
Sometimes, there is a need for passing  more than 3 parameters, through an event or a callback. Argument are objects containing any number of properties of any type identified with the use of a key, built at runtime.

```c#
enum ArgumentKey
{
    Arg1,
    Arg2,
    Arg3
}

IEventDispatcher eventDispatcher = new EventDispatcher();
eventDispatcher.Add(Event.SomeEvent, OnSomeEvent);

eventDispatcher.Dispatch(Event.SomeEvent, new Argument()
    .Set(ArgumentKey.Arg1, 80)
    .Set(ArgumentKey.Arg2, "Hello")
    .Set(ArgumentKey.Arg3, true)
);

void OnSomeEvent(Argument argument)
{
    int arg1 = argument.Get<int>(ArgumentKey.Arg1);
    string arg2 = argument.Get<string>(ArgumentKey.Arg2);
    bool arg3 = argument.Get<bool>(ArgumentKey.Arg3);
}

```
Alternatively, Argument can be used when opening a view through [MediatorMap](https://github.com/tromagon/gonity/wiki/View-Mediator), using an Argument object as second parameter will populate a `[ViewArgument]` metadata tag within the Mediator.


```c#
mediatorMap.Open(ViewKey.SomeView, new Argument().Set(ArgumentKey.Arg1, "hello"));

public class SomeMediator 
{
    [ViewElement]
    public SomeView view;

    [ViewArgument]
    public Argument argument;

    [ViewOpened]
    public void OnViewOpened()
    {
        string arg1 = argument.Get<string>(ArgumentKey.Arg1);
    }
}
```

# Reflection
Another important feature of Gonity is the use of Reflection when resolving injected dependencies and linking view with mediator. `ReflectionUtils` comes with several static method that could be used for your own custom metadata tags:
```c# 
public static FieldInfo GetCustomAttributeField<T>(Type type)
```
```c# 
public static List<FieldInfo> GetCustomAttributeFields<T>(Type type)
```
```c# 
public static MethodInfo GetCustomAttributeMethod<T>(Type type)
```

Here is an example of use in MediatorMap, using reflection, a `[ViewElement]` gets populated.

```c#
namespace Gonity
{
    public class MediatorMap : IMediatorMap
    {
        public void Map<T>(object viewKey)
        {
            Type mediatorType = typeof(T);
            FieldInfo viewField = ReflectionUtils.GetCustomAttributeField<ViewElement>(mediatorType);
            ...
        }
    }

    public class ViewElement : Attribute { }
    public class ViewOpened : Attribute { }
    public class ViewClosed : Attribute { }
    public class ViewArgument : Attribute { }
}
```