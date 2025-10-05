# Drawing

The drawing system provides 2D graphics primitives and rendering capabilities for the Archimedes framework.

## Overview

The drawing module handles:
- Scene preparation and presentation (render cycle)
- Primitive shapes (points, lines, circles, rectangles, triangles)
- Filled and outlined shapes
- Surface and texture blitting
- Color management with predefined constants

## Core Render Cycle

Every frame must follow this pattern:

```c
a_PrepareScene();   // Clear screen and prepare for drawing
// ... all your drawing calls ...
a_PresentScene();   // Display the rendered frame
```

### Scene Functions

#### `a_PrepareScene()`
```c
void a_PrepareScene(void);
```
Clears the screen with the current background color and prepares the renderer for drawing operations. Must be called at the start of each frame.

#### `a_PresentScene()`
```c
void a_PresentScene(void);
```
Presents the rendered frame to the screen using double-buffered rendering. Must be called at the end of each frame.

#### Setting Background Color
```c
app.background = (aColor_t){50, 50, 50, 255};  // Dark gray background
```

## Primitive Drawing

### Points

```c
void a_DrawPoint(const int x, const int y, const aColor_t color);
```

**Example:**
```c
a_DrawPoint(100, 100, red);
a_DrawPoint(200, 150, white);
```

### Lines

```c
void a_DrawLine(const int x1, const int y1, const int x2, const int y2, const aColor_t color);
void a_DrawHorizontalLine(const int x1, const int x2, const int y, const aColor_t color);
void a_DrawVerticalLine(const int y1, const int y2, const int x, const aColor_t color);
```

**Example:**
```c
// Diagonal line
a_DrawLine(0, 0, 100, 100, blue);

// Horizontal line from x=50 to x=200 at y=100
a_DrawHorizontalLine(50, 200, 100, green);

// Vertical line from y=50 to y=150 at x=100
a_DrawVerticalLine(50, 150, 100, red);
```

### Circles

```c
void a_DrawCircle(const int posX, const int posY, const int radius, const aColor_t color);
void a_DrawFilledCircle(const int posX, const int posY, const int radius, const aColor_t color);
```

**Example:**
```c
// Circle outline at (200, 200) with radius 50
a_DrawCircle(200, 200, 50, cyan);

// Filled circle at (300, 200) with radius 30
a_DrawFilledCircle(300, 200, 30, magenta);
```

### Rectangles

```c
void a_DrawRect(const int x, const int y, const int w, const int h,
                const int r, const int g, const int b, const int a);
void a_DrawFilledRect(const int x, const int y, const int w, const int h,
                      const int r, const int g, const int b, const int a);
```

**Example:**
```c
// Rectangle outline at (100, 100), size 200×100, red color
a_DrawRect(100, 100, 200, 100, 255, 0, 0, 255);

// Filled blue rectangle with 50% transparency
a_DrawFilledRect(150, 150, 150, 80, 0, 0, 255, 128);
```

### Triangles

```c
void a_DrawTriangle(const int x0, const int y0, const int x1, const int y1,
                    const int x2, const int y2, const aColor_t color);
void a_DrawFilledTriangle(const int x0, const int y0, const int x1, const int y1,
                          const int x2, const int y2, const aColor_t color);
```

**Example:**
```c
// Triangle outline with three vertices
a_DrawTriangle(100, 50, 150, 150, 50, 150, yellow);

// Note: a_DrawFilledTriangle is currently not implemented
```

## Blitting (Images & Textures)

### Surface Blitting

```c
void a_Blit(SDL_Surface* surf, const int x, const int y);
void a_BlitSurfRect(SDL_Surface* surf, SDL_Rect src, const int x, const int y, const int scale);
```

**Example:**
```c
SDL_Surface* image = a_Image("resources/player.png");
a_Blit(image, 100, 100);

// Blit portion of surface with scaling
SDL_Rect srcRect = {0, 0, 32, 32};  // Top-left 32×32 pixels
a_BlitSurfRect(image, srcRect, 200, 200, 2);  // 2× scale
```

⚠️ **Warning:** `a_BlitSurfRect()` frees the surface after use. Do not use the surface after calling this function.

### Texture Blitting

```c
void a_BlitTextureRect(SDL_Texture* texture, SDL_Rect src, const int x,
                       const int y, const int scale, aColor_t color);
```

**Example:**
```c
SDL_Texture* tex = a_LoadTexture("sprite.png");
SDL_Rect srcRect = {0, 0, 64, 64};
a_BlitTextureRect(tex, srcRect, 300, 300, 1, white);

// Tint texture red
a_BlitTextureRect(tex, srcRect, 400, 300, 1, red);
```

## Color System

### Predefined Colors

Archimedes provides convenient global color constants:

**Basic Colors:**
```c
black, white, red, green, blue, cyan, magenta, yellow
```

**Grayscale (gray0 = darkest, gray9 = lightest):**
```c
gray0, gray1, gray2, gray3, gray4, gray5, gray6, gray7, gray8, gray9
```

**Custom Palette:**
```c
shit0  // Medium gray (128, 128, 128)
shit1  // Light cyan (128, 255, 255)
shit2  // Light blue (128, 128, 255)
shit3  // Light green (0, 255, 128)
```

### Creating Custom Colors

```c
aColor_t myColor = {r, g, b, a};  // Values 0-255

// Example: Semi-transparent orange
aColor_t orange = {255, 165, 0, 200};
```

### Color Components

```c
typedef struct {
    Uint8 r;  // Red (0-255)
    Uint8 g;  // Green (0-255)
    Uint8 b;  // Blue (0-255)
    Uint8 a;  // Alpha/transparency (0=transparent, 255=opaque)
} aColor_t;
```

## Window Title

```c
void a_UpdateTitle(const char *title);
```

**Example:**
```c
a_UpdateTitle("My Game - Level 1");
```

## Complete Drawing Example

```c
void render(float dt) {
    // Draw background elements
    a_DrawFilledRect(0, 0, SCREEN_WIDTH, SCREEN_HEIGHT, 20, 20, 40, 255);

    // Draw game objects
    a_DrawFilledCircle(playerX, playerY, 20, blue);
    a_DrawRect(enemyX, enemyY, 40, 40, 255, 0, 0, 255);

    // Draw UI elements
    a_DrawHorizontalLine(0, SCREEN_WIDTH, SCREEN_HEIGHT - 50, gray5);
    a_DrawText("Score: 100", 10, SCREEN_HEIGHT - 40, 255, 255, 255,
               FONT_GAME, TEXT_ALIGN_LEFT, 0);

    // Blit sprites
    SDL_Surface* sprite = a_Image("resources/player.png");
    a_Blit(sprite, playerX - 16, playerY - 16);
}

int main(void) {
    a_Init(SCREEN_WIDTH, SCREEN_HEIGHT, "My Game");

    app.background = (aColor_t){30, 30, 50, 255};
    app.delegate.draw = render;

    while (app.running) {
        a_PrepareScene();
        app.delegate.draw(a_GetDeltaTime());
        a_PresentScene();
    }

    a_Quit();
    return 0;
}
```

## Performance Notes

- `a_Blit()` creates and destroys a texture every call - not optimized for frequent use
- Use texture caching (`a_LoadTexture()`) for sprites that are drawn repeatedly
- All drawing functions restore render color to white after execution
- Filled shapes are generally faster than outlined shapes for large areas
- Drawing order matters - draw background elements first, foreground last

## Known Issues

- `a_DrawFilledTriangle()` is currently not implemented (disabled in code)
- `a_BlitSurfRect()` has a memory leak - texture is not destroyed after use
- Color reset happens inside circle drawing loop (minor performance issue)
