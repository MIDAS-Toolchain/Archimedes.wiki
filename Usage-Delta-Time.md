# Delta Time

The delta time system provides frame-rate independent timing for smooth animations and game logic.

## Overview

Delta time represents the time elapsed since the last frame. Using delta time ensures your game runs at the same speed regardless of frame rate variations.

## Core Function

### `a_GetDeltaTime()`
```c
float a_GetDeltaTime(void);
```

Returns the time elapsed since the last frame in seconds.

**Example:**
```c
void logic(float dt) {
    float deltaTime = a_GetDeltaTime();

    // deltaTime is typically ~0.016 for 60 FPS
    // deltaTime is typically ~0.033 for 30 FPS
}
```

## Basic Usage

### Frame-Rate Independent Movement

```c
typedef struct {
    float x, y;
    float speed;  // pixels per second
} Player;

Player player = {100, 100, 200};  // 200 pixels/second

void updatePlayer(float dt) {
    float delta = a_GetDeltaTime();

    if (app.keyboard[SDL_SCANCODE_RIGHT]) {
        player.x += player.speed * delta;
    }
    if (app.keyboard[SDL_SCANCODE_LEFT]) {
        player.x -= player.speed * delta;
    }
    if (app.keyboard[SDL_SCANCODE_UP]) {
        player.y -= player.speed * delta;
    }
    if (app.keyboard[SDL_SCANCODE_DOWN]) {
        player.y += player.speed * delta;
    }
}
```

At 60 FPS: `player.x += 200 * 0.016 = 3.2 pixels per frame`
At 30 FPS: `player.x += 200 * 0.033 = 6.6 pixels per frame`
Result: Same visual speed!

### Without Delta Time (WRONG)

```c
// BAD: Movement speed depends on frame rate
void updatePlayerWrong(void) {
    if (app.keyboard[SDL_SCANCODE_RIGHT]) {
        player.x += 5;  // Fast at 60 FPS, slow at 30 FPS!
    }
}
```

### With Delta Time (CORRECT)

```c
// GOOD: Movement speed is consistent
void updatePlayerCorrect(void) {
    float delta = a_GetDeltaTime();

    if (app.keyboard[SDL_SCANCODE_RIGHT]) {
        player.x += 300 * delta;  // 300 pixels/second at any FPS
    }
}
```

## Common Patterns

### Timers

```c
float timer = 0.0f;
float duration = 3.0f;  // 3 seconds

void update(float dt) {
    float delta = a_GetDeltaTime();

    timer += delta;

    if (timer >= duration) {
        printf("3 seconds have passed!\n");
        timer = 0.0f;  // Reset timer
    }
}
```

### Animations

```c
typedef struct {
    float frameTime;
    int currentFrame;
    float frameDuration;  // seconds per frame
} Animation;

Animation anim = {0.0f, 0, 0.1f};  // 10 frames per second

void updateAnimation(float dt) {
    float delta = a_GetDeltaTime();

    anim.frameTime += delta;

    if (anim.frameTime >= anim.frameDuration) {
        anim.currentFrame++;
        anim.frameTime = 0.0f;

        if (anim.currentFrame >= MAX_FRAMES) {
            anim.currentFrame = 0;  // Loop animation
        }
    }
}
```

### Smooth Interpolation

```c
float currentValue = 0.0f;
float targetValue = 100.0f;
float smoothSpeed = 5.0f;  // Higher = faster interpolation

void smoothUpdate(float dt) {
    float delta = a_GetDeltaTime();

    // Exponential smoothing
    currentValue += (targetValue - currentValue) * smoothSpeed * delta;

    // Linear interpolation
    // currentValue += smoothSpeed * delta * sign(targetValue - currentValue);
}
```

### Cooldown System

```c
float shootCooldown = 0.0f;
float shootDelay = 0.5f;  // Can shoot every 0.5 seconds

void handleShooting(float dt) {
    float delta = a_GetDeltaTime();

    // Decrease cooldown
    if (shootCooldown > 0.0f) {
        shootCooldown -= delta;
    }

    // Check if can shoot
    if (app.keyboard[SDL_SCANCODE_SPACE] && shootCooldown <= 0.0f) {
        shoot();
        shootCooldown = shootDelay;  // Reset cooldown
    }
}
```

## Physics Integration

### Velocity-Based Movement

```c
typedef struct {
    float x, y;
    float vx, vy;  // Velocity in pixels/second
    float ax, ay;  // Acceleration in pixels/second²
} PhysicsObject;

PhysicsObject obj = {100, 100, 0, 0, 0, 0};
float gravity = 500.0f;  // pixels/second²

void updatePhysics(float dt) {
    float delta = a_GetDeltaTime();

    // Apply gravity
    obj.ay = gravity;

    // Update velocity
    obj.vx += obj.ax * delta;
    obj.vy += obj.ay * delta;

    // Update position
    obj.x += obj.vx * delta;
    obj.y += obj.vy * delta;

    // Ground collision
    if (obj.y >= SCREEN_HEIGHT - 50) {
        obj.y = SCREEN_HEIGHT - 50;
        obj.vy = 0;
    }
}
```

### Damping/Friction

```c
float dampingFactor = 0.95f;  // 5% velocity loss per second

void applyDamping(float dt) {
    float delta = a_GetDeltaTime();

    // Exponential damping
    obj.vx *= pow(dampingFactor, delta);
    obj.vy *= pow(dampingFactor, delta);

    // Or simple linear damping
    // obj.vx -= obj.vx * 0.5f * delta;
    // obj.vy -= obj.vy * 0.5f * delta;
}
```

## Complete Example

```c
#include "Archimedes.h"
#include <math.h>

typedef struct {
    float x, y;
    float vx, vy;
    float speed;
} Entity;

Entity player = {400, 300, 0, 0, 250};  // 250 pixels/second max speed
float shootTimer = 0.0f;
float animTimer = 0.0f;
int animFrame = 0;

void logic(float dt) {
    a_DoInput();
    float delta = a_GetDeltaTime();

    // Movement with acceleration
    float accel = 1000.0f * delta;  // pixels/second²

    if (app.keyboard[SDL_SCANCODE_D]) {
        player.vx += accel;
    }
    if (app.keyboard[SDL_SCANCODE_A]) {
        player.vx -= accel;
    }
    if (app.keyboard[SDL_SCANCODE_W]) {
        player.vy -= accel;
    }
    if (app.keyboard[SDL_SCANCODE_S]) {
        player.vy += accel;
    }

    // Clamp velocity
    float speed = sqrtf(player.vx * player.vx + player.vy * player.vy);
    if (speed > player.speed) {
        player.vx = (player.vx / speed) * player.speed;
        player.vy = (player.vy / speed) * player.speed;
    }

    // Apply friction
    player.vx *= powf(0.9f, delta);
    player.vy *= powf(0.9f, delta);

    // Update position
    player.x += player.vx * delta;
    player.y += player.vy * delta;

    // Shooting cooldown
    if (shootTimer > 0.0f) {
        shootTimer -= delta;
    }

    if (app.keyboard[SDL_SCANCODE_SPACE] && shootTimer <= 0.0f) {
        printf("Shoot!\n");
        shootTimer = 0.25f;  // 4 shots per second
    }

    // Animation
    animTimer += delta;
    if (animTimer >= 0.1f) {
        animFrame = (animFrame + 1) % 8;
        animTimer = 0.0f;
    }
}

void render(float dt) {
    a_DrawFilledCircle((int)player.x, (int)player.y, 20, blue);

    char text[64];
    snprintf(text, sizeof(text), "Frame: %d", animFrame);
    a_DrawText(text, 10, 10, 255, 255, 255, FONT_GAME, TEXT_ALIGN_LEFT, 0);
}

int main(void) {
    a_Init(SCREEN_WIDTH, SCREEN_HEIGHT, "Delta Time Example");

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

## Delta Time Structure

The internal timing structure (advanced usage):

```c
typedef struct {
    unsigned int currentTime;
    unsigned int lastTime;
    unsigned int frameStart;
    unsigned int frameTime;
    unsigned int lastFrameCounterClear;
    int frames;
} aDeltaTime_t;

extern aDeltaTime_t app.time;
```

## Constants

```c
#define FPS 60.0
#define LOGIC_RATE (FPS / 1000)  // 0.06
```

## Best Practices

1. **Always use delta time for movement and animations**
   ```c
   position += velocity * delta;  // GOOD
   position += velocity;           // BAD
   ```

2. **Use delta time for timers**
   ```c
   timer += delta;                 // GOOD
   timer++;                        // BAD
   ```

3. **Delta time is in seconds, not milliseconds**
   ```c
   // At 60 FPS:
   delta ≈ 0.016 seconds (not 16 milliseconds)
   ```

4. **Call `a_GetDeltaTime()` once per frame**
   ```c
   float delta = a_GetDeltaTime();  // Cache it
   updatePlayer(delta);
   updateEnemies(delta);
   updateParticles(delta);
   ```

## Notes

- Delta time is automatically calculated between frames
- Target frame rate is 60 FPS (defined by `FPS` constant)
- Delta time values are typically 0.016-0.017 seconds at 60 FPS
- Frame rate may vary based on system performance
- Using delta time ensures consistent gameplay across different machines
