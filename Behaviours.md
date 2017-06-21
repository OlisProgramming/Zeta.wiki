# Behaviours
Behaviours are the core of Zeta, but first we must take a sidestep to see why and how they are used. Levels are designed by drawing up a backdrop of tiles, then objects are added on top. These objects have _no_ inherent behaviour or functionality; they simply sit in memory doing nothing. Each object has a list (specifically, a `std::vector`) of behaviours, each of which define an action to undertake according to certain events. Every frame, for instance, every single registered behaviour has its `render` function called, and different actions will happen depending on which behaviour has been used.

## Custom Behaviours
To create a behaviour, you must create a subclass of `zeta::entity::Behaviour` with public inheritance. You must also call the macro `ZETA_BEHAVIOUR_CLASS_BODY` with the class name as its parameter (_not_ as a string). This macro defines a function with the signature `static [className]* generate(zeta::entity::Entity* parent, const std::vector<std::string>& params)`. You must implement this function in a corresponding `.cpp` file, otherwise errors will be produced. This function must return a pointer to a new behaviour of this class. The second parameter to this function is the value of the Tiled property it is created from, split by whitespace.

## Events
There are nine events that behaviours can 'detect'. It is quite likely that in the future, more will be added (e.g. level change). Here are the signatures and descriptions (copied from `behaviour.h`):

```c++
// All initial level objects are defined to exist during these events.
// Extra 'supplement' objects should be created during preInit,
// so that every single object exists once init is called.
virtual void  preInit() {}
virtual void     init() {}
virtual void postInit() {}

// These functions are defined to be called at a rate of 60Hz.
// ALL code (apart from draw calls) that needs to be repeated
// every frame should be done here.
virtual void  preTick() {}
virtual void     tick() {}
virtual void postTick() {}

// These functions are defined to be called as fast as possible (could be above or below 60Hz).
// ONLY DRAW code that needs to be repeated
// every frame should be done here (the rest can go in tick())
// The renderer is passed to these functions and is not stored globally
// because otherwise init and tick could actually render things.
virtual void  preRender(Renderer& renderer) {}
virtual void     render(Renderer& renderer) {}
virtual void postRender(Renderer& renderer) {}
```

## Example
Here is an example behaviour called `ImmediateWarpBehaviour`, which will warp to another level as soon as possible - on the next tick. Header includes etc. have been omitted for conciseness.

Header file:
```c++
class ImmediateWarpBehaviour : public Behaviour {

private:
	std::string m_levelName;

public:
	ZETA_BEHAVIOUR_CLASS_BODY(ImmediateWarpBehaviour)
	ImmediateWarpBehaviour(Entity* parent, const std::string& levelName);
	void tick() override;
};
```

Class file:
```cpp
ImmediateWarpBehaviour* ImmediateWarpBehaviour::generate(Entity* parent, const std::vector<std::string>& params) {
	return new ImmediateWarpBehaviour(parent, params[0]);
}

ImmediateWarpBehaviour::ImmediateWarpBehaviour(Entity* parent, const std::string& levelName) : m_levelName(levelName), Behaviour(parent) {}

void ImmediateWarpBehaviour::tick() override  {
	game::Game::inst->changeLevel(m_levelName);
}
```