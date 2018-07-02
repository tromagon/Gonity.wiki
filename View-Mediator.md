# Overview
Gonity comes with several tools to realise View Mediator pattern in your project. This is particularly useful for implementing user interfaces. 

A View can be defined as an object that represents and contain visual elements to display on screen (Buttons, Images, Text, ...). A View in general doesn't contain any logic.

A Mediator is an object that gets automatically created when the view is instantiated. Mediator subscribes to elements in the View, and controls its elements. It also contains all its business logic, and is in charge of communicating with the rest of the application.

# Usage
This implementation comes with two main objects: `ViewFactory` and `MediatorMap`
The first one takes care of registering all View types in the game. The second one ensures the link between a particular key and a Mediator type. These two objects work in coordination using reflection.

Let's take an example: we have a health bar displayed on the top of the screen, that contains an Image that scales horizontally depending on the level of energy, and a Text with the actual HP value.

```c#
public class ViewMediatorExample : MonoBehaviour
{
    public GameObject healthBarPrefab;

    public ViewMediatorExample()
    {
        ViewFactory viewFactory = new ViewFactory();
        IMediatorMap mediatorMap = new MediatorMap(viewFactory);

        viewFactory.Register(healthBarPrefab.GetComponent<HealthBarView>());
        mediatorMap.Map<HealthBarMediator>(ViewKey.HealthBar);

        mediatorMap.Open(ViewKey.HealthBar);
    }
}

public enum ViewKey
{
    HealthBar
}

public class HealthBarView : MonoBehaviour
{
    public Image barImage;
    public Text healthText;
}

public class HealthBarMediator
{
    [ViewElement]
    public HealthBarView view;

    [ViewOpened]
    public void OnViewOpened()
    {
        view.healthText.text = "100";
        view.barImage.transform.localScale = new Vector2(1, 1);
    }

    [ViewClosed]
    public void OnViewClosed()
    {
        // any instructions for when this view is closed
    }
}
```

Under the hood, what happens is that when a Mediator gets registered it will look for a mandatory metadata tag [ViewElement] that must be typed to the respective view it needs to subscribe to. This view is then identified with a key (identified as Enum in the example, but it can also be a `ScriptableObject` instead).

When `mediatorMap.Open(viewKey)` is called, it will look up in the view factory the requested view type, so it's important that the two matches correctly when declaring `ViewElement` in the Mediator and when registering the type in the factory.

Two more optional tag can be specified: `ViewOpened` which is the method that is called when the view is opened, ideal for initializing the state of the view, and `ViewClosed` when extra instructions are required for closing the view.

# Using the Injector
A MediatorMap can also be initialized with an [Injector](https://github.com/tromagon/gonity/wiki/Dependency-Injection). This means that any mediator that gets instantiated will solve their own dependencies automatically.

Reusing our previous example:

```c#
public class HealthModel
{
    public int health = 100;
}

public class ViewMediatorExample : MonoBehaviour
{
    public GameObject healthBarPrefab;

    public ViewMediatorExample()
    {
        IInjector injector = new Injector();
        injector.Inject(new HealthModel());

        ViewFactory viewFactory = new ViewFactory();
        IMediatorMap mediatorMap = new MediatorMap(viewFactory, injector);

        viewFactory.Register(healthBarPrefab.GetComponent<HealthBarView>());
        mediatorMap.Map<HealthBarMediator>(ViewKey.HealthBar);

        mediatorMap.Open(ViewKey.HealthBar);
    }
}

public class HealthBarMediator
{
    [ViewElement]
    public HealthBarView view;

    [Injected]
    public HealthModel healthModel;

    [ViewOpened]
    public void OnViewOpened()
    {
        view.healthText.text = healthModel.health.ToString();
    }
}
```

# Updating View Every Frame
There are some cases in a game where it's necessary to update a view at every frame, for instance when a countdown, or a timer is required. For that, there are no specific solution that comes with MediatorMap. The purpose of MediatorMap is to strictly link Views, and Mediators together, not to actually run any logic.

It is important to let developers choose their own way of `Update`, and can be done through many ways. With this in mind, Gonity comes with an Updater object, in which any Update method can be added or removed from.  Here is one method to do so by using this object along with the injector.

```c#
public class CountdownExample : MonoBehaviour
{
    public GameObject countdownPrefab;

    private TimeModel _timeModel;
    private Updater _updater;

    private void Awake()
    {
        _updater = new Updater();
        _timeModel = new TimeModel();

        IInjector injector = new Injector();
        injector.Inject<IUpdate>(_updater);
        injector.Inject(_timeModel);

        ViewFactory viewFactory = new ViewFactory();
        IMediatorMap mediatorMap = new MediatorMap(viewFactory, injector);

        viewFactory.Register(countdownPrefab.GetComponent<CountdownView>());
        mediatorMap.Map<CountdownMediator>(ViewKey.Countdown);

        mediatorMap.Open(ViewKey.Countdown);
    }

    private void Update()
    {
        _timeModel.time -= Time.deltaTime;
        _updater.Update();
    }
}

public enum ViewKey
{
    Countdown
}

public class CountdownView : MonoBehaviour
{
    public Text countdownText;
}

public class CountdownMediator
{
    [ViewElement]
    public CountdownView view;

    [Injected]
    public IUpdater updater;

    [Injected]
    public TimeModel timerModel;

    [ViewOpened]
    public void OnViewOpened()
    {
        updater.RunUpdate(Update);
    }

    [ViewClosed]
    public void OnViewClosed()
    {
        updater.StopUpdate(Update);
    }

    private void Update()
    {
        view.countdownText.text = timerModel.time.ToString();
    }
}

public class TimeModel
{
    public float time = 20000;
}
```