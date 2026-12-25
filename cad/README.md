# 3D files

- `project/`: the source, written in Partdown, the text format of Claude's 3D Builds. `main.asm.txt` places all six lamps side by side, each `*.part.txt` is one part, and `try_it.tab.txt` is the lit room scene. The file names are kept as that tool expects them.
- `export/oak-wall-lamp-concepts.step`: all six lamps as solids in mm, for any CAD program. Export it again after changing the source.

The driver, controller and 230 V compartment are plain blocks that only reserve space.
