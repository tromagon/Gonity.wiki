# Why using ECS?
Entity Component System has been widely used in game development in the past decade. If you're not entirely familiar with this design pattern, I would recommend the following set of articles describing its principles and what led to it:

[Entity Systems are the future of MMOG development](http://t-machine.org/index.php/2007/09/03/entity-systems-are-the-future-of-mmog-development-part-1/)

[The truth behind Inversion of Control](http://www.sebaslab.com/the-truth-behind-inversion-of-control-part-i-dependency-injection/)

[Inversion of Control with Unity](http://www.sebaslab.com/ioc-container-unity-part-1/)

# ECS in Gonity
There are many implementations of ECS out there, and even though Unity is coming up with their own version (or already did at the time you are reading this), Gonity ECS might bring some fresh ideas on the table that you could use for your own game project.

Developing this version was done with several concepts in mind listed as followed:
* Entities can potentially have 0 or n Components added to them. One Component should be owned only by one single entity.
* Components can be added and removed from Entities at runtime.
* Components can contain references to other Entities.
* Possibility to listen through callbacks when referenced Entities are added or removed from Components.
* Systems should not be tied to specific components at compile time.
* Components are not Monobehaviour but can hold reference to them.
* Entities are not Unity GameObject.
* Systems should not hold any variable representing the state of the game, Components do.

# Getting Started
In a nutshell, all Entities are stored and accessed through an EntityDatabase object, then Components can get added, removed or accessed from Entities. Systems then holds business logic and are in charge of querying the database Components or Entities by Component type. Systems gets added to a SystemMap object that will call their ``Update`` or ``LateUpdate`` function to get running.

Here is a basic structured example:

```c#
public class Example : MonoBehaviour
{
    private SystemMap _systemMap;

    private void Awake()
    {
        IEntityDatabase entityDatabase = new EntityDatabase();

        _systemMap = new SystemMap(entityDatabase);
        _systemMap.Add(new SomeSystem());

        Entity entity = entityDatabase.CreateEntity();

        SomeComponent someComponent = entity.AddComponent<SomeComponent>();
        someComponent.someVariable = 100;
    }

    private void Update()
    {
        _systemMap.Update();
    }

    private void LateUpdate()
    {
        _systemMap.LateUpdate();
    }
}

public class SomeComponent : ECSComponent
{
    public int someVariable;
}

public class SomeSystem : ECSSystem, IUpdate, ILateUpdate
{
    public void Update()
    {
        ListReadOnly<SomeComponent> someComponentList = entityDatabase.QueryTypes<SomeComponent>();
        for (int i = 0; i < someComponentList.Count; ++i)
        {
            SomeComponent someComponent = someComponentList[i];
            Debug.Log(someComponent.someVariable);
        }
    }

    public void LateUpdate()
    {
        ListReadOnly<SomeComponent> someComponentList = entityDatabase.QueryTypes<SomeComponent>();
        /// process any late update instructions here
    }
}
```

Alternatively, Tags (in a form of Enum) can also be added onto an entity, and used to fetch entities from the database.

```c#
public enum Tag
{
    SomeTag,
    AnotherTag
}

Entity entity = entityDatabase.CreateEntity();
entity.AddTag(Tag.SomeTag);
entity.AddTag(Tag.AnotherTag);

ListReadOnly<Entity> entities = entityDatabase.QueryEntities(Tag.SomeTag);

```
When fetching a component from the database, it is possible to access the entity owner of this component

```c#
SomeComponent someComponent = someComponentList[i];
someComponent.entity.AddComponent<AnotherComponent>();
```

Entities simply gets destroyed using entityDatabase.DestroyEntity(entity). All components owned by this entity are automatically removed. 

Note: When iterating through a ListReadOnly of components or entities, and calling ``DestroyEntity`` or ``RemoveComponent`` it is important to keep the integrity of the iteration intact by iterating in reverse from the end of the list.

```c#
ListReadOnly<SomeComponent> someComponentList = entityDatabase.QueryTypes<SomeComponent>();
for (int i = someComponentList.Count - 1; i >= 0; --i)
{
    SomeComponent someComponent = someComponentList[i];
    someComponent.entity.RemoveComponent<SomeComponent>();
}
```


# Referenced Entities

One advantage of Gonity ECS is the possibility to reference another entity in the game through a component. There are two ways to do so: 
* by using ECSComponentList, and adding, inserting, or removing reference entities as typically done with a normal List collection.
* by using ECSComponentMap, and adding, or removing referenced entities by using an Enum as a key to identify them.

Here is an example using ECSComponentList for an Inventory defined as one entity, containing several items all represented by an entity as well:

```c#
public class InventoryExample 
{
    public InventoryExample()
    {
        IEntityDatabase entityDatabase = new EntityDatabase();
        Entity entity = entityDatabase.CreateEntity();

        InventoryComponentList inventoryComponentList = entity.AddComponent<InventoryComponentList>();
        for (int i = 0; i < 4; ++i)
        {
            inventoryComponentList.Add(CreateItem(entityDatabase, "item_" + i));
        }

        for (int i = 0; i < inventoryComponentList.Count; ++i)
        {
            Entity itemEntity = inventoryComponentList[i];
            ItemComponent itemComponent = itemEntity.GetComponent<ItemComponent>();

            Debug.Log(itemComponent.itemName);
        }

        // output:
        // item_0
        // item_1
        // item_2
        // item_3
    }

    private Entity CreateItem(IEntityDatabase entityDatabase, string itemName)
    {
        Entity entity = entityDatabase.CreateEntity();
        entity.AddComponent<ItemComponent>().itemName = itemName;
        return entity;
    }
}

public class InventoryComponentList : ECSComponentList {}

public class ItemComponent : ECSComponent
{
    public string itemName;
}

```

Here is a second example using an ECSComponentMap, in the context of a player shooting a projectile. The projectile is an entity on its own. When the projectile hit, it might be interesting to know the provenance of the shot.

```c#
public class ProjectileExample
{
    public ProjectileExample()
    {
        IEntityDatabase entityDatabase = new EntityDatabase();

        Entity playerEntity = entityDatabase.CreateEntity();

        Entity projectileEntity = entityDatabase.CreateEntity();
        ProjectileComponent projectileComponent = projectileEntity.AddComponent<ProjectileComponent>();

        projectileComponent.Add(ProjectileKey.Owner, playerEntity);
    }
}

public enum ProjectileKey
{
    Owner
}

public class ProjectileComponent : ECSComponentMap
{
}

```

When a reference entity gets destroyed, ECSComponentList and ECSComponentMap gets automatically updated accordingly by removing their own reference in their respective list. There's no need to remove references manually when this occurs.

On the top of this it is possible to listen through callbacks when an entity has been added or removed:

```c#
InventoryComponentList inventoryComponentList = entity.AddComponent<InventoryComponentList>();
inventoryComponentList.onAdd.Add(OnItemAdded);
inventoryComponentList.onRemove.Add(OnItemRemoved);

private void OnItemAdded(Entity entity)
{
    // a new item entity has been added
}

private void OnItemRemoved(Entity entity)
{
    // item entity has been removed
}

```

Same applies for ECSComponentMap by listening for the addition or removal of an entity on a particular key

```c#
ProjectileComponent projectileComponent = projectileEntity.AddComponent<ProjectileComponent>();
projectileComponent.onAdd(ProjectileKey.Owner).Add(OnOwnerAdded);
projectileComponent.onRemove(ProjectileKey.Owner).Add(OnOwnerRemoved);

private void OnOwnerAdded(Entity entity)
{
}

private void OnOwnerRemoved(Entity entity)
{
}

```
If a ECSComponentList or ECSComponentMap is removed from an entity, all callbacks are cleared automatically internally.
