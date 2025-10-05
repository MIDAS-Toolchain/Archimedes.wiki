# Quick Start Guide

Get up and running with Archimedes in 5 minutes.

## Prerequisites

- GCC or Clang compiler
- SDL2 development libraries
- SDL2_image, SDL2_ttf, SDL2_mixer
- cJSON library
- Make

### Install Dependencies (Ubuntu/Debian)

```bash
sudo apt install build-essential libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev libcjson-dev
```

### Install Dependencies (macOS)

```bash
brew install sdl2 sdl2_image sdl2_ttf sdl2_mixer cjson
```

## Quick Test

### 1. Clone and Build

```bash
git clone https://github.com/McCoy1701/Archimedes.git
cd Archimedes
make native
./bin/native
```

You should see the demo window open!

## Your First Program

### 1. Create a New Project

```bash
mkdir my-game
cd my-game
```

### 2. Install Archimedes

```bash
cd /path/to/Archimedes
make shared
sudo make install
```

This installs:
- `/usr/lib/libArchimedes.so`
- `/usr/include/Archimedes.h`

### 3. Create Your Game

Create `main.c`:

```c
#include <Archimedes.h>

int playerX = 400;
int playerY = 300;

void logic(float dt) {
    a_DoInput();

    // Movement
    if (app.keyboard[SDL_SCANCODE_W]) playerY -= 5;
    if (app.keyboard[SDL_SCANCODE_S]) playerY += 5;
    if (app.keyboard[SDL_SCANCODE_A]) playerX -= 5;
    if (app.keyboard[SDL_SCANCODE_D]) playerX += 5;

    // Exit
    if (app.keyboard[SDL_SCANCODE_ESCAPE]) {
        app.running = 0;
    }
}

void render(float dt) {
    // Draw player
    a_DrawFilledCircle(playerX, playerY, 20, blue);

    // Draw text
    a_DrawText("Use WASD to move", 10, 10, 255, 255, 255,
               FONT_GAME, TEXT_ALIGN_LEFT, 0);
}

int main(void) {
    a_Init(SCREEN_WIDTH, SCREEN_HEIGHT, "My First Game");

    app.delegate.logic = logic;
    app.delegate.draw = render;

    while (app.running) {
        a_PrepareScene();
        app.delegate.logic(a_GetDeltaTime());
        app.delegate.draw(a_GetDeltaTime());
        a_PresentScene();
    }

    a_Quit();
    return 0;
}
```

### 4. Compile and Run

```bash
gcc main.c -o game -lArchimedes -lSDL2 -lSDL2_image -lSDL2_ttf -lSDL2_mixer -lcjson -lm
./game
```

## 30-Second Example

Minimal working program:

```c
#include <Archimedes.h>

void render(float dt) {
    a_DrawText("Hello, Archimedes!", SCREEN_WIDTH/2, SCREEN_HEIGHT/2,
               255, 255, 255, FONT_GAME, TEXT_ALIGN_CENTER, 0);
}

int main(void) {
    a_Init(1280, 720, "Hello");
    app.delegate.draw = render;

    while (app.running) {
        a_PrepareScene();
        a_DoInput();
        if (app.keyboard[SDL_SCANCODE_ESCAPE]) app.running = 0;
        app.delegate.draw(a_GetDeltaTime());
        a_PresentScene();
    }

    a_Quit();
    return 0;
}
```

## Common Patterns

### Draw Shapes

```c
a_DrawFilledRect(100, 100, 200, 100, 255, 0, 0, 255);  // Red rectangle
a_DrawCircle(300, 200, 50, green);                     // Green circle
a_DrawLine(0, 0, 800, 600, white);                     // White line
```

### Handle Input

```c
// Keyboard
if (app.keyboard[SDL_SCANCODE_SPACE]) {
    jump();
}

// Mouse
if (app.mouse.pressed) {
    printf("Clicked at %d, %d\n", app.mouse.x, app.mouse.y);
}

// Mouse wheel
if (app.mouse.wheel == 1) {
    zoom += 0.1;
    app.mouse.wheel = 0;
}
```

### Load Images

```c
SDL_Surface* sprite = a_Image("resources/player.png");
a_Blit(sprite, 100, 100);
```

### Frame-Rate Independent Movement

```c
float delta = a_GetDeltaTime();
playerX += velocity * delta;  // pixels per second
```

### Play Sound

```c
aAudioClip_t jump;
a_LoadSounds("sounds/jump.wav", &jump);
a_PlaySoundEffect(&jump);
```

## Project Structure

```
my-game/
├── main.c
├── Makefile
└── resources/
    ├── fonts/
    │   ├── EnterCommand.ttf
    │   ├── JetBrains.ttf
    │   └── CodePage437.png
    ├── images/
    │   └── player.png
    └── sounds/
        └── jump.wav
```

## Makefile Template

```makefile
CC = gcc
CFLAGS = -Wall -Wextra -ggdb
LIBS = -lArchimedes -lSDL2 -lSDL2_image -lSDL2_ttf -lSDL2_mixer -lcjson -lm

TARGET = game
SRC = main.c

all: $(TARGET)

$(TARGET): $(SRC)
	$(CC) $(SRC) -o $(TARGET) $(CFLAGS) $(LIBS)

clean:
	rm -f $(TARGET)

run: $(TARGET)
	./$(TARGET)
```

Then just:

```bash
make run
```

## Next Steps

- [Usage-Initialize](Usage-Initialize.md) - Framework initialization
- [Usage-Drawing](Usage-Drawing.md) - Graphics and rendering
- [Usage-Input](Usage-Input.md) - Keyboard and mouse
- [Usage-Text](Usage-Text.md) - Font rendering
- [Usage-Image](Usage-Image.md) - Image loading
- [Usage-Audio](Usage-Audio.md) - Sound effects
- [Usage-Delta-Time](Usage-Delta-Time.md) - Timing system

## Common Issues

### "Cannot find -lArchimedes"

```bash
# Make sure Archimedes is installed
cd /path/to/Archimedes
make shared
sudo make install
```

### "Cannot find Archimedes.h"

```bash
# Install headers
cd /path/to/Archimedes
sudo make install
```

### Fonts not loading

Make sure you have the font files in `resources/fonts/`:
- EnterCommand.ttf
- JetBrains.ttf
- CodePage437.png

Copy from the Archimedes repository if needed.

### Blank window

Make sure you're calling:
1. `a_PrepareScene()` at start of frame
2. Your drawing code
3. `a_PresentScene()` at end of frame

## Web Build (Emscripten)

```bash
# In the Archimedes directory
make EM
python3 -m http.server 8000
# Visit localhost:8000/index
```

## Tips

- Call `a_DoInput()` once per frame
- Use delta time for all movement
- Preload images at startup
- Check for `app.running` to detect quit events
- Use `SCREEN_WIDTH` and `SCREEN_HEIGHT` constants
- Colors are defined: `red`, `green`, `blue`, `white`, etc.

## Performance

- Target: 60 FPS
- Delta time handles variable frame rates
- Images are automatically cached
- Textures are faster than surfaces for repeated rendering

Happy coding! 🎮
