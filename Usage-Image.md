# Image

The image system provides PNG image loading with automatic caching for efficient memory usage.

## Overview

The image module handles:
- PNG image loading via SDL2_image
- Automatic image caching (loads once, reuses)
- Cache management with filename lookup
- Screenshot capture
- Memory-efficient surface management

## Core Functions

### `a_Image()`
```c
SDL_Surface* a_Image(const char *filename);
```

Loads a PNG image from disk or retrieves it from cache if already loaded.

**Parameters:**
- `filename` - Path to the PNG image file

**Returns:**
- Pointer to `SDL_Surface` on success
- `NULL` on failure

**Example:**
```c
SDL_Surface* playerSprite = a_Image("resources/player.png");
if (playerSprite == NULL) {
    printf("Failed to load image!\n");
    return;
}

// Blit the image to screen
a_Blit(playerSprite, 100, 100);
```

### `a_Screenshot()`
```c
int a_Screenshot(SDL_Renderer *renderer, const char *filename);
```

Captures the current frame and saves it as a PNG file.

**Parameters:**
- `renderer` - The renderer to capture (use `app.renderer`)
- `filename` - Output filename for the screenshot

**Returns:**
- `1` on success
- `0` on failure

**Example:**
```c
// Capture screenshot
if (app.keyboard[SDL_SCANCODE_F12]) {
    if (a_Screenshot(app.renderer, "screenshot.png")) {
        printf("Screenshot saved!\n");
    }
}
```

## Image Caching

### Automatic Caching

Images are **automatically cached** the first time they're loaded:

```c
// First call: Loads from disk and caches
SDL_Surface* img1 = a_Image("resources/bullet.png");

// Second call: Returns cached surface (fast!)
SDL_Surface* img2 = a_Image("resources/bullet.png");

// img1 and img2 point to the same surface
assert(img1 == img2);
```

### Cache Benefits

- **Performance**: Image loaded only once, even if requested multiple times
- **Memory**: Single copy in memory regardless of usage count
- **Convenience**: No manual cache management needed

### Cache Lookup

The cache uses **filename-based lookup**:

```c
// These are treated as different images (different paths)
SDL_Surface* img1 = a_Image("resources/sprite.png");
SDL_Surface* img2 = a_Image("./resources/sprite.png");  // Different path!
```

## Loading Images

### Basic Loading

```c
void loadAssets(void) {
    SDL_Surface* player = a_Image("resources/player.png");
    SDL_Surface* enemy = a_Image("resources/enemy.png");
    SDL_Surface* background = a_Image("resources/background.png");

    if (!player || !enemy || !background) {
        printf("Failed to load assets!\n");
        app.running = 0;
    }
}
```

### Error Handling

```c
SDL_Surface* loadImage(const char* path) {
    SDL_Surface* surf = a_Image(path);

    if (surf == NULL) {
        printf("Error: Could not load %s\n", path);
        printf("SDL Error: %s\n", SDL_GetError());
        return NULL;
    }

    printf("Loaded: %s (%dx%d)\n", path, surf->w, surf->h);
    return surf;
}
```

### Preloading Images

```c
void preloadAssets(void) {
    // Load all images at startup for smooth gameplay
    a_Image("resources/player.png");
    a_Image("resources/bullet.png");
    a_Image("resources/enemy1.png");
    a_Image("resources/enemy2.png");
    a_Image("resources/powerup.png");

    printf("All assets preloaded!\n");
}

int main(void) {
    a_Init(SCREEN_WIDTH, SCREEN_HEIGHT, "Game");
    preloadAssets();

    // Main loop - images are already cached
    while (app.running) {
        // No loading delays during gameplay!
    }

    a_Quit();
    return 0;
}
```

## Using Images

### Simple Blitting

```c
void render(void) {
    SDL_Surface* sprite = a_Image("resources/sprite.png");
    a_Blit(sprite, 100, 100);
}
```

### Sprite Rendering

```c
typedef struct {
    char* filename;
    int x, y;
    int w, h;
} Sprite;

void drawSprite(Sprite* sprite) {
    SDL_Surface* surf = a_Image(sprite->filename);
    if (surf) {
        a_Blit(surf, sprite->x, sprite->y);
    }
}

// Usage
Sprite player = {"resources/player.png", 100, 100, 32, 32};
drawSprite(&player);
```

### Animated Sprites

```c
typedef struct {
    char* filename;
    int frameWidth, frameHeight;
    int currentFrame;
    int numFrames;
} AnimatedSprite;

void drawAnimatedSprite(AnimatedSprite* anim, int x, int y) {
    SDL_Surface* spritesheet = a_Image(anim->filename);
    if (!spritesheet) return;

    SDL_Rect srcRect = {
        anim->currentFrame * anim->frameWidth,
        0,
        anim->frameWidth,
        anim->frameHeight
    };

    a_BlitSurfRect(spritesheet, srcRect, x, y, 2);  // 2× scale
}

// Usage
AnimatedSprite walkAnim = {
    "resources/walk_cycle.png",
    32, 32,  // Frame size
    0,       // Current frame
    8        // Total frames
};

// In game loop
walkAnim.currentFrame = (walkAnim.currentFrame + 1) % walkAnim.numFrames;
drawAnimatedSprite(&walkAnim, playerX, playerY);
```

## Complete Example

```c
#include "Archimedes.h"

typedef struct {
    SDL_Surface* sprite;
    int x, y;
} GameObject;

GameObject player;
GameObject enemies[10];
SDL_Surface* background;

void loadAssets(void) {
    // Load and cache all images
    background = a_Image("resources/background.png");
    player.sprite = a_Image("resources/player.png");

    for (int i = 0; i < 10; i++) {
        enemies[i].sprite = a_Image("resources/enemy.png");  // Cached after first load
        enemies[i].x = rand() % SCREEN_WIDTH;
        enemies[i].y = rand() % SCREEN_HEIGHT;
    }

    player.x = SCREEN_WIDTH / 2;
    player.y = SCREEN_HEIGHT / 2;
}

void render(float dt) {
    // Draw background
    a_Blit(background, 0, 0);

    // Draw enemies
    for (int i = 0; i < 10; i++) {
        a_Blit(enemies[i].sprite, enemies[i].x, enemies[i].y);
    }

    // Draw player
    a_Blit(player.sprite, player.x, player.y);
}

void logic(float dt) {
    a_DoInput();

    // Screenshot on F12
    if (app.keyboard[SDL_SCANCODE_F12]) {
        a_Screenshot(app.renderer, "screenshot.png");
    }

    // Movement
    if (app.keyboard[SDL_SCANCODE_W]) player.y -= 5;
    if (app.keyboard[SDL_SCANCODE_S]) player.y += 5;
    if (app.keyboard[SDL_SCANCODE_A]) player.x -= 5;
    if (app.keyboard[SDL_SCANCODE_D]) player.x += 5;
}

int main(void) {
    a_Init(SCREEN_WIDTH, SCREEN_HEIGHT, "Image Example");

    loadAssets();

    app.delegate.logic = logic;
    app.delegate.draw = render;

    while (app.running) {
        a_PrepareScene();
        app.delegate.logic(a_GetDeltaTime());
        app.delegate.draw(a_GetDeltaTime());
        a_PresentScene();
    }

    a_Quit();  // Automatically cleans up image cache
    return 0;
}
```

## Cache Management

### Cache Structure

```c
typedef struct _aImageCacheNode_t {
    SDL_Surface* surf;
    int ID;
    char filename[MAX_FILENAME_LENGTH];
    struct _aImageCacheNode_t* next;
} aImageCacheNode_t;

typedef struct {
    aImageCacheNode_t* head;
} aImageCache_t;

extern aImageCache_t* app.img_cache;
```

### Automatic Cleanup

The image cache is automatically cleaned up when `a_Quit()` is called:

```c
a_Quit();  // Frees all cached surfaces and cache memory
```

### Manual Cleanup (Advanced)

```c
int a_CleanUpImageCache(aImageCache_t* head);
```

Manually cleans up the image cache. Typically not needed as `a_Quit()` handles this.

## Surface Properties

### Getting Image Dimensions

```c
SDL_Surface* img = a_Image("sprite.png");
if (img) {
    printf("Image size: %dx%d\n", img->w, img->h);
    printf("Bytes per pixel: %d\n", img->format->BytesPerPixel);
}
```

### Checking if Image Loaded

```c
SDL_Surface* img = a_Image("maybe_missing.png");
if (img == NULL) {
    printf("Image not found, using default\n");
    img = a_Image("resources/default.png");
}
```

## Best Practices

1. **Preload images at startup** to avoid loading delays during gameplay
2. **Check for NULL** after loading to handle missing files gracefully
3. **Use consistent paths** - different paths to same file create duplicate cache entries
4. **Don't free cached surfaces manually** - they're managed by the cache
5. **Use relative paths** from your executable location

## Supported Formats

The image system uses SDL2_image with PNG support enabled. Only **PNG format** is guaranteed to work.

## Performance Notes

- First load: Disk I/O + decoding (slow)
- Subsequent loads: Cache lookup (fast, O(n) where n = cached images)
- Cache uses linked list - lookup time increases with more unique images
- Images remain in cache until `a_Quit()` is called
- No automatic cache eviction - all loaded images stay in memory

## Error Messages

Common error scenarios:

```c
// File not found
a_Image("missing.png");  // Logs: "FATAL: Failed to load image: missing.png"

// Invalid format
a_Image("image.bmp");    // May fail if not PNG

// Memory allocation failure
// Logs: "FATAL: Failed to allocate memory for cache"
```

## Notes

- Image cache is initialized automatically by `a_Init()`
- Cache is cleaned up automatically by `a_Quit()`
- PNG format is required (configured in Makefile with `SDL2_IMAGE_FORMATS='["png"]'`)
- Images are stored as SDL surfaces, not textures
- For repeated rendering, consider converting to textures with `a_LoadTexture()`
