# Overview
Dependency Injection is a great way to realise the Single Responsibility Principle, and to manage dependencies between objects. The purpose of this page is not about explaining why you should use Dependency Injection in your project but more about how to use this current implementation of it.

If you are not familiar with this concept please refer to the following articles:

[Dependency injection - Wikipedia](https://en.wikipedia.org/wiki/Dependency_injection)

[Inversion of Control Containers and the Dependency Injection pattern](https://www.martinfowler.com/articles/injection.html)

# Getting Started
The very first thing is to declare an Injector object that will hold all the dependencies for the project.

Here is a typical way to use injection in your project:

```c#
public class InjectorExample 
{
    public InjectorExample()
    {
        IInjector injector = new Injector();

        World world = new World();
        injector.Inject(world);
        injector.Inject(new WorldFactory());

        world.BuildWorld();
    }
}

public class WorldFactory
{
    public Mountain CreateMountain()
    {
        return new Mountain();
    }
}

public class Mountain {}

public class World
{
    [Injected]
    public WorldFactory worldFactory;

    public void BuildWorld()
    {
        worldFactory.CreateMountain();
    }
}
```
When an object is added to the injector, dependencies are resolved by using the metadata ``[Injected]``. If the dependency is not yet injected, it will wait util that one is. Of course, calling ``BuildWorld`` before that happens will cause an error of ``worldFactory object undefined``. This is why in a typical project, all dependencies are first instantiated and passed to the injector before calling any further instructions.

Another way to use the injector is to inject dependencies by forcing resolution to a specific interface. This can be useful to inject platform specific implementations or to mock dependencies for unit test purpose. 

```c#
public class PlatformSpecificExample 
{
    public PlatformSpecificExample()
    {
        IInjector injector = new Injector();

        Client client = new Client();
        injector.Inject(client);

#if UNITY_ANDROID
        injector.Inject<IService>(new AndroidService());
#elif UNITY_STANDALONE
        injector.Inject<IService>(new StandaloneService());
#endif

        client.CallService();
    }
}

public interface IService
{
    void Call();
}

public class AndroidService : IService
{
    public void Call()
    {
    }
}

public class StandaloneService : IService
{
    public void Call()
    {
    }
}

public class Client
{
    [Injected]
    public IService service;

    public void CallService()
    {
        service.Call();
    }
}
```


# Example