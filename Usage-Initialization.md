# Initialize

The initialization system sets up the Archimedes framework and manages the application lifecycle.

## Overview

The initialize module handles:
- SDL subsystem initialization (video, audio, timer)
- Window and renderer creation
- Font, image, texture, and audio subsystem setup
- Application state management
- Proper cleanup and shutdown

## Key Components

### Global App State
```c
extern aApp_t app;
```
The global `app` structure contains all framework state including the window, renderer, input state, timing information, and resource caches.

### Core Functions

#### `a_Init()`
```c
int a_Init(const int width, const int height, const char *title);
```
Initializes the Archimedes framework with a window of specified dimensions.

**Parameters:**
- `width` - Window width in pixels
- `height` - Window height in pixels
- `title` - Window title string

**Returns:**
- `0` on success
- `-1` if SDL initialization fails
- `-2` if image loading initialization fails
- `-3` if TTF initialization fails
- `-4` if window creation fails

#### `a_Quit()`
```c
void a_Quit(void);
```
Cleans up all Archimedes resources and shuts down SDL. Should be called before program exit.

### Delegate System

The `aDelegate_t` structure allows you to register callbacks for game logic:

```c
typedef struct {
    void (*logic)(float elapsedTime);
    void (*draw)(float elapsedTime);
    void (*onExit)(void);
} aDelegate_t;
```

Access via `app.delegate`.

## Basic Usage

### Minimal Program

```c
#include "Archimedes.h"

void logic(float dt) {
    a_DoInput();

    if (app.keyboard[SDL_SCANCODE_ESCAPE]) {
        app.running = 0;
    }
}

void render(float dt) {
    a_DrawText("Hello, Archimedes!", 100, 100, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);
}

int main(void) {
    // Initialize framework
    a_Init(SCREEN_WIDTH, SCREEN_HEIGHT, "My Game");

    // Set up delegates
    app.delegate.logic = logic;
    app.delegate.draw = render;

    // Main loop
    while (app.running) {
        a_PrepareScene();
        app.delegate.logic(a_GetDeltaTime());
        app.delegate.draw(a_GetDeltaTime());
        a_PresentScene();
    }

    // Cleanup
    a_Quit();

    return 0;
}
```

### Cross-Platform (Web & Desktop)

```c
#ifdef __EMSCRIPTEN__
#include <emscripten.h>
#endif

void mainloop(void) {
    a_PrepareScene();
    app.delegate.logic(a_GetDeltaTime());
    app.delegate.draw(a_GetDeltaTime());
    a_PresentScene();
}

int main(void) {
    a_Init(SCREEN_WIDTH, SCREEN_HEIGHT, "My Game");

    app.delegate.logic = logic;
    app.delegate.draw = render;

    #ifdef __EMSCRIPTEN__
        emscripten_set_main_loop(mainloop, 0, 1);
    #else
        while (app.running) {
            mainloop();
        }
    #endif

    a_Quit();
    return 0;
}
```

## Screen Size Presets

Archimedes provides predefined screen dimensions:

```c
// 16:9 aspect ratio
SCREEN_WIDTH_16_9_1  1600 × 900
SCREEN_WIDTH_16_9_0  1280 × 720

// 5:4 aspect ratio
SCREEN_WIDTH_5_4     1280 × 1024

// 4:3 aspect ratio
SCREEN_WIDTH_4_3_2   1024 × 768
SCREEN_WIDTH_4_3_1   800 × 600
SCREEN_WIDTH_4_3_0   640 × 480

// Default
SCREEN_WIDTH         1280
SCREEN_HEIGHT        720
```

## Common Patterns

### Cleanup Callback
```c
void onExit(void) {
    printf("Shutting down...\n");
    // Free your resources here
}

int main(void) {
    a_Init(SCREEN_WIDTH, SCREEN_HEIGHT, "Game");
    app.delegate.onExit = onExit;

    // ... game loop ...

    a_Quit(); // Calls onExit() automatically
    return 0;
}
```

### Checking Running State
```c
// Stop the game loop
app.running = 0;

// Check if still running
if (app.running) {
    // Game is active
}
```

## Notes

- **Always call `a_Init()` before using any other Archimedes functions**
- **Always call `a_Quit()` before program exit to prevent resource leaks**
- The `app.running` flag is automatically set to `1` during initialization
- SDL will be automatically initialized with video, audio, and timer subsystems
- The random number generator is seeded automatically during initialization
