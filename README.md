# CAD Drafting AI

An AI-assisted Computer-Aided Design (CAD) drafting tool containerized with clean architecture.

![CAD Drafting AI generating a drawing sheet from a 3D model](images/02-block-model-drawing-sheet.png)

*CAD Drafting AI v0.1.0 — a STEP model loaded in the viewer (left) with its auto-generated Top / Front / Right / Isometric drawing sheet (right).*

## Directory Structure

```
cad_drafting_ai/
│
├── app/                  # Main application source code
│   ├── gui/              # Graphical User Interface components
│   ├── viewer/           # 2D/3D Renderer and Viewport modules
│   ├── geometry/         # Geometric primitives, math, transformations
│   ├── topology/         # Boundary representation (B-Rep), topological relations
│   ├── features/         # Parametric features (extrude, revolve, fillet, etc.)
│   ├── projection/       # 3D to 2D projection engine
│   ├── dimensions/       # Automated dimensioning and annotation tools
│   ├── drawing/          # Sheet layouts, title blocks, drawing standards
│   ├── exporters/        # DXF, STEP, IGES, SVG, PDF exporters
│   ├── utils/            # Shared helper functions
│   └── main.py           # Application entrypoint
│
├── data/                 # Sample drawings, templates, and reference standards
│   ├── samples/
│   └── templates/
│
├── tests/                # Unit and integration test suites
│
├── docs/                 # Developer and user documentation
│
├── requirements.txt      # Python dependencies
│
└── README.md             # This file
```

## Getting Started

1. Clone or download this project.
2. Initialize directory and environment:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the application:
   ```bash
   python -m app.main
   ```

## Screenshots

![Cylindrical part with auto-generated dimensions](images/03-cylindrical-part-drawing.png)

*A turned (cylindrical) part drafted automatically — projected views with dimensions (20.164 mm length, 6.164 mm) generated on an A3 sheet.*

![STEP model imported in Creo Parametric](images/01-creo-step-import.png)

*The source 3D model (hexagonal prism) imported from STEP in Creo Parametric — the kind of model CAD Drafting AI takes as input and converts into a 2D drafting sheet.*
