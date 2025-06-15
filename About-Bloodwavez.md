# Bloodwavez - 2D top down pixel art game
Created by: Eftimie Traian, Seniuc Andrei, Dițoiu Ștefan, Matei Antonie

Project for MDS at FMI UniBuc, Year 2024-2025

# User Stories

### Core gameplay

* As a player, I want to move my character horizontally to the right so that I can progress through the levels.
* As a player, I want to fight enemies in each level so that I can gain XP and gold.
* As a player, I want to fight a boss at the end of each level so that I can progress to the next level.
* As a player, I want to receive equipable items from defeated bosses so that I can improve my character’s stats or abilities.
* As a player, I want to have an inventory where I can manage my collected items.

### Progression & Death

* As a player, I want my character to restart from the beginning upon death so that I must improve my skills to progress.
* As a player, I want to gain some form of meta-progression after reaching milestones (like defeating certain bosses or reaching specific levels) so that each subsequent run becomes slightly easier.
* As a player, I want to be able to unlock new abilities, power-ups, or items as part of meta-progression so that I feel a sense of long-term progress.

### Combat & Upgrades

* As a player, I want to have different weapons or abilities to use so that combat feels dynamic.
* As a player, I want enemies to have different attack patterns so that each encounter feels unique.
* As a player, I want bosses to have distinct mechanics so that they present a challenge beyond regular enemies.
* As a player, I want to be able to spend XP and/or gold on upgrades (if applicable) so that I can improve my character over time.
* As a player, I want the enemies to have a natural behavior and realistic attacks.

### World & Aesthetics

* As a player, I want the world to visually change as I progress so that I feel a sense of movement and adventure.
* As a player, I want the game to have a pixel art style so that it has a retro aesthetic.
* As a player, I want the levels to gradually increase in difficulty so that I am constantly challenged.
* As a player, I want the game to feature background music that matches the theme and atmosphere of the world.
* As a player, I want the game to have fitting sound effects that reflect the environment, player and interactions.

# UML/Workflow diagrams

### UML Diagram:

![UML Diagram](https://github.com/user-attachments/assets/fdfe7a8a-5e9a-4e64-a437-1abe82b91db1)

![Workflow Diagram](https://github.com/user-attachments/assets/ea803720-7aca-4aaa-bc70-81cf01f653ed)

Note: Singleton Managers are accessed using `getInstance()`.


# Source Control with Git
The entire project can be found on this git, including every commit and branch. [Main page](https://github.com/ravegoth/bloodwavez).

# Automated testing

To ensure the stability of one of our core components we have implemented an automated testing strategy. This was important for a complex system like the AI engine, where small changes can have unexpected consequences. Our approach ensures the AI library functions as expected.

We have a dedicated test suite in `test.cpp` with:

* `testXORNetwork()`: A classic computer science problem to ensure the network can learn non-linear relationships.
* `testRainNetwork()` & `testHamsterNetwork()`: Tests with more complex, multi-input/multi-output scenarios to validate the network's flexibility.
* `testEnemyNetwork()`: A sanity check to ensure the network produces reasonable, non-erratic outputs for game-specific inputs.

We also have an automation script: `ai-test.bat`. It compiles the `test.cpp`, runs it, and checks its exit code, reporting if it's not `0`.

# Bug reporting and fixing with pull request

[Issue](https://github.com/ravegoth/bloodwavez/issues/3)

# Code Standards

To ensure our code is readable, maintainable and consistent, we have applied a bunch of coding standards and a clear and easy to understand way of making comments in code.

### Naming Conventions
* **Classes and Structs** are in `PascalCase` (`TextureManager`, `EnemyGoblin` etc.)
* **Functions and Methods** are in `camelCase` (`drawPlayerAt`, `spawnCoinAt` etc.)
* **Variables** are in `camelCase` (`playerHealth`, `nearbyItemIndex` etc.)
* **Constants** are in `UPPER_SNAKE_CASE` (`FPS_LIMIT`, `INVENTORY_WIDTH` etc.)

### Code formatting
* **Braces** - the opening brace `{` is placed on the same line, while the closing brace `}` is on a new line.
* **Indentation** - a constant indentation of 4 spaces is used for all code blocks to clearly define their scope.

### Comments

* **Header comments** - quick overview of what's below them
```
// -------------------------------------------------------------------- sfml --------------------------------------------------------------------
#include <SFML/Graphics.hpp>
#include <SFML/Window.hpp>
```

* **Function comments** - for complex functions with non-obvious logic:
```
// genereaza un numar aleatoriu in intervalul [a, b)
float rand_uniform(float a, float b) {
    // ...
}
```

* **Inline comments** - to clarify a not very obvious line of code
```
// frictiune
playerVx *= 0.95f; // reduce viteza pe axa x
```

* **Self-documenting code** - the primary goal is to write code so clear it needs minimal comments by using descriptive names and so on.

# Design patterns

### Singleton Pattern

Implemented in `TextureManager` and `SoundManager` classes, they both have a single instance and each have a single, global point of access.

They have private constructors to prevent direct instantiation, and a `getInstance()` as the only way to access the classes.

### Strategy Pattern

The `Enemy` class serves as the abstract base for a family of enemy types. `EnemyGoblin` and `EnemyBaphomet` are concrete implementations (strategies).

The base class has virtual methods, like `update()` and `draw()`, and each derived class has its own specific implementation for those methods. Meanwhile the game loop (primarily in the `drawEnemies` function) interacts with all enemies through a pointer/reference to the base `Enemy` class, without needing to know their specific type.

### Model-View-Controller (MVC) Pattern

The Inventory system is separated as following:

* **Model**: The `Inventory` class holds the core data (`firstWeapon`, `secondWeapon`, `stackables`) and the logic for manipulating that data (`pickUp`, `dropWeapon`). It is completely independent of how the inventory looks on screen.

* **View**: The `InventoryWindow` class draws the inventory background, slots, item sprites and tooltips based on the data from the `Inventory` model.

* **Controller**: The logic that handles user input is split between the main game loop and `InventoryWindow::update()`. It detects key presses/mouse movements and clicks and then calls methods on the Model (e.g. `playerInventory.dropWeapon(1)`) or updates the View's state (inventoryWindow.isVisible = true).

### Facade Pattern

The `EnemyBrain` class encapsulates a `Network` instance, hiding all the complexity of the neural network and provides a single method: `result(health, enemyX, ..., angleToPlayer)`.

In a nutshell, the main game code that controls an enemy doesn't need to know anything about neural networks. It just needs to ask the "brain" for a decision, the Facade providing this simple interface.

# Prompt engineering (What we used AI on?)

In the developement of this game we utilised LLMs as assistants for various coding, debugging, certain sprites and textures, and some documentation tasks.

However, we didn't just ask them vague questions, we treated the AI as a specialized tool. By providing clear context and defining some structured requests, AI was very helpful for us in:

* Speeding up developement and coming up with ideas from our blueprints/starting points (ChatGPT/Google AI Studio)
* Making textures and sprites (Sora)

Example prompt:  
`"Sprite sheet of a 2D anime-style reaper enemy character 128x128 pixels per frame, includes side view, pixel art design, for Unity 6 sprite animation, transparent background, scary looking pixel art, 3 sprites"`

Result:
![image](https://github.com/user-attachments/assets/f3e6b05e-9c74-4a4b-bad1-d7e8346aacd9)


As you can see what we requested was very clear, and, in return, we got a very good response that helped us a lot in the long run.

