# Initization
The engine first reads and checks the configuration information from "the_engine_config.json" and then initializes the subsystems:

## LuaRuntime
The Lua Runtime is the first subsystem to be initialized. It is used to control the logic of user projects, as well as to provide various classes that can be used by the lua scripts.

The pre-initialization script (located in "the_engine/data/lua/preInit.lua") is run as soon as it is initialized.

## RenderManager
The Render Manager controls what is displayed.

A window will be created when the render manager initialize, then it reads the placeholder texture from "the_engine/assets/textures/misc/placeholder.png" and the default font from "the_engine/assets/fonts/default.ttf".

## SoundManager
The Sound Manager controls music and sound effects.

After that, the Lua runtime runs the post-initialization script (located in "the_engine/data/lua/postInit.lua"), loads "data/lua/main.lua" from the user project folder and runs the `prepare()` function.

The engine will enter the main loop automatically after the initialization is complete.

# Main loop
The general logic of the main loop is:
- Update the location, size and other information of the window, because the user may go to operate the window directly without going through the program, so as to avoid the window information in the program and the real window information being out of sync.
- Run the `tick()` function in Lua runtime.
- Update the window content.
- If there's no stop signal, run again from start.

We call such a loop as a **tick**. By default, there will be 60 ticks a second (can be configured in "the_engine_config.json"), which means that the tick logics has 1/60 second (roughly 16.6 ms) to execute, and if overloaded, you will feel the graphics and program lagging.

# Shut down
This is the engine's normal shutdown process, which is triggered either by clicking the window's close button or by executing `Engine.stop()` in the Lua script.

If the program encounters an unexpected problem (either in the Lua script or in the engine itself), it will simply crash without doing any other thing.

The general logic of the shut down process is:
- Exit the main loop. If the current tick has code left to execute, exit after the execution is complete.
- Call the `cleanup()` function in the Lua runtime.
- Shut down the sound manager.
- Shut down the render manager.
- Exit the program.
