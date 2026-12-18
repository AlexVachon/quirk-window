# window

Open windows and draw in them from Quirk: shapes, text, images,
keyboard and mouse events, and a frame loop.

```quirk
use window

w := window.open("Hello", 640, 480)
x := 0
while w.is_open() {
    for e in w.events() {
        if e.kind == "key_down" and e.key == "escape" { w.close() }
    }
    if not w.is_open() { break }
    w.clear(window.rgb(30, 30, 40))
    w.rect(x, 200, 80, 80, window.rgb(80, 160, 255))
    w.text("Hello from Quirk", 20, 20, window.white(), scale=2)
    w.present()
    x = (x + 4) % 640
    window.sleep(16)
}
```

Or let `window.run` drive the loop:

```quirk
use window

define frame(w: window.Window, events: List) -> void {
    w.clear(window.black())
    pos := w.mouse()
    w.circle(pos.0, pos.1, 20, window.yellow())
}

window.run(window.open("Follow the mouse", 800, 600), frame)
```

## API

| | |
|---|---|
| `window.open(title, w, h, resizable=, hidden=, vsync=, headless=, borderless=, min_width=, min_height=, max_width=, max_height=, maximized=, fullscreen=, always_on_top=)` | A new `Window` (throws `WindowError` if it can't) |
| `w.events()` / `w.wait_event(timeout_ms)` | `Event`s: `kind` = `close`, `key_down` / `key_up` (`key`, `shift`, `ctrl`...), `text`, `mouse_move` / `mouse_down` / `mouse_up` (`x`, `y`, `button`; `shift` / `ctrl` / `alt` / `meta` held), `wheel`, `resize`, `focus`, `blur`, `compose` (an input method composing: `text`, `cursor`, `length`) |
| `w.clear`, `rect`, `line`, `point`, `circle`, `text`, `image` | Drawing; `present()` shows the frame. `image(img, x, y, width=, height=, src_x=, src_y=, src_w=, src_h=, alpha=)` scales, crops (sprite sheets) and fades |
| `w.load_image(path)` | An `Image` from PNG (with transparency), JPEG, BMP, GIF (first frame) or TGA |
| `w.canvas(width, height)`, `w.draw_into(c)` / `draw_into(null)` | A `Canvas`: an image to draw into once (at the window's resolution) and draw with `image` each frame — what doesn't change every frame; `c.ok()` false once it must be drawn again (the GPU lost it, the scale changed) |
| `w.width()`, `height()`, `mouse()`, `key_down(name)`, `set_title`, `close`, `is_open` | Window state |
| `w.keep_open`, `w.on_close` | Handle the close button yourself ("save changes?"); `fn()` run just before it closes, its size and place still readable |
| `w.set_size(width, height)`, `position()`, `move(x, y)`, `center()` | Its size (logical pixels; a `resize` event follows) and place on the screen |
| `w.set_size_limits(min_width=, min_height=, max_width=, max_height=)` | How far the user can resize it (0: no limit) |
| `w.minimize()`, `maximize()`, `restore()`, `set_fullscreen(on)`, `set_always_on_top(on)`, `set_resizable(on)` | Its state; `maximized()`, `minimized()`, `fullscreen()`, `always_on_top()`, `resizable()` read it back. Each `set_` is false where the system can't (always on top needs SDL 2.0.16) |
| `window.displays()` → `Display`s, `w.display()` | The screens: `name`, `x`, `y`, `width`, `height` and `usable_*` (without the taskbar / dock); the one the window is on |
| `w.set_pointer(name)`, `pointer()` | The mouse pointer: `arrow`, `text` (I-beam), `hand`, `wait`, `progress`, `crosshair`, `move`, `not_allowed`, `resize_ew` / `resize_ns` / `resize_nwse` / `resize_nesw` |
| `w.clip(x, y, width, height)`, `w.unclip()` | Only draw inside a rectangle (scrolling areas, panels) |
| `window.clipboard()`, `window.set_clipboard(text)` | Copy and paste through the system clipboard |
| `window.clipboard_image()` | The clipboard's picture (a screenshot) as a PNG's bytes, `""` if none — read with PowerShell (Windows, WSL), `osascript` (macOS), `wl-paste` / `xclip` (Linux) |
| `window.set_clipboard_image(png)` | The picture `clipboard_image()` gives from now, this program's own (tests) |
| `window.load_font(path, size, fallback=true)` → `Font` | A TrueType / OpenType font; `w.text(..., font=f)`, `f.width(text)`, `f.ascent`, `f.descent`, `f.line_height`, `f.covers(text)`. UTF-8 text: characters the font lacks (CJK, Hangul, Arabic, Hebrew, Thai...) come from installed system fonts, or ones you add with `f.add_fallback(path)`. A file at a size is loaded once while in use (the same `Font` again: a program holds 32 at most), released once every one that got it called `f.free()` |
| `window.is_rtl(text)`, `window.has_rtl(text)`; `f.caret_x(text, i)`, `f.index_at(text, x)`, `f.selection(text, a, b)` | Right-to-left text: Hebrew and Arabic are drawn in visual order (Unicode bidi), Arabic letters joined; carets, clicks and selections for text fields |
| `w.text_input_area(x, y, width, height)` | Where the cursor is, so an input method's candidate list opens next to it (see the `compose` event) |
| `w.access_active()`, `w.access_update(...)`, `access_focus`, `access_changed`, `access_announce` | Screen readers: send an accessibility tree (Windows UI Automation — experimental, `QUIRK_ACCESSIBILITY=1`); requests come back as `access` events. `ui` does this for you |
| `w.scale()` | Physical pixels per drawing pixel — 2.0 on a Retina / 200% screen (see High DPI) |
| `w.screenshot(path)`, `w.pixel(x, y)` | Read back what was drawn (BMP at full resolution / 0xRRGGBB) |
| `window.run(w, frame, fps=60)` | Frame loop |
| `window.rgb`, `rgba`, `hex`, `channels`, `white()`, `black()`, `red()`... | Colours (Ints, 0xAARRGGBB) |
| `window.text_width(text, scale)`, `ticks()`, `sleep(ms)`, `available()` | Helpers |

Text uses the compiler's built-in 8x16 font (ASCII + Latin-1), or a
TrueType font you load (`window.load_font`) — no font file ships with it. Several
windows can be open at once; open and draw from the main program, not
from an `async` task. `headless=true` draws off-screen with no display
(tests, CI).

## High DPI

Everything is in drawing pixels: a 400 x 300 window, a 16 px font and a
10 px margin come out the same physical size on every screen. On a
high-density screen (macOS Retina, Windows at 150% / 200%, Wayland
scaling) text, circles and images use the full resolution, so they stay
sharp; `w.scale()` says how many physical pixels a drawing pixel is (use
it to pick an `@2x` image). Where the system doesn't scale windows (X11),
set `QUIRK_UI_SCALE=2` (or `GDK_SCALE`) — fractional values like `1.5`
work too. `w.pixel(x, y)` reads the middle of a drawing pixel; at a
fractional scale, the edges of shapes and images are resampled.

## Requirements

- The Quirk compiler 7.33.0+ (its runtime has the `Window_*` functions and the image decoder).
- SDL2, loaded when the first window opens:
  `sudo apt install libsdl2-2.0-0` (Debian / Ubuntu),
  `brew install sdl2` (macOS). `window.available()` checks.

Bundled with the compiler at `<QUIRK_HOME>/packages/window/`, so
`use window` works out of the box; this repo is its canonical home:

```bash
quirk install window            # latest tag from this repo
quirk install window@1.1.0      # pinned
```

## License

MIT (see [`LICENSE`](LICENSE)).
