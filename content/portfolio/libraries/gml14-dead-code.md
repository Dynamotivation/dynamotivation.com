+++
title = "GML 1.4 Dead Code"
description = "Find unused scripts, unreachable rooms and events, and globals read without an assignment in GameMaker: Studio 1.4 projects."

[extra]
logo = "portfolio/libraries/gml14-dead-code.svg"
+++

The checker starts at the first room in your GMX project and follows script calls, room changes and object events. It reads the project files without running your game. You only need Python 3.10 or later.

## Check a project

From the checker’s source directory, run the following command with the path to your game folder. If it contains more than one project, use the full path to the `.project.gmx` file.

```sh
python -m gml_dead_code "./My Game" --warn-only
```

Review any parse problems first. If your game loads a script by name from an external file, the checker may flag it as unused. Add it as an entry point to follow its calls too.

```sh
python -m gml_dead_code "./My Game" --root scr_load_mod
```

## Use it in CI

Omit `--warn-only` to fail the check on findings. Add `--markdown report.md --json report.json` to save a readable report and a machine-readable copy in one scan. Invalid project paths fail in either mode.

This checker supports GML 1.4 only. Modern GameMaker YYP projects are outside its scope.
