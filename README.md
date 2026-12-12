# SectionCalc

**Engineering Cross-Section Property & Capacity Calculator** (Windows / macOS / Linux)

## Download

Get the latest pre-built binaries (with the bundled 69,670-profile offline steel database) from the **[Releases](https://github.com/LiangYi0921/SectionCalc-Releases/releases)** page:

- **Windows x64**: SectionCalc_vX.Y.Z_Win64_Portable.zip (unzip and run SectionCalc.exe)
- **macOS (Apple Silicon)**: SectionCalc-macOS-arm64.dmg (drag SectionCalc.app to Applications; if Gatekeeper prompts on first launch, run xattr -cr /Applications/SectionCalc.app once in Terminal)
- **Linux x86_64**: SectionCalc-linux-x86_64.tar.gz

## Key Features

- **International Steel Library**: 69,670 profiles across 26 countries / 204 standards (offline SQLite DB)
- **Extended Generators**: Lattice columns, Composite & RC (12 types, 2D P-M & 3D P-M-M), Cold-Formed Steel / Corrugated Sheets (18 types), Aluminum Extrusions (11 types)
- **High-Precision FEM Mechanics**: Built-in 2D conforming Delaunay mesher + Quadratic P2 St. Venant torsion (J, Cw, Wt, shear center), verified against ANSYS 2024 R2 MAPDL
- **Reports & Export**: AutoCAD DXF import/export, SVG, Word (.docx) and native PDF calculation reports
