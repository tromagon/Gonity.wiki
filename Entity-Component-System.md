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

# Getting Started
In a nutshell, all Entities are stored and accessed through an EntityDatabase object, then Components can get added, removed or accessed to Entities. Systems then holds the logic and are in charge of querying entities by Components, or by Tag (Enum) and modify their properties.

```c#
public class Example 
{
	public Example() 
	{
		EntityDatabase entityDatabase = new EntityDatabase();
		Entity myEntity = entityDatabase.CreateEntity();
		
		
	}
}



```


# Examples
# Readings
