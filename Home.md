# Getting Started

## Dependencies:
* Make sure you have a working version of SDL2. You can get it at [the SDL repository.](https://github.com/libsdl-org/SDL/releases/tag/release-2.24.0). The installation guide for it can be found in the [SDL installation guide](https://wiki.libsdl.org/Installation).
* If you would like to use the engine's default build workflow, you will also need to have a working version of the GCC compiler for C++.

## Installation:
1. Download the sourcecode of the engine. 
2. Extract it into a folder that you want your project to be. 
3. That's it! You are done!

**Note: Sky engine source becomes a part of your game source. This means that you need to recompile the engine every time you need to recompile your game.**

## Using the engine:

### Your first file:

1. Create a `.cpp` file in the same directory as the engine source. Name it whatever you want.
2. Paste the following:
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

### What is GameState?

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

### Drawing to the screen:

* Sky engine allows drawing pixels directly to the graphics buffer. 
* For now, you can only do that with the `DrawRectangle` function.
* The following code will draw a red rectangle with its top-left corner at [100, 100] of width 200 and height 200.
```
static void Start(GameState* game_state) {
    uint8_t red = 255;
    uint8_t green = 0;
    uint8_t blue = 0;

    int x = 100;
    int y = 100;
    int w = 200;
    int h = 100;

    DrawRectangle(red, green, blue, x, y, x+w, x+y);
    return;
}
```

**More ways of drawing to screen will be introduced in later versions.**

## Compiling and Running:

Your root directory should contain a `build.bat` file. You can run it from the command-line, providing the name of your .cpp file as the command line argument. The command below will compile and run a project written in `example.cpp`.

```./build.bat example```

This will create a `build` folder in your root directory, compile your project into `example.exe` in that folder, then automatically run the project.

## Documentation:

### Maths:
[Vector math (positions)](https://github.com/sagitbolat/skyengine_sdl/wiki/Math::Vectors)

Matrix math (transformations)

Quaternions (rotations)
