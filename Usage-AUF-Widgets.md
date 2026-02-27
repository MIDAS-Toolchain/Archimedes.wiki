# AUF Widgets

The AUF (Archimedes UI Format) system defines UI widgets in text files that are loaded at runtime. This allows you to design menus, settings panels, and HUDs without recompiling.

## Overview

The widget system provides:
- Text-based widget definitions (`.auf` files)
- 6 widget types: Button, Select, Slider, Input, Control, Container
- Flexible layout modes (manual, horizontal, vertical, grid)
- Texture support with per-state images
- Keyboard and mouse navigation
- Hot-reloading by calling `a_WidgetsInit()` again

## Core Functions

### `a_WidgetsInit()`
```c
void a_WidgetsInit(const char* filename);
```
Loads widgets from an AUF file. Frees any previously loaded widgets first.

### `a_DoWidget()`
```c
void a_DoWidget(void);
```
Processes widget input (mouse hover, clicks, keyboard navigation). **Call once per frame** in your logic function, after `a_DoInput()`.

### `a_DrawWidgets()`
```c
void a_DrawWidgets(void);
```
Renders all loaded widgets. **Call once per frame** in your draw function.

### `a_GetWidget()`
```c
aWidget_t* a_GetWidget(const char* name);
```
Returns a pointer to a top-level widget by name.

### `a_GetContainerFromWidget()`
```c
aContainerWidget_t* a_GetContainerFromWidget(const char* name);
```
Returns the container data for a named container widget.

### `a_WidgetCacheFree()`
```c
int a_WidgetCacheFree(void);
```
Frees all loaded widgets. Called automatically by `a_WidgetsInit()`.

## Basic Example

### AUF File (`resources/widgets/main_menu.auf`)

```
[WT_CONTAINER.main_menu]
(x,y):(
    calc(
    SCREEN.w/2 - THIS.w / 2
    ),
    calc(
    SCREEN.h / 2 - THIS.h / 2
    )
)
label:"Main Menu"
toggle_label:0
boxed:1
hidden:0
padding:12
flex:2
spacing:20
texture:1
(w,h):(
    200,
    250
)
background:"resources/assets/UI/container/background.png"
fg:[255,255,0,255]
bg:[129,151,150,255]
[[WT_BUTTON.play]]
(x,y):(10,10)
label:"Play"
toggle_label:1
boxed:1
padding:5
texture:1
(w,h):(20,20)
background:"resources/assets/UI/button/Blue_Button.png"
pressed:"resources/assets/UI/button/Blue_Button_p.png"
hovering:"resources/assets/UI/button/Blue_Button_h.png"
disabled:"resources/assets/UI/button/Blue_Button_d.png"
(text_x,text_y):(3,3)
button_drop_offset:5
fg:[0,0,0,255]
bg:[164,221,219,0]
[[WT_BUTTON.quit]]
(x,y):(10,10)
label:"Quit"
toggle_label:1
boxed:1
padding:1
texture:1
(w,h):(20,20)
background:"resources/assets/UI/button/Blue_Button.png"
pressed:"resources/assets/UI/button/Blue_Button_p.png"
hovering:"resources/assets/UI/button/Blue_Button_h.png"
disabled:"resources/assets/UI/button/Blue_Button_d.png"
(text_x,text_y):(3,3)
button_drop_offset:5
fg:[0,0,0,255]
bg:[164,221,219,0]
```

### Game Code

```c
#include <Archimedes.h>

static void play_action(void);
static void quit_action(void);

void MenuInit(void)
{
    a_WidgetsInit("resources/widgets/main_menu.auf");
    app.active_widget = a_GetWidget("main_menu");

    aContainerWidget_t* con = a_GetContainerFromWidget("main_menu");
    for (int i = 0; i < con->num_components; i++)
    {
        aWidget_t* w = &con->components[i];
        if (strcmp(w->name, "play") == 0) w->action = play_action;
        if (strcmp(w->name, "quit") == 0) w->action = quit_action;
    }
}

void MenuLogic(float dt)
{
    a_DoInput();
    a_DoWidget();
}

void MenuDraw(float dt)
{
    a_DrawWidgets();
}
```

## AUF File Syntax

### Widget Definitions

Top-level widgets use single brackets:
```
[WT_BUTTON.my_button]
```

Container components use double brackets:
```
[[WT_BUTTON.child_button]]
```

The format is `[WT_TYPE.name]` where `WT_TYPE` is the widget type and `name` is a unique identifier used with `a_GetWidget()`.

### Property Types

**Integers:**
```
padding:5
hidden:0
```

**Strings:**
```
label:"Play Game"
```

**Coordinate pairs:**
```
(x,y):(100,50)
(w,h):(200,100)
(text_x,text_y):(3,3)
```

Valid key pairs: `(x,y)`, `(w,h)`, `(text_x,text_y)`, `(row,col)`, `(grid_x,grid_y)`. Invalid key pairs produce an error and crash.

**Coordinate pairs with calc():**
```
(x,y):(calc(SCREEN.w/2 - THIS.w/2), calc(SCREEN.h/2 - THIS.h/2))
```

See [Calc Expressions](#calc-expressions) for full details.

**Color arrays (RGBA):**
```
fg:[255,255,255,255]
bg:[50,50,50,200]
ag:[0,255,0,255]
```

**String arrays:**
```
options:["Easy","Normal","Hard"]
```

## Widget Types

### WT_BUTTON

A clickable button.

```
[WT_BUTTON.submit]
(x,y):(10,10)
(w,h):(100,40)
label:"Submit"
toggle_label:1
boxed:1
padding:5
fg:[255,255,255,255]
bg:[80,80,80,255]
```

**Button-specific properties:**

| Property | Type | Description |
|----------|------|-------------|
| `on_release` | int (0/1) | `0` = fire action on press (default), `1` = fire on release |
| `button_drop_offset` | int | Vertical text offset when pressed (for press animation) |

**Setting action in code:**
```c
aWidget_t* btn = a_GetWidget("submit");
btn->action = my_callback_function;
```

### WT_SELECT

A selector that cycles through options with Left/Right or A/D keys.

```
[WT_SELECT.difficulty]
(x,y):(50,50)
label:"Difficulty"
toggle_label:1
boxed:1
options:["Easy","Normal","Hard"]
fg:[255,255,255,255]
bg:[80,80,80,255]
```

**Select-specific properties:**

| Property | Type | Description |
|----------|------|-------------|
| `options` | string array | List of selectable options |

**Reading value in code:**
```c
aWidget_t* sel = a_GetWidget("difficulty");
aSelectWidget_t* data = (aSelectWidget_t*)sel->data;
int current_index = data->index;
char* current_text = data->options[data->index];
```

### WT_SLIDER

A horizontal slider (0-100 range).

```
[WT_SLIDER.volume]
(x,y):(50,100)
label:"Volume"
toggle_label:1
boxed:1
step:5
fg:[255,255,255,255]
bg:[80,80,80,255]
```

**Slider-specific properties:**

| Property | Type | Description |
|----------|------|-------------|
| `step` | int | Value increment per input (default 1) |
| `wait_on_change` | int (0/1) | Add delay between value changes |

**Reading value in code:**
```c
aWidget_t* slider = a_GetWidget("volume");
aSliderWidget_t* data = (aSliderWidget_t*)slider->data;
int volume = data->value;  // 0-100
```

### WT_INPUT

A text input field.

```
[WT_INPUT.player_name]
(x,y):(50,150)
label:"Name"
toggle_label:1
boxed:1
max_length:16
visible_length:8
text_offset:10
fg:[255,255,255,255]
bg:[80,80,80,255]
```

**Input-specific properties:**

| Property | Type | Description |
|----------|------|-------------|
| `max_length` | int | Maximum characters allowed |
| `visible_length` | int | Number of visible characters |
| `text_offset` | int | Spacing between label and input box |

**Reading value in code:**
```c
aWidget_t* input = a_GetWidget("player_name");
aInputWidget_t* data = (aInputWidget_t*)input->data;
char* entered_text = data->text;
```

Activate with Enter/Space or click. Press Escape to deactivate. Double-click to clear.

### WT_CONTROL

A key binding capture widget. When activated, waits for a key press and stores its scancode.

```
[WT_CONTROL.jump_key]
(x,y):(50,200)
label:"Jump"
toggle_label:1
boxed:1
fg:[255,255,255,255]
bg:[80,80,80,255]
```

**Reading value in code:**
```c
aWidget_t* ctrl = a_GetWidget("jump_key");
aControlWidget_t* data = (aControlWidget_t*)ctrl->data;
int scancode = data->value;
```

### WT_CONTAINER

A layout container that groups child widgets together.

```
[WT_CONTAINER.settings]
(x,y):(100,100)
(w,h):(300,400)
label:"Settings"
toggle_label:0
boxed:1
flex:2
spacing:15
fg:[255,255,255,255]
bg:[50,50,50,200]
[[WT_SLIDER.volume]]
label:"Volume"
...
[[WT_SELECT.quality]]
label:"Quality"
...
[[WT_BUTTON.apply]]
label:"Apply"
...
```

**Container-specific properties:**

| Property | Type | Description |
|----------|------|-------------|
| `flex` | int | Layout mode: `0`=manual, `1`=horizontal, `2`=vertical, `3`=grid |
| `spacing` | int | Gap between components in pixels |
| `row` | int | Grid rows (flex mode 3 only) |
| `col` | int | Grid columns (flex mode 3 only) |
| `grid_x` | int | Grid cell x offset (flex mode 3 only) |
| `grid_y` | int | Grid cell y offset (flex mode 3 only) |

## Common Properties

These properties work on all widget types:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `x`, `y` | int or calc() | 0 | Position in pixels (supports `calc()` expressions) |
| `w`, `h` | int or calc() | 0 | Size in pixels (supports `calc()` expressions) |
| `label` | string | "" | Display text |
| `toggle_label` | int | 0 | `1` = show label text |
| `boxed` | int | 0 | `1` = draw background box |
| `hidden` | int | 0 | `1` = widget is invisible and non-interactive |
| `padding` | int | 0 | Space around content |
| `fg` | RGBA | [0,0,0,0] | Foreground/text color |
| `bg` | RGBA | [0,0,0,0] | Background color |
| `ag` | RGBA | fg | Active color (when widget is active). Defaults to `fg` if not set |
| `texture` | int | 0 | `1` = use texture images for states |
| `on_release` | int | 0 | `0` = fire on press, `1` = fire on release |
| `text_x` | int | 0 | Text x offset |
| `text_y` | int | 0 | Text y offset |
| `button_drop_offset` | int | 0 | Text drop on press |

## Texture Mode

When `texture:1`, widgets use images for their visual states instead of colored boxes:

```
[WT_BUTTON.play]
texture:1
background:"resources/assets/UI/button/normal.png"
pressed:"resources/assets/UI/button/pressed.png"
hovering:"resources/assets/UI/button/hover.png"
disabled:"resources/assets/UI/button/disabled.png"
```

| Property | State | Description |
|----------|-------|-------------|
| `background` | WI_BACKGROUND | Normal/default appearance |
| `pressed` | WI_PRESSED | While being clicked or activated |
| `hovering` | WI_HOVERING | Mouse hover or keyboard focus |
| `disabled` | WI_DISABLED | Non-interactive state |

Image paths are relative to your project root.

## Flex Layout Modes

### Flex 0 - Manual
No automatic layout. Each component uses its own `(x,y)` as absolute position within the container.

### Flex 1 - Horizontal
Components arranged left to right. Each component's x position is calculated automatically based on the previous component's width plus `spacing`.

### Flex 2 - Vertical
Components arranged top to bottom. Each component's y position is calculated automatically based on the previous component's height plus `spacing`.

```
[WT_CONTAINER.menu]
flex:2
spacing:20
[[WT_BUTTON.btn1]]
label:"First"
[[WT_BUTTON.btn2]]
label:"Second"
[[WT_BUTTON.btn3]]
label:"Third"
```

### Flex 3 - Grid
Components arranged in a grid. Requires `row`, `col`, `grid_x`, `grid_y`.

```
[WT_CONTAINER.inventory]
flex:3
(row,col):(4,7)
(grid_x,grid_y):(10,10)
spacing:5
[[WT_BUTTON.slot_0]]
(x,y):(0,0)
[[WT_BUTTON.slot_1]]
(x,y):(1,0)
[[WT_BUTTON.slot_2]]
(x,y):(2,0)
```

In grid mode, component `(x,y)` refers to (column, row) position in the grid, not pixel coordinates.

## Calc Expressions

Use `calc()` in coordinate pair values to compute positions and sizes dynamically instead of hardcoding pixel values.

### Syntax

```
(x,y):(calc( expression ), calc( expression ))
```

Supports standard math operators with correct precedence: `+`, `-`, `*`, `/`, and parenthesized sub-expressions.

### Constants

| Constant | Description |
|----------|-------------|
| `SCREEN.w` | Screen width in pixels |
| `SCREEN.h` | Screen height in pixels |
| `THIS.w` | This widget's width (resolved after flex layout) |
| `THIS.h` | This widget's height (resolved after flex layout) |
| `THIS.x` | This widget's x position |
| `THIS.y` | This widget's y position |
| `widget_name.w` | Another widget's width |
| `widget_name.h` | Another widget's height |
| `widget_name.x` | Another widget's x position |
| `widget_name.y` | Another widget's y position |

Widget references use the widget's name (not its type). The referenced widget must be defined earlier in the .auf file. Widget names must be unique across all types — duplicates produce an error and crash.

### Examples

Center a container on screen:
```
[WT_CONTAINER.main_menu]
(x,y):(calc(SCREEN.w/2 - THIS.w/2), calc(SCREEN.h/2 - THIS.h/2))
flex:2
spacing:20
```

Place a second container to the right of an existing one:
```
[WT_CONTAINER.sidebar]
(x,y):(calc(main_menu.x + main_menu.w + 20), calc(main_menu.y))
```

Place a widget at the right edge with a margin:
```
(x,y):(calc(SCREEN.w - THIS.w - 20), 10)
```

Simple math without constants:
```
(x,y):(calc(1280/2 - 100), calc(720/2 - 50))
```

### Multi-line

Any parenthesized property can span multiple lines. The parser joins lines automatically when parentheses are unbalanced:
```
(x,y):(
    calc(
    SCREEN.w/2 - THIS.w / 2
    ),
    calc(
    SCREEN.h / 2 - THIS.h / 2
    )
)
```

This also works for simple values:
```
(w,h):(
    200,
    250
)
```

### THIS and Deferred Resolution

`THIS.w` and `THIS.h` reference the widget's own dimensions. For containers with `flex`, the dimensions are computed from child layout — so `THIS` is resolved **after** flex layout completes.

For non-container widgets, `THIS.w`/`THIS.h` resolve from the explicit `(w,h)` defined in the .auf file.

If `THIS.w` or `THIS.h` is used on a widget that has no dimensions (no flex, no explicit `(w,h)`), the parser prints an error and crashes:
```
AUF calc error: THIS.w used but widget 'broken' has no dimensions.
  Either define (w,h) before (x,y), or use flex:1 for row / flex:2 for column.
```

### Error Handling

The parser catches and crashes on these errors with a descriptive message:

- **Unknown constant** — e.g. `calc(FOO + 1)` prints known constants list
- **Expected a number** — e.g. `calc(+ 1)` where a value is missing
- **Division by zero** — e.g. `calc(100 / 0)`
- **Unbalanced parentheses** — a multi-line expression that never closes
- **Missing `:` separator** — e.g. `(x,y)(100,200)` without the colon
- **Missing `,` between keys or values** — e.g. `(xy):(100,200)` or `(x,y):(100 200)`
- **Unknown key pair** — e.g. `(a,b):(1,2)` instead of valid pairs like `(x,y)` or `(w,h)`
- **Widget not found** — e.g. `calc(sidebar.w)` when `sidebar` hasn't been defined yet
- **Unknown widget property** — e.g. `calc(main_menu.z)` instead of `.w`, `.h`, `.x`, `.y`
- **Duplicate widget name** — two widgets with the same name, even across different types

## Keyboard Navigation

Container widgets support full keyboard navigation:

- **Up / W** - Move focus to previous component
- **Down / S** - Move focus to next component
- **Left / A** - Decrease value (Select/Slider)
- **Right / D** - Increase value (Select/Slider)
- **Enter / Space** - Activate focused component

To enable keyboard navigation, set `app.active_widget` to the container:

```c
app.active_widget = a_GetWidget("main_menu");
```

The focused component shows the hover state. Mouse movement takes over focus when the mouse moves; keyboard takes over when arrow keys are pressed.

## Widget States

Widgets have four visual states:

| State | Value | Meaning |
|-------|-------|---------|
| `WI_BACKGROUND` | 0 | Normal/default |
| `WI_PRESSED` | 1 | Being clicked or activated |
| `WI_HOVERING` | 2 | Mouse hover or keyboard focus |
| `WI_DISABLED` | 3 | Non-interactive |

## Colors

### fg (Foreground)
The normal text color, used when the widget is not active.

### bg (Background)
The background box color when `boxed:1`.

### ag (Active)
The text color when the widget is the `app.active_widget`. If `ag` is not specified in the AUF file, it defaults to `fg`.

```
fg:[255,255,255,255]
ag:[0,255,100,255]
```

## Complete Example

### AUF File (`resources/widgets/settings.auf`)

```
[WT_CONTAINER.settings]
(x,y):(200,100)
(w,h):(400,350)
label:"Settings"
toggle_label:0
boxed:1
hidden:0
padding:12
flex:2
spacing:15
fg:[255,255,255,255]
bg:[40,40,40,220]
[[WT_SLIDER.music_vol]]
(x,y):(10,10)
label:"Music"
toggle_label:1
boxed:1
step:5
fg:[200,200,200,255]
bg:[60,60,60,255]
[[WT_SLIDER.sfx_vol]]
(x,y):(10,10)
label:"SFX"
toggle_label:1
boxed:1
step:5
fg:[200,200,200,255]
bg:[60,60,60,255]
[[WT_SELECT.resolution]]
(x,y):(10,10)
label:"Resolution"
toggle_label:1
boxed:1
options:["1280x720","1920x1080","2560x1440"]
fg:[200,200,200,255]
bg:[60,60,60,255]
[[WT_INPUT.player_name]]
(x,y):(10,10)
label:"Name"
toggle_label:1
boxed:1
max_length:16
visible_length:10
text_offset:8
fg:[200,200,200,255]
bg:[60,60,60,255]
[[WT_BUTTON.apply]]
(x,y):(10,10)
label:"Apply"
toggle_label:1
boxed:1
padding:5
fg:[255,255,255,255]
bg:[0,120,0,255]
[[WT_BUTTON.back]]
(x,y):(10,10)
label:"Back"
toggle_label:1
boxed:1
padding:5
fg:[255,255,255,255]
bg:[120,0,0,255]
```

### Game Code

```c
void SettingsInit(void)
{
    app.delegate.logic = settings_logic;
    app.delegate.draw = settings_draw;

    a_WidgetsInit("resources/widgets/settings.auf");
    app.active_widget = a_GetWidget("settings");

    aContainerWidget_t* con = a_GetContainerFromWidget("settings");
    for (int i = 0; i < con->num_components; i++)
    {
        aWidget_t* w = &con->components[i];
        if (strcmp(w->name, "apply") == 0)  w->action = apply_settings;
        if (strcmp(w->name, "back") == 0)   w->action = go_back;
    }
}

static void settings_logic(float dt)
{
    a_DoInput();

    if (app.keyboard[SDL_SCANCODE_ESCAPE])
    {
        app.keyboard[SDL_SCANCODE_ESCAPE] = 0;
        go_back();
    }

    a_DoWidget();
}

static void settings_draw(float dt)
{
    a_DrawWidgets();
}

static void apply_settings(void)
{
    aSliderWidget_t* music = (aSliderWidget_t*)
        a_GetWidget("music_vol")->data;
    aSliderWidget_t* sfx = (aSliderWidget_t*)
        a_GetWidget("sfx_vol")->data;
    aSelectWidget_t* res = (aSelectWidget_t*)
        a_GetWidget("resolution")->data;

    set_music_volume(music->value);
    set_sfx_volume(sfx->value);
    set_resolution(res->index);
}
```

## File Organization

```
my-game/
  resources/
    widgets/
      main_menu.auf
      settings.auf
      hud.auf
    assets/
      UI/
        button/
          normal.png
          pressed.png
          hover.png
          disabled.png
        container/
          background.png
```

## Notes

- AUF files must end with a newline
- Widget names must be unique within a file
- Container components are indexed in the order they appear
- `a_WidgetsInit()` frees previous widgets, so action callbacks must be re-assigned after each call
- `app.active_widget` is cleared when widgets are freed; set it again after loading
- On-press buttons (default) show a brief press animation before firing
- On-release buttons stay pressed until the mouse/key is released
- Parenthesized properties like `(x,y)` and `(w,h)` can span multiple lines — the parser joins lines until parentheses balance
- `THIS.w`/`THIS.h` in a `calc()` expression resolve after flex layout, so they reflect the final computed size
- Invalid AUF syntax (bad key pairs, unbalanced parens, malformed calc) prints a descriptive error and crashes
