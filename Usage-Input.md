# Input

The input system handles keyboard, mouse, and text input events for the Archimedes framework.

## Overview

The input module provides:
- Keyboard state tracking (350+ keys)
- Mouse button and position tracking
- Mouse wheel events
- Text input for UI elements
- SDL event processing

## Core Function

### `a_DoInput()`
```c
void a_DoInput(void);
```
Processes all pending SDL events and updates input state. **Must be called once per frame** in your game loop.

**Example:**
```c
void logic(float dt) {
    a_DoInput();  // Process input events

    // Now check input state
    if (app.keyboard[SDL_SCANCODE_ESCAPE]) {
        app.running = 0;
    }
}
```

## Keyboard Input

### Keyboard State Array

The keyboard state is stored in `app.keyboard[]`, indexed by SDL scancodes.

```c
int app.keyboard[MAX_KEYBOARD_KEYS];  // 350 keys
```

- `1` = key is currently pressed
- `0` = key is currently released

### Checking Key State

```c
// Check if a key is currently pressed
if (app.keyboard[SDL_SCANCODE_W]) {
    playerY -= speed;
}

if (app.keyboard[SDL_SCANCODE_SPACE]) {
    playerJump();
}

// Arrow keys
if (app.keyboard[SDL_SCANCODE_UP]) { /* ... */ }
if (app.keyboard[SDL_SCANCODE_DOWN]) { /* ... */ }
if (app.keyboard[SDL_SCANCODE_LEFT]) { /* ... */ }
if (app.keyboard[SDL_SCANCODE_RIGHT]) { /* ... */ }
```

### Common Scancodes

```c
// Letters
SDL_SCANCODE_A through SDL_SCANCODE_Z

// Numbers
SDL_SCANCODE_0 through SDL_SCANCODE_9

// Function keys
SDL_SCANCODE_F1 through SDL_SCANCODE_F12

// Special keys
SDL_SCANCODE_SPACE
SDL_SCANCODE_RETURN (Enter)
SDL_SCANCODE_ESCAPE
SDL_SCANCODE_BACKSPACE
SDL_SCANCODE_TAB
SDL_SCANCODE_LSHIFT, SDL_SCANCODE_RSHIFT
SDL_SCANCODE_LCTRL, SDL_SCANCODE_RCTRL
SDL_SCANCODE_LALT, SDL_SCANCODE_RALT

// Arrow keys
SDL_SCANCODE_UP, SDL_SCANCODE_DOWN
SDL_SCANCODE_LEFT, SDL_SCANCODE_RIGHT
```

### Last Key Pressed

```c
int app.last_key_pressed;  // Scancode of most recent key press
```

**Example:**
```c
if (app.last_key_pressed == SDL_SCANCODE_H) {
    printf("User pressed H\n");
    app.last_key_pressed = 0;  // Clear after use
}
```

### Single-Press Detection

Keys in `app.keyboard[]` stay `1` while held. For single-press detection:

```c
// Bad: Will trigger every frame while held
if (app.keyboard[SDL_SCANCODE_E]) {
    useItem();  // Called repeatedly!
}

// Good: Single-press detection
static int e_was_pressed = 0;
if (app.keyboard[SDL_SCANCODE_E] && !e_was_pressed) {
    useItem();  // Called once
    e_was_pressed = 1;
} else if (!app.keyboard[SDL_SCANCODE_E]) {
    e_was_pressed = 0;
}
```

## Mouse Input

### Mouse State

```c
typedef struct {
    int x, y;           // Mouse position
    uint8_t pressed;    // 1 if any button pressed, 0 otherwise
    uint8_t button;     // Which button (on release)
    uint8_t state;      // SDL_PRESSED or SDL_RELEASED
    uint8_t clicks;     // Click count (1=single, 2=double, etc.)
    int8_t wheel;       // Scroll wheel (-1=down, 1=up, 0=none)
} aMouse_t;

extern aMouse_t app.mouse;
```

### Mouse Position

```c
// Get mouse position
int mouseX = app.mouse.x;
int mouseY = app.mouse.y;

// Check if mouse is over a region
if (app.mouse.x >= buttonX && app.mouse.x <= buttonX + buttonW &&
    app.mouse.y >= buttonY && app.mouse.y <= buttonY + buttonH) {
    // Mouse is over button
}
```

### Mouse Buttons

```c
// Check if mouse button is pressed
if (app.mouse.pressed) {
    printf("Mouse button is down at (%d, %d)\n", app.mouse.x, app.mouse.y);
}

// Check which button was released
if (app.mouse.button == SDL_BUTTON_LEFT) {
    printf("Left mouse button released\n");
}

// Button constants
SDL_BUTTON_LEFT    // Left mouse button
SDL_BUTTON_MIDDLE  // Middle mouse button (scroll wheel click)
SDL_BUTTON_RIGHT   // Right mouse button
SDL_BUTTON_X1      // Extra button 1
SDL_BUTTON_X2      // Extra button 2
```

### Click Detection

```c
// Single vs double click
if (app.mouse.clicks == 1) {
    // Single click
}
if (app.mouse.clicks == 2) {
    // Double click
}
```

### Mouse Wheel

```c
// Scroll up
if (app.mouse.wheel == 1) {
    zoomIn();
    app.mouse.wheel = 0;  // Reset after handling
}

// Scroll down
if (app.mouse.wheel == -1) {
    zoomOut();
    app.mouse.wheel = 0;  // Reset after handling
}
```

⚠️ **Important:** Always reset `app.mouse.wheel` to `0` after handling, or it will persist across frames.

## Text Input

### Text Input Events

```c
char app.input_text[MAX_INPUT_LENGTH];  // 16 characters
```

SDL generates `SDL_TEXTINPUT` events for text entry (respects keyboard layout, IME, etc.).

**Example:**
```c
void logic(float dt) {
    a_DoInput();

    if (strlen(app.input_text) > 0) {
        printf("User typed: %s\n", app.input_text);
        // Process text input
        app.input_text[0] = '\0';  // Clear after use
    }
}
```

### Enabling/Disabling Text Input

```c
// Enable text input (for text fields)
SDL_StartTextInput();

// Disable text input (for gameplay)
SDL_StopTextInput();
```

## Complete Input Example

```c
#include "Archimedes.h"

typedef struct {
    int x, y;
    int speed;
} Player;

Player player = {100, 100, 5};

void handleInput(float dt) {
    a_DoInput();

    // Keyboard movement
    if (app.keyboard[SDL_SCANCODE_W]) player.y -= player.speed;
    if (app.keyboard[SDL_SCANCODE_S]) player.y += player.speed;
    if (app.keyboard[SDL_SCANCODE_A]) player.x -= player.speed;
    if (app.keyboard[SDL_SCANCODE_D]) player.x += player.speed;

    // Mouse interaction
    if (app.mouse.pressed) {
        printf("Clicked at (%d, %d)\n", app.mouse.x, app.mouse.y);
    }

    // Mouse wheel zoom
    if (app.mouse.wheel == 1) {
        zoomLevel += 0.1;
        app.mouse.wheel = 0;
    } else if (app.mouse.wheel == -1) {
        zoomLevel -= 0.1;
        app.mouse.wheel = 0;
    }

    // Exit on Escape
    if (app.keyboard[SDL_SCANCODE_ESCAPE]) {
        app.running = 0;
    }
}

int main(void) {
    a_Init(SCREEN_WIDTH, SCREEN_HEIGHT, "Input Example");

    app.delegate.logic = handleInput;

    while (app.running) {
        a_PrepareScene();
        app.delegate.logic(a_GetDeltaTime());
        a_PresentScene();
    }

    a_Quit();
    return 0;
}
```

## Advanced Patterns

### Button Click Detection

```c
typedef struct {
    int x, y, w, h;
    int wasPressed;
} Button;

int isButtonClicked(Button* btn) {
    int mouseOver = (app.mouse.x >= btn->x && app.mouse.x <= btn->x + btn->w &&
                     app.mouse.y >= btn->y && app.mouse.y <= btn->y + btn->h);

    if (app.mouse.pressed && mouseOver && !btn->wasPressed) {
        btn->wasPressed = 1;
        return 0;  // Still pressing
    }

    if (!app.mouse.pressed && btn->wasPressed && mouseOver) {
        btn->wasPressed = 0;
        return 1;  // Click complete!
    }

    if (!app.mouse.pressed) {
        btn->wasPressed = 0;
    }

    return 0;
}
```

### Input Buffering

```c
#define INPUT_BUFFER_SIZE 10
int inputBuffer[INPUT_BUFFER_SIZE];
int bufferIndex = 0;

void updateInput() {
    a_DoInput();

    if (app.last_key_pressed != 0) {
        inputBuffer[bufferIndex++] = app.last_key_pressed;
        if (bufferIndex >= INPUT_BUFFER_SIZE) bufferIndex = 0;
        app.last_key_pressed = 0;
    }
}
```

## Notes

- `a_DoInput()` should be called **exactly once per frame** at the beginning of your logic function
- Keyboard state is edge-triggered for key down/up but level-triggered for state checks
- Key repeat events are automatically ignored by the framework
- Mouse wheel state persists until manually reset to `0`
- Text input respects user's keyboard layout and international input methods
- All input coordinates are relative to the window
- Maximum supported keyboard keys: 350 (defined by `MAX_KEYBOARD_KEYS`)
- Quit events (window close) automatically set `app.running = 0`
