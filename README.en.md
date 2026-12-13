# UML Generator

[Español](README.md) · **English**

Explore a Python or Java codebase without running it. This command-line tool reads source files, infers relationships between classes and exports a PNG or an editable Excalidraw diagram.

[Open a full-size sample](uml_class_diagram.png) · [Read the analyzer](uml_excalidraw.py)

![Example showing classes, members and links between classes](uml_class_diagram.png)

## Quick start

Use Python 3.10 or later and CairoSVG. Run these commands in the cloned repository. Replace the example source path with the folder you want to inspect.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install cairosvg
python uml_excalidraw.py /path/to/project --excalidraw -o overview
```

Open `overview.png` to review the result or import `overview.excalidraw` into Excalidraw to adjust the layout.

## Focus on one part of the project

```sh
python uml_excalidraw.py ./src --no-private --no-dependencies --exclude 'tests/*' --no-excalidraw -o public-api
```

This hides private and protected members, suppresses dependency arrows, excludes matching files and writes only the PNG. Use `--help` for layout and filtering options.

## Reading the diagram

The analyzer looks for classes, fields, methods and inheritance. It can also infer associations and dependencies from the available type information. Python objects created dynamically and complex Java declarations may leave gaps. Check important relationships against the source before using the diagram as design documentation.
