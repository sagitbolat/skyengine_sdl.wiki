# Getting Started

## Dependencies:
* Make sure you have a working version of SDL2. You can get it at [the SDL repository.](https://github.com/libsdl-org/SDL/releases/tag/release-2.24.0). The installation guide for it can be found in the [SDL installation guide](https://wiki.libsdl.org/Installation).
* If you would like to use the engine's default build workflow, you will also need to have a working version of the GCC compiler for C++.

## Installation:
1. Download the sourcecode of the engine. 
2. Extract it into a folder that you want your project to be. 
3. That's it! You are done!

**Note: Sky engine source becomes a part of your game source. This means that you need to recompile the engine every time you need to recompile your game.**

## Engine Basics:

### Project Setup:

From the root directory, run `python create_project.py MyProject` (note that your command to execute python scrips might be different). This will create a folder named `MyProject` with a `main.cpp` file that contains the skeleton of a sky_engine project. This is what you will find inside:

```
#define INLUDE_IMGUI
#include "../Engine/SDL_sky.cpp"

void Init(
    int* w, int* h, 
    float* width_in_world_space, 
    bool* fullscreen,
    fColor* clear_color
) {
    *w = 1280;
    *h = 720;
    *width_in_world_space = 10.f;
    *fullscreen = false;
    *clear_color = {0.0f, 0.0f, 0.0f, 1.0f};
}

void Awake(GameMemory* gm) {

}

void Start(GameState* gs, KeyboardState* ks) {

}

void Update(GameState* gs, KeyboardState* ks, double dt) {

}

void UserFree() {

}
```

Note that all functions can be left empty with no issues. Below is a short description of each function:

#### Init:
Init gets called at the start of the program execution, before the window even gets set up. It is used to set up the initial parameters for the game.

Example usage: If you need a launcher for your game, you can call it here, and block the game execution until the game is launched.

#### Awake:
Awake is called once the setup is complete, but before the update loop starts. 

#### Start:
Start is called during the first run of the update loop. It is identical to the Update function, except it does not provide a `dt` delta time parameter, because there is no delta time yet, since we are on the first frame. However, it does provide a `ks` keyboard state and a `gs` game state variables. 

##### GameState:
GameState is a struct that wraps a void pointer, that can be used to pass information between frames or between the calls to Start and Update functions without introducing global state

#### Update:
Update is the main update loop function of the game. You are provided with a GameState, a KeyboardState, and the delta time for the frame.

#### UserFree:
This function is called after the execution of the update loop is interrupted, and should be used for any deallocations that has been made by the user in either the Init, Awake, or Start functions.

### Drawing to the screen:

* Sky engine allows drawing pixels directly to the graphics buffer. 
* For now, you can only do that with the `DrawRectangle` function.
* The following code will draw a red rectangle with its top-left corner at [100, 100] of width 200 and height 200.
```
static void Start(GameState* game_state, KeyboardState* keyboard_state) {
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


### Reading Input (KeyboardState):

The current implementation of the engine uses the `KeyboardState` struct to track all keyboard inputs. The struct has two members: `state` and `prev_state`.

#### KeyboardState::state
This is an unsigned 64-bit integer (uint64). Each bit of this integer corresponds to a key state. To check if a key is pressed, you can bitwise AND the state with a Key Macro. Below is an example of checking if the spacebar key is pressed:
```
if (keyboard_state->state & KEY_STATE_SPACE) {
    // Do stuff if the spacebar is down this frame.
}
```

#### KeyboardState::prev_state
This is simply a copy of the `state` member but from the previous frame. As such, it is also an unsigned 64-bit integer. Although it is not very useful by itself, it can be used in conjunction with the `state` member to check if a key has just been pressed during this frame. This is useful if you want to prevent repeated actions from a key that is held down. An example of this is below:
```
if ( (keyboard_state->state & KEY_STATE_SPACE) && !(keyboard_state->prev_state & KEY_STATE_SPACE) ) {
    // Do stuff if the spacebar is down this frame, but not the previous frame.
}
```

#### Writing to KeyboardState:

You can also write to the `state` or `prev_state` members using the bitwise OR operator:
```
keyboard_state->state |= KEY_STATE_W;
```
However, since the `prev_state` member gets set to the `state` member's value at the start of a frame, any Key State you write to it will be lost at the start of the next frame. However, writing to the `state` member will carry over to the `prev_state` member on the next frame. 

Setting KeyboardState directly is not recommended, as it can lead to strange (but expected) behavior. However it is mentioned here for the sake of completeness.


## Compiling and Running:

Your root directory should contain a `build.bat` file. You can run it from the command-line, providing the name of your .cpp file as the command line argument. The command below will compile and run a project written in `example.cpp`.

```./build.bat example```

This will create a `build` folder in your root directory, compile your project into `example.exe` in that folder, then automatically run the project.

**Note for Linux:** The build file you will run is `build.sh`. All other steps are identical to the Windows process. The output file will not have a file extension.

## Documentation:

### Maths:
[Vector math (positions)](https://github.com/sagitbolat/skyengine_sdl/wiki/Math::Vectors)

Matrix math (transformations)

Quaternions (rotations)
