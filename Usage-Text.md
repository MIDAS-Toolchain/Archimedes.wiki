# Text

The text system provides TTF font rendering and text display capabilities for the Archimedes framework.

## Overview

The text module handles:
- TTF font loading and management
- Text rendering with alignment options
- Multi-line text wrapping
- Font scaling
- UTF-8 character support
- Multiple font types

## Font System

### Available Fonts

```c
enum {
    FONT_CODE_PAGE_437,   // Bitmap font (Code Page 437)
    FONT_ENTER_COMMAND,   // EnterCommand TTF
    FONT_LINUX,           // JetBrains TTF
    FONT_GAME,            // Game font
    FONT_MAX
};
```

### Font Initialization

Fonts are automatically initialized when you call `a_Init()`. The system loads:
- `resources/fonts/EnterCommand.ttf`
- `resources/fonts/JetBrains.ttf`
- `resources/fonts/CodePage437.png`

### Font Scale

```c
app.font_scale = 1.0;   // Default size
app.font_scale = 1.5;   // 50% larger
app.font_scale = 0.5;   // 50% smaller
```

### Current Font Type

```c
app.font_type = FONT_ENTER_COMMAND;  // Set default font
```

## Drawing Text

### `a_DrawText()`
```c
void a_DrawText(char* text, int x, int y, int r, int g, int b,
                int font_type, int align, int max_width);
```

**Parameters:**
- `text` - Text string to render (UTF-8 encoded)
- `x, y` - Position coordinates
- `r, g, b` - Color components (0-255)
- `font_type` - Font to use (`FONT_ENTER_COMMAND`, `FONT_LINUX`, etc.)
- `align` - Text alignment (`TEXT_ALIGN_LEFT`, `TEXT_ALIGN_CENTER`, `TEXT_ALIGN_RIGHT`)
- `max_width` - Maximum width before wrapping (0 = no wrapping)

**Example:**
```c
// Simple left-aligned text
a_DrawText("Hello, World!", 100, 100, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);

// Centered text
a_DrawText("Game Over", SCREEN_WIDTH / 2, 200, 255, 0, 0,
           FONT_ENTER_COMMAND, TEXT_ALIGN_CENTER, 0);

// Right-aligned text
a_DrawText("Score: 100", SCREEN_WIDTH - 10, 10, 255, 255, 0,
           FONT_LINUX, TEXT_ALIGN_RIGHT, 0);

// Text with wrapping
a_DrawText("This is a long text that will wrap at the specified width.",
           50, 50, 200, 200, 200, FONT_GAME, TEXT_ALIGN_LEFT, 400);
```

## Text Alignment

### Alignment Constants

```c
enum {
    TEXT_ALIGN_LEFT,     // Align text to the left of x position
    TEXT_ALIGN_CENTER,   // Center text on x position
    TEXT_ALIGN_RIGHT     // Align text to the right of x position
};
```

### Alignment Examples

```c
// Left-aligned at x=100
a_DrawText("Left", 100, 100, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);
// Text starts at x=100
//      v
// "Left..."

// Center-aligned at x=400 (center of 800px screen)
a_DrawText("Center", 400, 100, 255, 255, 255, FONT_GAME, TEXT_ALIGN_CENTER, 0);
// Text is centered on x=400
//      v
//  "Center"

// Right-aligned at x=700
a_DrawText("Right", 700, 100, 255, 255, 255, FONT_GAME, TEXT_ALIGN_RIGHT, 0);
// Text ends at x=700
//          v
//    "...Right"
```

## Text Wrapping

### Wrapped Text

When `max_width > 0`, text automatically wraps to multiple lines:

```c
char* longText = "This is a very long string that will automatically "
                 "wrap to multiple lines based on the max_width parameter.";

a_DrawText(longText, 50, 50, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 300);
```

### Calculate Wrapped Text Height

```c
int a_GetWrappedTextHeight(char* text, int font_type, int max_width);
```

**Example:**
```c
char* text = "Long text that wraps...";
int height = a_GetWrappedTextHeight(text, FONT_GAME, 400);

// Use height to position elements below the text
a_DrawText(text, 50, 50, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 400);
a_DrawText("Next line", 50, 50 + height + 10, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);
```

## Text Dimensions

### Calculate Text Size

```c
void a_CalcTextDimensions(char* text, int font_type, int* w, int* h);
```

**Example:**
```c
int width, height;
a_CalcTextDimensions("Player Name", FONT_GAME, &width, &height);

// Draw a box around the text
a_DrawRect(x - 5, y - 5, width + 10, height + 10, 255, 255, 255, 255);
a_DrawText("Player Name", x, y, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);
```

## Advanced Text Rendering

### Get Text Texture

```c
SDL_Texture* a_GetTextTexture(char* text, int font_type);
```

Creates a texture from text for advanced rendering (manual positioning, rotation, etc.).

**Example:**
```c
SDL_Texture* textTex = a_GetTextTexture("Score: 100", FONT_GAME);

// You can now manipulate this texture directly
SDL_Rect dest = {100, 100, 0, 0};
SDL_QueryTexture(textTex, NULL, NULL, &dest.w, &dest.h);
SDL_RenderCopy(app.renderer, textTex, NULL, &dest);

// Don't forget to clean up
SDL_DestroyTexture(textTex);
```

## Complete Text Example

```c
#include "Archimedes.h"

typedef struct {
    int score;
    int lives;
    char message[256];
} GameState;

GameState game = {0, 3, "Press SPACE to start"};

void renderUI(float dt) {
    // Score (top-left)
    char scoreText[64];
    snprintf(scoreText, sizeof(scoreText), "Score: %d", game.score);
    a_DrawText(scoreText, 10, 10, 255, 255, 0, FONT_LINUX, TEXT_ALIGN_LEFT, 0);

    // Lives (top-right)
    char livesText[64];
    snprintf(livesText, sizeof(livesText), "Lives: %d", game.lives);
    a_DrawText(livesText, SCREEN_WIDTH - 10, 10, 255, 0, 0,
               FONT_LINUX, TEXT_ALIGN_RIGHT, 0);

    // Centered message
    a_DrawText(game.message, SCREEN_WIDTH / 2, SCREEN_HEIGHT / 2,
               255, 255, 255, FONT_ENTER_COMMAND, TEXT_ALIGN_CENTER, 0);

    // Multi-line instructions (bottom, wrapped)
    char* instructions = "Use WASD to move. Press SPACE to shoot. "
                        "Collect power-ups to increase your score!";
    int textHeight = a_GetWrappedTextHeight(instructions, FONT_GAME, SCREEN_WIDTH - 100);
    a_DrawText(instructions, 50, SCREEN_HEIGHT - textHeight - 20,
               200, 200, 200, FONT_GAME, TEXT_ALIGN_LEFT, SCREEN_WIDTH - 100);
}

int main(void) {
    a_Init(SCREEN_WIDTH, SCREEN_HEIGHT, "Text Example");

    app.delegate.draw = renderUI;

    while (app.running) {
        a_PrepareScene();
        a_DoInput();
        app.delegate.draw(a_GetDeltaTime());
        a_PresentScene();
    }

    a_Quit();
    return 0;
}
```

## Dynamic Text

### Text with Variables

```c
int playerHealth = 75;
char healthText[64];
snprintf(healthText, sizeof(healthText), "Health: %d%%", playerHealth);
a_DrawText(healthText, 10, 50, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);

// Floating point
float temperature = 98.6;
char tempText[64];
snprintf(tempText, sizeof(tempText), "Temp: %.1f°F", temperature);
a_DrawText(tempText, 10, 80, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);
```

### Colored Text Messages

```c
typedef struct {
    char text[256];
    int r, g, b;
} Message;

void drawMessage(Message* msg, int x, int y) {
    a_DrawText(msg->text, x, y, msg->r, msg->g, msg->b,
               FONT_GAME, TEXT_ALIGN_LEFT, 0);
}

// Usage
Message errorMsg = {"Error: File not found!", 255, 0, 0};
Message successMsg = {"Level Complete!", 0, 255, 0};
Message infoMsg = {"Press F1 for help", 200, 200, 200};

drawMessage(&errorMsg, 10, 10);
drawMessage(&successMsg, 10, 40);
drawMessage(&infoMsg, 10, 70);
```

## UTF-8 Support

Archimedes supports UTF-8 encoded text for international characters:

```c
// Various languages and symbols
a_DrawText("Héllo Wörld!", 100, 100, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);
a_DrawText("Привет мир", 100, 130, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);
a_DrawText("¡Hola Mundo!", 100, 160, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);

// Special symbols
a_DrawText("←↑→↓ ♠♣♥♦", 100, 190, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);
```

## Performance Notes

- Text rendering creates textures on-demand - cache textures for frequently drawn text
- Use `a_GetTextTexture()` to create reusable text textures
- Font scaling applies globally via `app.font_scale`
- Character support varies by font (bitmap fonts have limited character sets)
- Wrapped text recalculates line breaks on each draw - cache dimensions when possible

## Platform Differences

### Emscripten (Web)
- Smaller default font sizes to prevent overlap
- Limited character set to avoid font atlas overflow
- Font sizes: EnterCommand (24pt), JetBrains (18pt)

### Native
- Full character set support
- Larger font sizes for better readability
- Font sizes: EnterCommand (48pt), JetBrains (32pt)

## Error Handling

The text system validates:
- NULL text pointers
- Invalid font types
- Color values out of range (0-255)
- UTF-8 sequence validity

Invalid parameters result in silent failure with error messages printed to console.
