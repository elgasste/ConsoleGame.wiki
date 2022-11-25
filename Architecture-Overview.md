# What Is This Code?

The overall goal of this architecture is to try to separate concerns between game data, input, and rendering. The idea is to be abstract enough that the whole project could be ported to some other platform, or large portions of the structure could change (for example, rendering to something other than the console, or reading input from something other than the keyboard) without much refactoring.

In order to be as abstract as possible, there's heavy use of interface (purely virtual) classes, as well as trying to place all platform-specific code into wrapper classes. In addition to this, I've gone to great lengths to make most things unit-testable by having most classes keep interfaces as member variables instead of creating concrete objects on the fly. There's also heavy use of `shared_ptr` for simplicity and to avoid memory leaks.

With that in mind, next I'll explain the seven primary sections of the code:

1) [Setup and Config Objects](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#setup-and-config-objects)
2) [Game Objects, Providers, Commands, and State](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#game-objects-providers-commands-and-state)
3) [The Game Loop](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#the-game-loop)
4) [Input Handling](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#input-handling)
5) [Rendering](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#rendering)
6) [Events](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#events)
7) [Unit Testing](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#unit-testing)

## Setup and Config Objects

### Setup

Currently `ConsoleGame.cpp` is the entry point for the application, and is also the place where all concrete classes are created. Think of it as a builder that constructs everything, then says "go". I think eventually it would be better to have some other dedicated object that handles all the data generation, especially if it ends up being stored in files, but for now it's all handled in `ConsoleGame.cpp`. This is also why this file is one of the few that hasn't been unit-tested.

### Config Objects

Any game settings should be stored in these files, rather than being hard-coded in individual classes. For example, it might be tempting to have a `#define SCREEN_WIDTH 120` in some renderer header file, but it's much more consistent to have all that type of data come from config objects. Some important things about config objects:

- They are data classes, meaning they contain no logic, and have no corresponding cpp files.
- They are all linked like a tree, with `GameConfig` being the root.
- They should not contain any state-based information, only configuration settings

Currently all config objects are created in `ConsoleGame.cpp`, but as stated above, it would be nice if they were eventually loaded from config files. The config objects available right now are:

- `KeyboardInputConfig`: stores key bindings, key code names, and button names.
- `ConsoleRenderConfig`: stores console dimensions, default console colors, and other renderer settings.
- `ArenaConfig`: stores the game "arena" dimensions as purely virtual units, as well as the default start position of the player.
- `PlayerConfig`: stores the player's velocity information and default direction.
- `GameConfig`: stores game data settings (such as frames per second, default player settings, etc), and has pointers to input and render config objects.

Note that `GameConfig`'s pointers to the input and render config objects are pointers to interface classes, this is because in the future you may want to set up some other types of input and/or render objects, like `PlayStationControllerInput` or `OpenGLRenderConfig`, which would surely have totally different settings.

## Game Objects, Providers, Commands, and State

### Game Objects

These are the "data model" classes, which store information about anything pertaining to the current state of the game, such as the player's position inside the game world, how fast they're moving on the X-plane, where enemies are located, and so on. Some important things about game objects:

- They should know all the rules about how their own data works, such as how fast a player can move, how much health an enemy has, etc.
- They are COMPLETELY in charge of updating their own data. No other external object (like a renderer) should be able to directly change a game object's data (see the Commands section below for more details).
- They should know nothing at all about rendering. They don't care how they're rendered, they only exist to keep track of the data model.
- Anything that wants to know information about them should use a provider (see the [Providers](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#providers) section below)

As a starting point, the `Game` and `Player` classes are the game data objects. `Game` keeps track of the player's X and Y position in the arena, and `Player` keeps track of the player's velocity information and direction. Note that `Game` can call methods on `Player` without using a provider, this is because I intended to allow data objects to do this to each other, but no external classes should be allowed to do this.

### Providers

As stated in the [previous section](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#game-objects), if anything outside of a game object wants to know information about game data, it should use a provider interface. This is for two primary reasons:

1) Privacy: providers should have a "look but don't touch" policy; you can see the data, but you're not allowed to change it.
2) Readability: each provider should have a very clear purpose. While `Game` might have a LOT of information not relevant to enemies, an `IEnemyInfoProvider` very clearly has information ONLY relevant to enemies.

As a starting point, the only provider interfaces is `IGameInfoProvider`, but it would be simple enough to break this out into other providers, such as `IPlayerInfoProvider`, `IArenaInfoProvider`, etc.

### Commands

The previous two sections probably begged the question: how do you update game objects if you're not allowed to change their data externally? The answer is via `GameCommand` and `IGameCommandExecutor`. The former is an enum with values such as `Start`, `Quit`, or even `PushPlayer`, and the latter contains a function called `ExecuteCommand` which can optionally receive arguments with extra instructions.

Certain game objects should implement `IGameCommandExecutor` and decide which commands to handle, and how to update the game data. For example, currently there is a command `GameCommand::PushPlayer`, which is used as such:

1) An input handler (see the [Input Handling](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#input-handling) section below for more details) detects that the "Left" button has been pressed.
2) The input handler has an instance of `IGameCommandExecutor`, on which it calls `ExecuteCommand( GameCommand::PushPlayer, shared_ptr<GameCommandArgs>( new PushPlayerCommandArgs( Direction::Left ) ) );`.
3) `Game` receives the command, and calls `_player->Push()` with the direction in the command args.

Other game objects could also respond to this same command if they wished, for example some kind of `EnemyAI` class might pick up the `PushPlayer` command, and start chasing the player in whatever direction they're trying to go.

The main point is that the data model for the game should only be updated by game objects via commands, and nothing external.

### State

The `GameState` object is worth mentioning on top of all other game data because it's very important when it comes to input handling and rendering. The game state is intended to define which "mode" of the game you're currently in, so as you're playing the game you might see the state go through changes like this:

`Startup` -> `TitleScreen` -> `PlayerSelect` -> `PlayingStage` -> `StageOver` -> `PlayingStage` -> `GameOver`

Just like other game objects, the game state should only be changed by game commands. For example, currently there is a `Start` command that the `Game` class responds to by changing the game state from `Startup` to `Playing`.

See the [Input Handling](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#input-handling) and [Rendering](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#rendering) sections below for more information about game state.

## The Game Loop

Since this is a console game, you might think it waits for you to type commands and press enter, but not so much! Unlike other console apps, this game works much the same as any other, with a game loop and a target FPS.

The game's target FPS currently resides in the `GameConfig` object, and is set to 60 fps as a starting point. The game loop itself resides in the `GameRunner` class, and is responsible for starting the game clock, handling all the top-level responsibilities for every frame, and exiting the loop as well as stopping the game clock when it's time to exit. That means the goal of this class is to do this 60 times every second:

1) Tell the clock to start the timer
2) Handle input from the user
3) Call `RunFrame()` on the Game object
4) Render the game
5) Tell the clock to wait until the frame is over

If everything is working properly, steps 2 through 4 will finish very quickly, meaning step 5 will sleep until the frame is over. However, sometimes steps 2 through 4 take extra long, meaning we've inadvertently dipped below the target frame rate and step 5 doesn't have to sleep at all. This is called a "lag frame", and should be avoided whenever possible. The total lag frame count can be retrieved from the `GameClock` object (see the Diagnostics section of Input Handling below for more details), so it's a good idea to keep an eye on this number to see if the game should be optimized or the target FPS should be lowered.

A lot of games have all sorts of logic that is dependent on a very specific frame rate, but I've always believed it's a better practice to allow your target frame rate to be fluid, so you could change it at-will without having to change any other code. Just something to bear in mind, as I've tried to set up this project to pave the way for that kind of fluidity.

## Input Handling

### Game Buttons

In the interest of abstraction, I've set up an enum called `GameButton`, which defines generic buttons you might find on a game controller, like "A", "B", "L1", "R1", the direction buttons, and so forth. The point of this is to allow binding any input source to these button values, so input could potentially come from anywhere and be mapped to these abstract buttons. This means any input handling should use `GameButton` instead of specific sources, like keyboards or controllers.

### Input Reading

This portion of the game code is surprisingly tricky. Since we're working with a frame-based sequential system (see [The Game Loop](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#the-game-loop) section above for more details), it's not quite as simple as asking "is the A button down?" on any given frame. What if the A button was down on the last frame too, and you don't care about it anymore? What if multiple keys are mapped to the same `GameButton`, and they're all down at the same time?

The `IGameInputReader` interface should encapsulate all of that functionality, and its primary methods should work as such:

- `ReadInput`: checks the current state of all the button mappings and sets flags for each one.
- `IsButtonDown`: if a button is currently down, this should be true.
- `WasButtonPressed`: if a button was pressed on THIS frame, this should be true. That means if this same button is still down on the NEXT frame, this will be false on the next frame.

It's important to note that a button being "pressed" does not mean that it's currently down. `WasButtonPressed` should only be true on the exact frame that it was first pressed, and it's very useful to differentiate between the two. For example, let's say the ESC key both opens a menu and closes that same menu. Using only `IsButtonDown` would open the menu and close it on the very next frame if the ESC key is still down, whereas `WasButtonPressed` will open the menu and keep it open until you let go of the ESC key and press it again.

### Top-Level Input Handler

As stated above in the [The Game Loop](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#the-game-loop) section, there is a general call to the `GameInputHandler::HandleInput()` function just before rendering the game. `GameInputHandler` is the top-level handler for all input, and it has three tasks:

1) Read user input from `IInputHandler`
2) Raise a `ToggleDiagnostics` event if the Diagnostics button was pressed
3) Handle user input for the current game state

It's important to read input from `IInputHandler` only once per frame, so step 1 takes care of that. The Diagnostics button is a special case that should also only be handled in this class, since you should always be able to toggle diagnostics regardless of the game state, so step 2 handles it. Beyond those two tasks, the top-level input handler should allow game state input handlers to actually update game data.

### Game State Input Handlers

As stated in the [Top-Level Input Handler](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#top-level-input-handler) section, now that user input has been read into `IInputHandler`, these sub-handlers should read the current state of user input and update the game data accordingly. `GameInputHandler` contains a map of these to specific game states, and it expects that one exists for whatever the current game state is.

As a starting point, I've added two game state handler classes:

- StartupStateInputHandler: pressing any button executes a `Start` command
- PlayingStateInputHandler: pressing the "A" button executes a `Quit` command, and arrow buttons execute `MovePlayer` commands

As more game states are added, their respective input handlers should be added with the `GameInputHandler::AddInputHandlerForGameState()` function.

## Rendering

### Top-Level Renderer

Just like the [Top-Level Input Handler](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#top-level-input-handler), there is a general call to the `GameRenderer::Render()` function after reading user input. `GameRenderer` is the top-level renderer, and it has four tasks:

1) Clearing the screen buffer
2) Rendering the current game state
3) Rendering diagnostics if they're toggled on
4) Flipping the screen buffer

It's important that steps 2 and 3 stay in this order, since diagnostics should always appear on top of everything. "Flipping the screen buffer" simply means telling the screen drawer to render all of its data to the screen (aka "blit").

### Game State Renderers

Just like [Game State Input Handlers](https://github.com/elgasste/ConsoleGame/wiki/Architecture-Overview#game-state-input-handlers), these sub-renderers should draw the game based on its state. `GameRenderer` contains a map of these to specific game states, and it expects that one exists for whatever the current game state is.

As a starting point, I've added two game state renderer classes:

- StartupStateConsoleRenderer: shows a big list of buttons and their respective keys, as well as how to start the game.
- PlayingStateConsoleRenderer: shows an "arena" with the player starting in the middle, as well as how to move the player.
   - Note that when the arena is drawn, the arena's virtual width and height are translated to actual console "pixels", allowing us the ability to change the arena's virtual dimensions without affecting the renderer.

As more game states are added, their respective renderers should be added with the `GameRenderer::AddRendererForGameState()` function.

## Events

### Event Aggregator

I stole this name from the C# Prism library, because I thought it made a lot of sense to use it here. The `GameEventAggregator` class allows any object to register itself as a handler for any given `GameEvent`. `GameEvent` is entirely different than `GameCommand`, and here's how:

- `GameCommand` is tied to objects and events inside the game world, but has no notion of how the game engine runs.
   - Example: If you want to move the player, execute a `PushPlayer` command, and the player might move inside the world of the game.
- `GameEvent` is meant communicate changes in the engine itself, and has no notion of the game world.
   - Example: If you want to show the diagnostics view, raise a `ToggleDiagnostics` event, which the renderer will pick up and overlay the diagnostics view.

This makes certain things easier, like cleaning up objects during shutdown. Currently when a `Shutdown` event is raised through the event aggregator, `GameRenderer::HandleShutDown` is recognized as a registered handler, so it's called and the screen buffer is cleaned up before closing.

## Unit Testing

This project uses the [Google Test Framework](http://google.github.io/googletest/). Honestly, there's too much information about it to put in here, so I'll just point out some of the ways I'm specifically using the framework:

- The test project is called "ConsoleGameTests", and I had to jump through some hoops to make sure it keeps a strict "look but don't touch" policy with the "ConsoleGame" project.
   - This involved adding a pre-link build step where all `.obj` files from ConsoleGame are compiled into a `.lib` file in ConsoleGameTest's output folder.
- I like test fixtures, so pretty much everything is taking advantage of the `SetUp()` function and uses `TEST_F`.
- I hate the stupid warnings when a mock object is called without an `EXPECT`, so I try to use `NiceMock` absolutely everywhere. By default mock objects are `NaggyMock`s and I have NO IDEA why (it even says in their documentation that this might change at some point).
- Every time I make an interface class, I make an accompanying mock class, under the "mocks" filter in the "ConsoleGameTests".

Although I've tried pretty hard to test All The Things, there are a few notable exceptions:

- `ConsoleGame.cpp`: This is the file that creates all the actual instances of everything, so unless someone wants to try out some serious integration testing, I'd stay away from this one.
- `StartupStateConsoleRenderer`: It seems weird to run this through a bunch of GTests, especially at the starting point when it's going to be changing immediately anyway.
- `PlayingStateConsoleRenderer`: Same here, but even more so, since it involves all kinds of objects like player sprites that will definitely be going through countless changes.

Note that I'm no expert in Google Test or even C++ unit testing in general, so if something doesn't look right in here it probably isn't.

## Expansion Ideas

I have a lot of ideas that I didn't quite get around to implementing in this first pass, and I might address some of them in the future, but meanwhile it could be a fun exercise to try one of them!

- Set up a sound system for music and/or effects. To keep with the whole console theme, it might be fun to try using `Beep()` for this.
   - This could also be a fun experiment with threading, because `Beep()` is synchronous.
- Set up some kind of string table for localization.
- Create a Save/Load framework for saving the game data to a file and loading it later on.
- Allow changing config data on the fly (maybe via an options menu?), and raise a `ConfigChanged` event after saving the changes.
- Related to that, load config data from a file, and save any changes as they happen.
- Create an entirely different renderer that can draw actual graphics.
- Set up a gamepad adapter to map gamepad buttons to `GameButton`s.
- Implement some kind of dependency injection (this one sounds pretty difficult).