# raylib

[raylib](https://www.raylib.com) for hkl: a window, drawing, text and input for
games. It binds raylib 6.2.

```
import raylib;

int main() {
    mut Window window = switch by new Window(640, 480, "hello") {
        ok opened => opened,
        error failed => { return 1; },
    };
    (ref window).set_target_fps(60);
    while !(ref window).should_close() {
        Vector2 mouse = (ref window).mouse_position();
        Drawing frame = (borrow window).begin_drawing();
        (ref frame).clear(Color::ray_white());
        (ref frame).circle(copy mouse, 20.0, Color::maroon());
        (ref frame).text("move the mouse", 10, 10, 20, Color::dark_gray());
    }
    return 0;
}
```

`examples/bounce` is a complete program: `hklc run examples/bounce/main.hkl`.

## What it has

- `Window`: raylib's window from `InitWindow` to `CloseWindow`. raylib has one window
  in a program, so there is one `Window` at a time, and it stays on the thread that
  made it. `should_close`, the exit key, the title, the size of the screen, the
  target frame rate, the frame time, the time and the frame rate.
- Input on the `Window`: keys (`Key`) held, pressed and released, the keys pressed in
  a frame, buttons of the mouse (`MouseButton`), where the mouse is and its wheel.
- `Drawing`: `(borrow window).begin_drawing()` starts a frame, and the frame ends
  (`EndDrawing`) when the `Drawing` dies, so none is left open. It borrows the window
  while it lives: read the input of a frame before it. It draws: `clear`, pixels,
  lines, rectangles filled and outlined, circles, triangles, text, the frame rate.
- `Color`, `Vector2` and `Rectangle` are raylib's own structs, with raylib's colors
  as `Color::ray_white()`, `Color::maroon()` and the others.
- A failure is a `RaylibError` with a message.

What raylib has beyond this is in `raylib::raw`, every declaration of `raylib.h`,
called in `unsafe`.

## Using it

In `hkl.toml`:

```
[dependencies]
raylib = { git = "https://github.com/Hyper-Kepler-Language/common-raylib", version = "0.1" }
```

or, from a clone, `raylib = "../common-raylib"`.

The program is linked with the raylib library (`[link] libraries = ["raylib"]`), so
raylib has to be on the system:

- Windows: take `raylib-6.2_win64_msvc16.zip` from the
  [releases of raylib](https://github.com/raysan5/raylib/releases). Put `raylib.lib`
  where the linker finds it (`[link] search`, or the `LIB` path), and `raylib.dll`
  beside the program when you link with the DLL.
- Linux: build raylib from source with CMake (`-DBUILD_SHARED_LIBS=ON`) and install
  it, or take the Linux archive of the release and put `libraylib.so` on the paths of
  the system. raylib needs the X11 or Wayland libraries and OpenGL of the system.

## Systems

The package has a raw layer for each system it is made for: `raw.windows-x64.hkl`,
`raw.linux-x64.hkl` and `raw.linux-arm64.hkl`. `import raw;` takes the one of the
system the program is built for.

## Making the raw layer again

The raw files are made by `hklc bind` from `c/raylib.h`, in the repository's directory, on
the system each is for:

```
hklc bind c/raylib.h -o . --target x86_64-linux-gnu --check
```

with `--target` `x86_64-pc-windows-msvc`, `x86_64-linux-gnu` or `aarch64-linux-gnu`;
it writes `raw.<system>-<processor>.hkl`. `--check` builds a program of C and one of
hkl and compares the layout of every struct. CI makes each file again on its system
and fails when it differs from the one here. `lib.hkl` is written by hand; the command
never changes it.

## License

MIT, see `LICENSE`. raylib and its header in `c/` are under the zlib license (`c/LICENSE`).
