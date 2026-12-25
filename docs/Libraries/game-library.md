# game Library

::: warning
**You need to fetch this Library using** `get gauglib game`**.**

Windows and Linux. The GUI backend is Win32 on Windows and GTK3 on
Linux, so `game.surface` works on both. On Android there is no GUI
backend yet, so `game.surface` will error out - the math helpers work
everywhere.
:::

The game library wraps the `runtime.gui`, `runtime.image`, `runtime.time`,
and `runtime.audio` builtins into something you can actually make a game
with. You get a window with a canvas you can draw pixels to, keyboard and
mouse polling, a high-resolution clock, image loading with alpha-blended
blitting, and WAV playback.

```gaug
get gauglib game;

var s = game.surface("My Game", 800, 600);
var ball = game.vec(400, 300);
var vel = game.vec(200, -150);

while (s.alive()) -> (
    var dt = s.dt();

    ball.x += vel.x * dt;
    ball.y += vel.y * dt;
    if (ball.y < 10) -> ( vel.y = -vel.y; );

    s.fill("#102030");
    s.rect(ball.x - 8, ball.y - 8, 16, 16, "#ff6633", true);
    s.pump();
);
```

## game.surface

::: fn game.surface
title: string
width: number
height: number
> Creates a window with a canvas covering it. Returns a surface object.

The surface has these methods:

- `s.alive()` - is the window still open?
- `s.close()` - close the window
- `s.pump()` - process window events (call once per frame)
- `s.dt()` - seconds since the last `dt()` call
- `s.time()` - seconds since an arbitrary start point
- `s.fullscreen(on)` - borderless fullscreen on/off
- `s.size()` - `{width, height}` of the pixel buffer
- `s.fill(color)` - fill the whole canvas, `"#rrggbb"` or `0xRRGGBB`
- `s.clear()` - clear pixels and vector drawings
- `s.blit(img, x, y)` - draw an image from `runtime.image.load`, alpha blended
- `s.blitRegion(img, x, y, sx, sy, sw, sh)` - draw part of an image (spritesheets)
- `s.line / s.rect / s.text / s.repaint` - the usual canvas vector ops
- `s.pixels()` - a `runtime.bytes` buffer viewing the raw BGRA framebuffer
- `s.key(name)` - is a key held? `"a"`, `"space"`, `"up"`, `"f1"`, `"ctrl"`, ...
- `s.mouse()` - `{x, y, left, middle, right}` in window coordinates
- `s.on(event, fn)` / `s.off(event)` - event callbacks, fired inside `pump()`/`game.run`
:::

::: fn game.nums
text: string
> Parses a comma-separated number string into a list of numbers.

Useful for event payloads - `game.nums(e.text)` on a `"mousemove"` event
gives you `[x, y]`.
:::

::: warning
Surface canvases run in **immediate mode**: `line`/`rect`/`text` draw
directly into the framebuffer, so nothing accumulates between frames.
Plain `runtime.gui.canvas` objects stay retained-mode - their drawings
persist until `canvas.clear()`.
:::

::: warning
`canvas.pixels()` gives you the live framebuffer as a buffer. Each pixel
is 4 bytes in BGRA order, so `runtime.bytes.readU32`/`writeU32` reads and
writes whole pixels. The buffer stays valid until the canvas is destroyed
or resized - after a resize, get a fresh one.
:::

## game.run

::: fn game.run
surface: the object from `game.surface`
tick: function - called once per frame with `dt` in seconds
fps: number - target frame rate, `0` for uncapped
> Runs the game loop until the window closes.

```gaug
const func tick(dt) -> (
    ball.x += vel.x * dt;
    # ... draw stuff ...
);

game.run(s, tick, 60);
```
:::

## Math helpers

These are plain functions, they work without a window:

- `game.clamp(v, lo, hi)`, `game.lerp(a, b, t)`, `game.approach(cur, target, maxDelta)`
- `game.vec(x, y)` - a `{x, y}` dict, plus `vadd`, `vsub`, `vmul`, `vdot`, `vlen`, `vlen2`, `vnorm`, `vdist`, `vdist2`, `vrotate`
- `game.rect(x, y, w, h)` - a `{x, y, w, h}` dict, plus `rectContains`, `rectsOverlap`, `rectCenter`
- `game.rgb(r, g, b)` - `0xRRGGBB` color number from 0-255 channels

## runtime primitives it sits on

You can skip the library and call these directly:

- `runtime.time()` - seconds, monotonic, sub-millisecond precision
- `runtime.image.load(path)` - PNG/BMP/TGA/JPEG/GIF via stb_image, returns `{width, height, pixels}` where pixels is an RGBA buffer
- `runtime.gui.key(nameOrCode)` - global key state (works even without window focus)
- `runtime.gui.mouse(win?)` - cursor position + button states
- `runtime.gui.fullscreen(win, on)` - borderless fullscreen toggle
- `runtime.audio.play(path)` - play a WAV file, non-blocking
- `runtime.audio.beep(freq, ms)` - synthesize a sine tone
- `runtime.audio.stop()` - stop playback

Canvas events beyond the widget ones: `"keydown"`, `"keyup"`, `"close"` on
the window; `"mousemove"`, `"mousedown"`, `"mouseup"`, `"mousewheel"`,
`"resize"` on the canvas. `s.on()` routes them for you - you don't pick
the target.

The handler gets a dict with `type`, `widget`, and `text`:

| event | text payload |
|---|---|
| `keydown` / `keyup` | key name (`"a"`, `"space"`, `"left"`, `"f1"`, ...) |
| `mousemove` | `"x,y"` |
| `mousedown` / `mouseup` | `"x,y,button"` (1=left, 2=right, 3=middle) |
| `mousewheel` | `"delta,x,y"` |
| `resize` | `"w,h"` |
| `close` | - |

```gaug
const func on_key(e) -> (
    if (e.text == "space") -> ( jump(); );
);

s.on("keydown", on_key);
```

::: warning
Key events need window focus (they come from `WM_KEYDOWN`). For input that
works even when the window isn't focused, poll with `s.key()` instead -
or use both: callbacks for "pressed" edges, polling for "held" state.
:::

::: warning
Polling (`s.key()`, `s.mouse()`) is the right way to read input in a game
loop. The queued events are there if you want them, but a busy mouse will
fill the queue between pumps.
:::

::: warning
`runtime.audio.play` only handles WAV files. `runtime.audio.beep`
synthesizes a tone, no file needed. Both are Windows-only for now - on
Linux and Android they return an error.
:::
