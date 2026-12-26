# labelle-imgui

[Dear ImGui](https://github.com/ocornut/imgui) as a GUI plugin for
[labelle](https://github.com/labelle-toolkit) games.

## Use it

In `project.labelle`:

```zig
.backend_package = .{
    .name = "bgfx",
    .repo = "github.com/labelle-toolkit/labelle-bgfx",
    .version = "0.62.2",
},
.gui = .{
    .package = "github.com/labelle-toolkit/labelle-imgui",
    .version = "0.24.1",
},
```

## Versions that go together

| labelle-imgui | labelle-bgfx | labelle-assembler |
|---|---|---|
| 0.24.1 | 0.62.2 | 0.154.0 or newer |
| 0.24.0 | 0.62.0, 0.62.1 | 0.154.0 or newer |
| 0.23.1 | 0.61.0, 0.61.1 | any that supports the backend |

- **labelle-bgfx:** the plugin and the backend compile against the same zbgfx,
  so they have to be updated together. `tools/check_pins.py` checks this
  repo's pin against the latest labelle-bgfx release.
- **labelle-assembler:** since 0.24.0, `gui.labelle` names the backend by its
  provider ID (`labelle.bgfx`). An older assembler does not know that field and
  stops with `could not parse GUI manifest`.

## Backends

There is a bridge for bgfx, in `bridges/bgfx`. A bridge for another backend is
a new entry in `.backend_bridges` in `gui.labelle`, under the `.id` that backend
declares in its `backend.manifest.v2.zon`.
