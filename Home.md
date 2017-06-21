# Welcome to the Zeta wiki!
These pages document the features in the Zeta engine, aiming to make the engine easier to use.

# Get Started
Create an `int main(int argc, char* argv[])` method, or similar, to define the entry point for Zeta. First, create a `zeta::game::Game` instance, which will initialise OpenGL and all other libraries. Then, use the `ZETA_BEHAVIOUR_REGISTER` macro (defined in the `/entity/behaviour_factory.h` file) to register all of your custom behaviours (more on this later). Finally, call `run()` on the game, passing in the _unqualified_ map name (`map` as opposed to `../res/maps/map.tmx`).

```c++
int main(int argc, char* argv[]) {

	zeta::game::Game game("Zeta Engine", 800, 600);
	
	// Register all custom behaviours
	ZETA_BEHAVIOUR_REGISTER(ImmediateWarpBehaviour);

	game.run("test");
	return 0;
}
```