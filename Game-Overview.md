# Robustness 101

**Space Station 14** (_SS14_) is a recreation of **Space Station 13** (_SS13_), a roleplaying game known for its incredible depth and complexity. Originally SS13 was built around an atmospheric simulator. Over time, different "branches" of SS13 developed as one team copied code from another, each introducing variations as the cycle repeats. The creation of a new variation of SS13 is called a "fork". Since this model is deeply ingrained in the culture of SS13, SS14 is structured around the expectation that this forking family tree of sub-games will continue.

As such, the game system is split in to two parts:
- `Robust`, aka the [RobustToolbox](https://github.com/space-wizards/RobustToolbox) engine
- `Content`, better known as [Space Station 14](https://github.com/space-wizards/space-station-14) (_SS14_).

`Robust` is a low-level, opinionated game engine that only contains code that we expect will be used across different forks, like physics, rendering, network code, basic administration, and security features.

`Content` makes up the bulk of the game, including things like clothing, atmospheric simulation, individual items, player interactions, etc.

The [launcher](https://github.com/space-wizards/SS14.Launcher) is capable of loading any game `Content` based on mainline versions of `Robust` (provided they follow some security rules).

## Implementation

`Robust`-based games follow the [ECS](https://en.wikipedia.org/wiki/Entity_component_system) and [Observer](https://en.wikipedia.org/wiki/Observer_pattern) models.

### ECS
| Entity             | Component                       | System                            | Events             |
|--------------------|---------------------------------|-----------------------------------|-----------|
| A thing            | A set of facts about a thing    | Something that happens to a thing | An alert that something has happened |
| Has **Components** →|← Belongs to an **Entity**        |                                    |
|                    | Acted upon by **Systems**      → | ← Acts on **Components**            |
|                    |                                 | Subscribes to, and publishes **Events** → | ← Connects **Systems** to each other |

An **Entity** is nothing more than a collection of **Components**. **Components** are only data about an **Entity**. Finally, to make things happen, **Systems** communicate via **Events** and make their changes to **Components**.

### IoC

It is impractical to pass around all the data a function or system could need via parameters or context objects due to the extensively interconnected nature of the in-game systems. Instead, systems and functions can request access to other parts of the game. Hence, the standard "control" (access to data) is "inverted".

## `Client` vs. `Shared` vs. `Server`

`Robust` games run in a client-server model. The `Client` takes input from a player, relays it over the network to a `Server`, which then performs the game's logic and relays updates back to the `Client`, which finally displays the results back to the user.

Some data never needs to leave the `Client`, like the size of the game's window. Those Components and Systems are located in the `Robust.Client` and `Content.Client` packages. Similarly, some data never leaves the server, like the list of other connected `Client`s. These Components and Systems live in the `Robust.Server` and `Content.Server` packages. The Components and Systems that are needed on both, either because the `Client` and `Server` must both run the code, or because they must share data, are found in `Robust.Shared` and `Content.Shared`.

## `Robust` Index
| Unit | Function | Client | Shared | Server |
|------|----------|:------:|:------:|:------:|
|Animations|Allows transitioning smoothly (or not) between states| ✓ | ✓ |   |
|Audio|Provides tools and systems to manage playing sounds| ✓ | ✓ |   |
|Bql|Implements the Bad Query Language, a mini-language for interacting with in-game entities and components|   |   | ✓ |
|Configuration|Manages game configuration, mostly via **CVars**|   | ✓ |   |
|Console|Allows server administrators and player to interact with the game by specifying textual commands|   | ✓ | ✓ |
|Containers|Provides a basic system for entities to contain other entities|   | ✓ | ✓ |
|ContentPack|Loads `Content`|   | ✓ |   |
|Credits| TODO | ✓ |   |   |
|DataMetrics| TODO |   |   | ✓ |
|Debugging| TODO | ✓ |   | ✓ |
|Enums|Contains data types that can only be a few things|   | ✓ |   |
|Exceptions|Contains some helpers for managing Exceptions, and Exceptions used elsewhere|   | ✓ | ? |
|GameController| TODO | ✓ |   |   |
|GameObjects|Implements [ECS and the Event bus](#ECS)|   | ✓ | ✓ |
|GameStates|Holds some intermediate data| ✓ | ✓ | ✓ |
|Graphics| TODO | ✓ |   |   |
|Input|Reads and responds to input, like mouse clicks and button presses| ✓ | ✓ |   |
|IoC|Implements [Inversion of Control](#IoC)|   | ✓ |   |
|Localization|Manages the access to, and formatting of strings in different languages|   | ✓ |   |
|Log|Provides a way to display diagnostic messages to the user or administrator| ✓ | ✓ | ✓ |
|Map|Manages the game maps, which are "grids" of "tiles"| ✓ | ✓ | ✓ |
|Maps|Handles loading/saving maps on the server|   |   | ✓ |
|Math|Provides helpers for various common mathematics operations and structures|   | ✓ |   |
|Network|Contains the code to synchronize `Clients` and `Servers` over the network|   | ✓ |   |
|Noise|Provides specialized random noise functions|   | ✓ |   |
|Physics|Implements in-game physics| ✓ | ✓ | ✓ |
|Player|Provides a way to specify players for other code to act on, and data structures related to player sessions| ✓ | ✓ | ✓ |
|Players|Implements data structures to manage player connections|   | ✓ |   |
|Prototypes|Provides a system to create a basic version of an Entity which can then be loaded and used in the game| ✓ | ✓ | ✓ |
|Random|Provides some helpers for generating random data|   | ✓ |   |
|Reflection|Manages access to the game's own internal data while running| ✓ | ✓ | ✓ |
|ResourceManagement| TODO | ✓ |   |   |
|Sandboxing|Limits `Content` to using safe, pre-approved functions and libraries|   | ✓ |   |
|Serialization|Transforms in-game data to and from various other formats| ✓ | ✓ |   |
|Scripting|Allows new code to be run by administrators without having to recompile the game|   | ✓ | ✓ |
|ServerStatus| TODO |   |   | ✓ |
|State| TODO | ✓ |   |   |
|Timing|Manages the passage of time within the game, and provides helpers thereabout| ✓ | ✓ |   |
|UserInterface|Defines the UI system, and widgets to be used therein| ✓ |   |   |
|Utility|Provides miscellaneous data structures and functions that don't fall in to any of the other categories| ✓ | ✓ | ✓ |
|ViewVariables|Allows administrators to interact with entities and components| ✓ | ✓ | ✓ |
|WebViewHook| TODO | ✓ |   |   |