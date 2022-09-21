# Welcome to the Sky Engine wiki!

## Documentation:

### Getting Started:

#### Creating your first file:

##### Create a `.cpp` file in the same directory as the engine source. Name it whatever you want.

##### Paste the following:
```
#include "SDL_sky.cpp"

// SkyInit runs before the first game loop iteration when the engine is first initialized.
// Use this to initialize any systems code you might need.
static void SkyInit() {
    return;
}

// Start runs during the first iteration of the game loop. 
// Use this to initialize any in-game systems.
static void Start(GameState* game_state) {
    return;
}

// Update runs during every game loop iteration.
// Treat this as the body of your game loop.
static void Update(GameState* game_state) {
    return;
}
```

Note that all methods can be left empty with no issues.

##### GameState

`GameState` is a struct that contains a void pointer to the game memory. It is advised that you define your own struct that contains useful information that you need for your game to run, and that needs to persist between frames. You can initialize that memory in the `Start` function.

**An example of a game state struct is shown below:**
```
// This is our user-defined state struct.
struct TilemapState {
    // Contains a pointer to an array of 32-bit integers.
    uint32_t tiles[256 * 144];
};
```

Now in order for us to use the TilemapState, we need to cast the GameState struct to it:
```
static void Start(GameState* game_state) {
    TilemapState* tilemap_state = (TilemapState*) game_state;
    ...
    // Manipulate our tilemap state in some way here.
    ...
    return;
}
```



### Maths:
[Vector math (positions)](https://github.com/sagitbolat/skyengine_sdl/wiki/Math::Vectors)

Matrix math (transformations)

Quaternions (rotations)
